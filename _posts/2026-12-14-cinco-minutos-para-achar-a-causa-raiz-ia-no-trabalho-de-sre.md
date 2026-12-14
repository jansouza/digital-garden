---
layout: post
title: "Cinco minutos para achar a causa raiz: IA no trabalho de SRE"
date: 2026-12-14 09:00:00 -0300
categories: [ia]
tags: [ia, sre, k3s, kubernetes, observabilidade, prometheus, homelab]
stage: growing
description: "A memória do control plane do meu cluster k3s dobrou depois de um upgrade, e o Claude Code achou a causa e aplicou um contorno em menos de cinco minutos. O que esse diagnóstico diz sobre como a IA vai mudar o trabalho de SRE."
image: /assets/images/cinco-minutos-causa-raiz/memoria-control-plane-escuro.png
translation_key: cinco-minutos-para-achar-a-causa-raiz-ia-no-trabalho-de-sre
---

Meu homelab é um
[cluster k3s]({% post_url 2024-03-01-cluster-kubernetes-com-raspberry-pi-parte-1 %})
com três Raspberry Pi 5 de 8 GB e alguns mini PCs Beelink, num
[rack impresso em 3D]({% post_url 2026-07-12-homelab-labrax-rack-impresso-em-3d %}).
Nele rodam o Home Assistant, o Node-RED e a stack de observabilidade com
Prometheus, Alertmanager e Grafana. O control plane fica num dos Raspberry, o
`k3s-node-1`, e o k3s se atualiza sozinho pelo system-upgrade-controller.

Percebi que a memória desse node tinha praticamente dobrado desde a última
atualização do k3s. Achei bem estranho. Procurei no repositório do k3s algum
bug que explicasse isso e não achei nada. Então abri o Claude Code no
repositório de infraestrutura do homelab e pedi para ele analisar o que podia
ter acontecido.

## O diagnóstico

O Claude começou pelos dados. O binário do k3s tinha sido trocado em 3 de
dezembro, da v1.37.2 para a v1.37.3, e no Prometheus a memória usada no node
saiu da faixa de 3,3 a 3,5 GiB para 6,5 a 6,9 GiB no mesmo dia. Um degrau
seguido de uma linha reta, sem o crescimento lento de um vazamento. Ele
também procurou relatos de problema de memória nessa versão e, como eu, não
achou nenhum.

![Gráfico da memória usada no k3s-node-1 de 1º de novembro a 14 de dezembro: estável perto de 3,3 GiB, salta para cerca de 6,7 GiB no upgrade de 3 de dezembro, fica nesse patamar por dez dias e cai para 2,9 GiB quando o contorno é aplicado](/assets/images/cinco-minutos-causa-raiz/memoria-control-plane-escuro.png)

Sem pista na web, ele sugeriu habilitar o pprof do k3s para ver onde a
memória estava. Meu notebook acessa os nodes por SSH com chave sem senha,
então ele mesmo entrou no control plane, pediu minha aprovação para
reiniciar o k3s, habilitou o pprof e tirou dois perfis de heap com três
minutos de intervalo. Na comparação, o que crescia eram Secrets
decodificados, de cerca de 656 KB cada.

Listando os maiores Secrets do cluster, a causa apareceu. A release Helm
`gateway-api-crd`, um add-on que o próprio k3s instala, estava na revisão
111.314. O job que aplica essa release falhava com este erro:

```text
Error: UPGRADE FAILED: invalid client update option(s): forceConflicts enabled when serverSideApply disabled
```

O script do job saía com `exit 0` mesmo assim, e o helm-controller criava
outro job a cada 8 segundos, mais ou menos. Cada tentativa gravava uma
revisão de quase 900 KB, e o loop rodava havia dez dias, desde o upgrade.

