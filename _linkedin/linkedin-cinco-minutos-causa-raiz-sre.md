# Post LinkedIn: Cinco minutos para achar a causa raiz (IA no trabalho de SRE)

**Referente ao post:** [Cinco minutos para achar a causa raiz: IA no trabalho de SRE](/_posts/2026-12-14-cinco-minutos-para-achar-a-causa-raiz-ia-no-trabalho-de-sre.md)

> Texto abaixo em **texto puro**: o LinkedIn não renderiza markdown, então nada de `**negrito**`. Copiar e colar direto.

---

## Corpo do post

O bug que dobrou a memória do meu cluster k3s ficou dez dias rodando até eu perceber. Depois que pedi ajuda ao Claude Code, a causa e o contorno saíram em menos de cinco minutos.

É o cluster do meu homelab, com três Raspberry Pi 5 e alguns mini PCs. Depois de um upgrade automático do k3s, o pico diário de memória do control plane passou de 3,5 para 6,9 GiB. Procurei no repositório do k3s algum bug que explicasse isso, não achei nada e pedi para o Claude analisar. Ele começou pelo Prometheus, confirmou o degrau no dia do upgrade e sugeriu habilitar o pprof. Com a minha aprovação para reiniciar o k3s, entrou no node por SSH, tirou dois perfis de heap e comparou os dois.

A causa era um job do Helm, instalado pelo próprio k3s, que falhava a cada 8 segundos e já estava na revisão 111.314. Com a mensagem de erro exata, ele achou a issue no GitHub do k3s, um bug conhecido e ainda sem correção lançada, e aplicou o contorno sugerido nela.

Num incidente, boa parte do trabalho de SRE é correlacionar: a hora do upgrade com o gráfico, o perfil de heap com um tipo de objeto, o objeto com um job. Foi essa parte que o agente fez sozinho. Comigo ficaram as decisões: investigar a causa em vez de só aliviar o sintoma e aprovar cada mudança no cluster.

E os dez dias até eu perceber poderiam não ter existido. Um agente acionado por um alerta de memória poderia ter feito tudo isso de forma autônoma, no dia do upgrade. Aí as regras que hoje pedem a minha confirmação passariam a ser o limite do que ele faz sem ninguém olhando.

Não gosto de previsões de que a profissão de SRE morreu. Meu palpite é que vamos passar menos tempo digitando comandos e mais tempo decidindo o que o agente pode fazer e conferindo o que ele fez.

Você já está usando IA nas atividades de SRE do dia a dia? Em que tipo de tarefa?

Escrevi o passo a passo no garden, link no primeiro comentário.

#SRE #Observabilidade #InteligenciaArtificial

---

## Primeiro comentário (postar logo em seguida)

Post completo, com os números e a issue do k3s:
https://garden.jansouza.com/ia/2026/12/14/cinco-minutos-para-achar-a-causa-raiz-ia-no-trabalho-de-sre.html

---

**TODO antes de publicar:**
- [ ] Publicar o post no garden antes (push na main) e conferir se a URL bate com o permalink gerado
- [ ] Anexar o gráfico assets/images/cinco-minutos-causa-raiz/memoria-control-plane-escuro.png
- [ ] Postar o primeiro comentário com o link logo após publicar