Com a mensagem de erro exata, a busca achou na hora a
[issue #15101 do k3s](https://github.com/k3s-io/k3s/issues/15101): um bug
conhecido da v1.37.3, com a correção ainda fora de qualquer versão. O Claude
propôs o contorno descrito na issue, um `HelmChartConfig` com
`forceConflicts: false`, validou o manifest com `--dry-run=server` e, com o
meu ok, aplicou. O loop parou, ele desligou o pprof e, depois de mais um
restart, o processo ficou estável entre 1,4 e 1,5 GB. Na mesma janela antes
da correção, já passava de 2 GB.

Tudo isso levou menos de cinco minutos. O contorno sai do repositório quando
a correção chegar numa versão do k3s, provavelmente a v1.37.4.

## Como isso muda o trabalho de SRE

Num incidente, boa parte do trabalho de SRE é correlacionar: a hora do
upgrade com o degrau no gráfico, o símbolo no perfil de heap com um tipo de
objeto, o objeto com um job. Cada passo é simples, mas exige pular entre
Prometheus, `kubectl`, SSH, `go tool pprof` e a web sem perder o fio. Foi
essa parte que o agente fez sozinho, e rápido.

A busca na web mostra bem como isso funcionou. "k3s 1.37.3 memória alta" não
trouxe nada, nem para mim nem para ele. A mensagem de erro do job trouxe a
issue no primeiro resultado. A pesquisa só deu certo depois que os dados do
cluster reduziram o problema a uma string exata, e o agente chegou nela sem
que eu abrisse uma ferramenta.

O que ficou comigo foram as decisões: notar que a memória estava diferente,
escolher investigar a causa em vez de definir um `GOMEMLIMIT` para aliviar o
sintoma e aprovar cada mudança no cluster. Para julgar se o pprof fazia
sentido, ou se desligar o `forceConflicts` era seguro, eu precisava entender
o que cada coisa faz. O agente ajudou também aí, conferindo o schema do CRD e
procurando recursos da Gateway API no cluster antes de propor a mudança, mas
a decisão de aplicar foi minha.

Isso já muda onde o SRE gasta tempo. Parte do trabalho que antes era
executar a investigação passa a ser preparar o terreno para ela. Uma parte é
decidir que acesso o agente tem; no meu caso, `kubectl`, SSH nos nodes e a
API do Grafana. Outra é escrever as regras do que ele pode fazer sozinho,
como o `AGENTS.md` do repositório, que o fez pedir permissão antes de
reiniciar o control plane. E a observabilidade precisa estar em ordem: o
agente achou a causa porque o Prometheus tinha o histórico de memória e o k3s
expõe o pprof. Sem esses dados, ele teria ficado na busca que não deu em
nada.

O runbook também ganhou outro leitor. O agente acrescentou nele uma checagem
para depois de cada upgrade, listar as releases Helm do `kube-system` e
desconfiar de qualquer revisão na casa dos milhares. Na próxima vez, quem
vai ler isso primeiro provavelmente é ele.

## Um agente acionado pelo alerta

Nessa história, a investigação só começou porque eu percebi a memória
diferente, e o loop já rodava havia dez dias. O Prometheus mostrava o degrau
desde o dia do upgrade. Daria para configurar um agente acionado por um
alerta de aumento de memória, que fizesse a mesma investigação e aplicasse o
contorno de forma autônoma, ainda em 3 de dezembro. Nesse cenário, as regras
que hoje estão no `AGENTS.md` deixariam de ser um pedido de confirmação para
mim e passariam a ser o limite do que o agente faz sem ninguém olhando.

Não gosto de previsões catastróficas, de dizer que a profissão de SRE
morreu. Mas ver um diagnóstico com perfil de heap, causa raiz e contorno
aplicado sair em menos de cinco minutos me faz pensar em como vai ser esse
trabalho daqui a alguns anos. Meu palpite é que o SRE vai passar menos tempo
digitando comandos e mais tempo decidindo o que o agente pode fazer e
conferindo o que ele fez.

E você, já está usando IA nas atividades de SRE do dia a dia?
