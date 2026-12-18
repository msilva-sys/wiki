---
type: reference
status: active
updated: 2026-12-18
aliases: [PDI, meu PDI]
tags: [pdi, carreira]
---

# PDI Matheus 2026

Espelho em markdown do painel (`pdi-da-area`, skill). Painel vivo:
https://claude.ai/artifact/VD2FkDEgUSSgxQdgE95Kp6 (o link com a chave de
compartilhamento está na DM com a Gabrielle de 16/12/2026; slug
`e46d94a6-53e9-4b5b-9977-7f297dc61033`).

Liderança: Gabrielle Ferreira · Revisão a cada 2 meses (volta ao padrão
bimestral da área em 16/12) · **v3 — checkpoint de 16/12/2026, para
Gabrielle conferir**.

Espelhado do painel em 17/12/2026: combinados, status das ações e as 22
entradas do Registro naquele dia.

## Foco 1 — Priorizar e cumprir o combinado
Princípio: *"O que foi priorizado vem antes do que eu vejo para fazer."*

| Ação | 30d | Status | Evidência | Meta 60d (até 14/02/2027) |
|---|---|---|---|---|
| F1.1 Montar o roadmap dos agentes de segurança, com entregas e datas — projeto priorizado pelo Saldanha para o início de 2027, estimado pela vazão real | ✓ | a iniciar | projeto no Linear com milestones datados, validado com Gabrielle e Saldanha | roadmap validado até 09/01; toda entrega sai no prazo ou ganha data nova antes de vencer |
| F1.2 Renegociar no mesmo dia o que entra fora do combinado — inclui dívida técnica que eu mesmo puxo; em segurança, avisar mais | ✓ | a iniciar | mensagem a Gabrielle no mesmo dia, com o que entra e o que atrasa | nenhum trabalho fora do combinado aparece pela primeira vez no fechamento do mês |
| F1.3 Deixar as outras frentes com quem cuida delas — na [[Opta]] e no LiveStry, Yasmin e Camila; mudança minha vai com aviso, a decisão é delas | | a iniciar | aviso a quem cuida da frente, junto da mudança | nenhuma mudança minha nessas frentes sem aviso |

## Foco 2 — Entender e comparar antes de construir
Princípio: *"Antes de construir, entendo o problema e comparo caminhos."*

| Ação | 30d | Status | Evidência | Meta 60d |
|---|---|---|---|---|
| F2.1 Comparar caminhos nas decisões grandes — projeto, estrutura, fluxo e comportamento dos agentes; 2 ou 3 caminhos antes de desenvolver, inclusive começar do zero contra reaproveitar | ✓ | em andamento | documento ou mensagem com os caminhos comparados, enviado antes do código | todas as decisões grandes dos agentes de segurança com comparação registrada |
| F2.2 Explicar onde a solução se encaixa no todo antes da proposta técnica — esteira, Sentinela, outras áreas, buscando quem ajuda a entender | | em andamento | seção de produto no documento, anterior à proposta técnica, e uma conversa ativa registrada | a esteira e mais um projeto com essa seção, e 1 conversa registrada com outra área |
| F2.3 Participar ativamente de conversas de produto | | em andamento | contribuição registrada na ata ou nas notas | pelo menos 2 reuniões com contribuição registrada |

## Foco 3 — Dar feedback direto
Princípio: *"Falar o difícil direto à pessoa, sem esperar ser perguntado."*

| Ação | 30d | Status | Evidência | Meta 60d |
|---|---|---|---|---|
| F3.1 Dar um feedback direto a um colega, sem triangular | | a iniciar | registro de quando e a quem, na aba Registro | pelo menos 1 feedback direto dado |
| F3.2 Dizer a Gabrielle ou a Carol quando discordar de um direcionamento | ✓ | a iniciar | fala ou mensagem registrada na aba Registro | pelo menos 1 discordância dita e registrada |
| F3.3 Voltar ao assunto depois de digerir | | a iniciar | mensagem até 2 dias úteis depois da conversa | toda dúvida ou discordância que surgir depois volta nesse prazo |

## Rituais e gatilhos
- **Weekly de segunda** — conferir o roadmap e dizer o que entrou fora do
  combinado. F1.1 · F1.2 · F1.3
- **Recap de quinta** — trazer uma decisão comparada, uma conversa de produto
  ou um discovery da semana, se houver. F2.1 · F2.2 · F2.3
- **1:1 com Gabrielle** — trazer um feedback dado ou uma discordância.
  F3.1 · F3.2 · F3.3
- **Fechamento de combinados** — listar o que entrou fora do combinado no mês
  e se foi renegociado no dia. F1.2

## Papel de Gabrielle neste PDI
- Valida o roadmap dos agentes de segurança com o Saldanha.
- Recebe as renegociações no mesmo dia.
- Lê o documento da esteira e diz se faltam caminhos.
- Ouve as discordâncias e ajusta a firmeza da cobrança, se Matheus pedir.
- Conduz os checkpoints bimestrais e confirma as datas de CP2 em diante.

## Checkpoints
Validação 13/10 · CP1 16/12 · 30 dias 15/01 · CP2 ~15/02 · CP3 ~15/04 ·
CP4–5 a confirmar. Os quinzenais da v2 (27/10, 10/11 e 24/11) não têm
registro.

## Registro

Do mais recente para o mais antigo, como no painel. Resumido; o texto
inteiro fica no painel.

- **2026-12-17 · Evidência · F2.1 e F1.3 — Login da Opta comparado antes de juntar os serviços.** Comparativo de sete opções de
  login para a [[Opta]] ([[LiveAuth]], chave por pessoa, Google IAP,
  Cloudflare Access, login do Google direto, trava de domínio, serviços de
  mercado), enviado à Gabrielle por DM antes de implementar. Recomendação:
  LiveAuth nas docs e no conector do Claude, chave por pessoa como plano B.
  Gabrielle validou o caminho no mesmo dia ("ficou bom o estudo", "acho que
  faz sentido sim o caminho sugerido"). Caminho validado, não decisão:
  seguem abertas a decisão formal do CTO e dono para o LiveAuth, o endereço
  definitivo e as duas falhas do backlog.
  https://livemode.slack.com/archives/D0BP1PFCQKV/p1797517430395809
  No mesmo dia, enviado também à Yasmin, que cuida da Opta (F1.3), como
  informação, sem pedir decisão:
  https://livemode.slack.com/archives/D0C1MUMGK2T/p1797519022665749
- **2026-12-16 · Checkpoint · Geral — Checkpoint de 60 dias.** Comunicação foi
  a que mais andou e encerra como hábito. Opções antes de decidir em
  andamento: falta nas decisões grandes. Conversas de produto voltam para
  andamento. Vender projeto feita. Feedback não começou. Agentes de segurança
  viram o projeto em que se mede priorização e prazo. v3 com três focos.
  Evidências por ação em [[2026-12-15 PDI Matheus - Gabrielle (prep)]].
- **2026-12-16 · Feedback (Gabrielle) · F3 — Discordância guardada.** Em
  08/12 disse ter entendido o pedido de testar outros caminhos para o agente
  e, na conversa seguinte, perguntou de novo o porquê. "Se você não fala, a
  gente não sabe." Origem da F3.2 e F3.3.
- **2026-12-08 · Evidência · F1 — Perguntei antes de revogar e de fazer
  merge.** Chaves antigas da Opta listadas antes de revogar; correções do
  revisor mandadas para validação antes do merge.
- **2026-12-08 · 1:1 (Gabrielle) · F1 — Um caminho só no agente revisor.**
  Seguiu uma ideia única sem testar outras; antes de desenvolver, apresentar
  mais de um caminho, sobretudo na automação de normalização. Ver
  [[2026-12-08 1-1 Matheus - Gabrielle]].
- **2026-12-07 · Evidência · F1 — Grafana, PostHog e Bugsnag comparados.**
  Comparação enviada antes da assinatura; Gabrielle apontou que a resposta
  falou do que foi configurado, não do que a ferramenta entrega.
- **2026-12-07 · Evidência · F2 — Servidor único ou um por projeto.** Custo,
  risco de dono e servidores desligados que ainda cobram, ligado ao plano de
  migração do Airtable.
- **2026-12-04 · Evidência · F1 — Bancos da Opta e do LiveAgents comparados
  antes da troca.** ADR com alternativas recusadas (PRO-1788, PRO-1789);
  quatro destinos para o banco de gols (PRO-1802).
- **2026-12-03 · Evidência · F2 — Pedido do CTO avisado e ligado ao
  Sentinela.**
- **2026-12-01 · Evidência · F1 — Avisos no mesmo dia: docs e PRO-1535.**
- **2026-11-30 · Evidência · F1 — Trabalho novo proposto antes de puxar.**
  Login nominal na MCP da Opta; painel da Opta com duas opções.
- **2026-11-30 · Fechamento de combinados — novembro.** 2 entregues, 2 com
  atraso, 2 parciais. Trabalho próprio entrou sem renegociar; risco visto em
  27/10 só avisado em 17/11. Degrau: renegociar no dia.
- **2026-11-23 · Evidência · F1 (contra) — Cloudflare ou Cloud Run decidido
  sozinho.** API do LiveAgents.
- **2026-11-23 · Evidência · F1 — Prioridade nas issues: usos e
  alternativa.**
- **2026-11-19 · Evidência · F2 — Contribuição na reunião do agente de
  skills.**
- **2026-11-09 · Evidência · F1 — Avisos no #projetos.**
- **2026-10-27 · Fechamento de combinados — outubro.** Nenhum dos 4
  combinados entregue por inteiro, ~35 issues fora deles.
- **2026-10-22 · Evidência · F1 (parcial) — CrewAI ou LangGraph.**
- **2026-10-20 · Evidência · F1 — Chat ou rotas com objetivo no MCP dos
  agentes.**
- **2026-10-15 · Evidência · F2 — Proposta no Recap: skills do time num
  repositório só.**
- **2026-10-13 · Ajuste — v2 validada com a Gabrielle.** Ver
  [[2026-10-13 Matheus - Gabrielle (PDI)]].
- **2026-10-07 · Ajuste — v1, autoavaliação guiada.**

Os focos das entradas até 08/12 seguem a numeração da v2 (F1 comunicação,
F2 produto).

## Feedbacks de origem

**Autoavaliação guiada** (07/10/2026) — *"Minha cadeira exige sobretudo
autonomia e proatividade — entrego ambos. Minha maior dificuldade
ultimamente é ter visão de produto."* Começar: compartilhar mais decisões no
geral. Parar: decidir stack sozinho sem comunicar (Hono.js/Cloudflare,
LiveAuth). Continuar: proatividade (LiveAuth, LiveStry, proxy). Na conversa:
dificuldade de visão de produto no [[Agent Flow]]; ganho de velocidade com IA
confirmado, nada ainda passado ao time; nunca deu feedback difícil direto;
próximo degrau nomeado pelo próprio — "saber me comunicar e vender melhor
meus projetos".

**Luís Fernandez** (1:1 de 01/10/2026 · norma fixada 18/08/2026) — três
violações da mesma norma no mesmo 1:1 (intake, Cloudflare Workers, Supabase).
Começar: trazer opções comparadas, comunicar async e frequente. Parar:
decidir e só avisar depois. Na conversa: time é equipe técnica, stack deve
ser simples e padronizada.

**Gabrielle Ferreira** (liderança · validação de 13/10/2026) — *"O quanto
menos você der de direcionamento do que a pessoa deve falar, melhor."*
Começar: criar metodologia de discovery (dor → como lida hoje → mundo ideal
→ como quer interagir) e buscar pessoas/áreas ativamente. Parar: focar só na
dor, sem entender como a pessoa quer interagir com a solução. Continuar:
autonomia e confiança técnica, sem ressalva da liderança. Na conversa: separa
F3; valida a ação de vender projeto como já suficiente; contexto da saída do
Luís e do perfil buscado pra vaga de tech lead (arquitetura + produto + IA
estratégica) — ver [[2026-10-13 Matheus - Gabrielle (PDI)]].

**Gabrielle Ferreira — checkpoint** (liderança · checkpoint de 60 dias ·
16/12/2026) — *"Se você não fala, a gente não sabe."* Começar: ficar no
projeto priorizado, com roadmap, prazos e entregas visíveis; dizer quando
discorda de um direcionamento dela ou da Carol. Parar: se dispersar em
outras frentes (LiveStry, LiveAuth, dívidas técnicas de projetos anteriores)
quando o combinado é um projeto só; guardar a discordância. Continuar:
comunicar decisões e escopo com frequência; trazer comparações com custo,
mesmo do que só ouve falar. Na conversa: opções comparadas ainda faltam nas
decisões grandes (ex.: revisor de código, onde não se pesou começar do zero);
participação em conversas de produto volta para andamento; ordem dos focos:
priorização e prazos, comparação de caminhos, feedback; agentes de
segurança, priorizados pelo Saldanha para o início de 2027, são onde isso se
mede. Matheus: senso de dono e dificuldade de soltar projetos que criou;
passou o LiveStry à Camila. Não virou ação: nervosismo com a liderança (não
atrapalha a comunicação, segundo Matheus) e cobrança mais firme (não pedida).
A conversa de 16/12 não tem nota em `meetings/`.

### De onde veio cada combinado, e o que ficou de fora

| Fonte | Virou | Onde / motivo |
|---|---|---|
| Autoavaliação (Começar, 07/10) — compartilhar mais decisões no geral | F1.2 (v2) | ação de comunicação assíncrona e frequente |
| Autoavaliação (Parar, 07/10) — decidir stack sozinho sem comunicar | F1.1 (v2) | ação de trazer opções antes de decidir |
| Luís, 1:1 de 01/10/2026 — três violações da norma no mesmo 1:1 | F1.1 · F1.2 (v2) | reforça as duas ações de comunicação |
| Luís, norma fixada em 18/08/2026 | F1.1 (v2) | origem da norma que a ação formaliza |
| Autoavaliação (Cultura, 07/10) — nunca deu feedback direto | F3.1 | realocada pro Foco 3 na validação de 13/10 (antes F1.3) |
| Autoavaliação (Entrega, 07/10) — dificuldade de visão de produto | F2.1 · F2.2 (v2) | porquê de produto; conversas de produto |
| Autoavaliação (padrão, 07/10) — "vender melhor meus projetos" | F2.3 (v2) | vender projeto em valor de negócio |
| Autoavaliação (Continuar, 07/10) — proatividade/autonomia | já é hábito | sem ação nova |
| Pergunta da frente técnica (07/10) | não | sem lacuna técnica clara neste ciclo |
| Validação 13/10 — separar o foco de feedback do Foco 1 | F3 (novo) | split de F1.3 num foco próprio |
| Validação 13/10 — escalar/conectar com a arquitetura + buscar pessoas | F2.1 (v2) | ação ampliada |
| Validação 13/10 — ouvir mais / direcionar menos numa descoberta | ritual (Recap) | não dá pra quantificar de fora |
| Validação 13/10 — 1:1 semanal com o Luís | fora | ele sai da empresa; fundido no Recap |
| Checkpoint 16/12 — dispersão entre frentes; foco no projeto priorizado | F1.1 · F1.2 · F1.3 | Foco 1 novo, medido nos agentes de segurança |
| Checkpoint 16/12 — Opta sem dono único; quem cuida precisa saber o que mudou | F1.3 | ação nova |
| Checkpoint 16/12 — opções comparadas faltam nas decisões grandes | F2.1 | antiga F1.1, restrita às decisões grandes, movida para o Foco 2 |
| Checkpoint 16/12 — porquê de produto e conversas de produto em andamento | F2.2 · F2.3 | antigas F2.1 e F2.2, sem mudança de conteúdo |
| Checkpoint 16/12 — comunicar de forma assíncrona (antiga F1.2) | já é hábito | a mais avançada; o aviso extra em segurança fica na F1.2 nova |
| Checkpoint 16/12 — vender um projeto (antiga F2.3) | fora (feita) | meta atingida |
| Checkpoint 16/12 — discordância guardada | F3.2 · F3.3 | Foco 3 ampliado |
| Checkpoint 16/12 — nervosismo com a liderança | fora | não atrapalha a comunicação, segundo Matheus |
| Checkpoint 16/12 — cadência de revisão | calendário | volta ao bimestral; CP2 ~15/02/2027, a confirmar |

## Histórico de versões
- **v1** — autoavaliação guiada, 07/10/2026, pra validar com Gabrielle.
- **v2** — validada com Gabrielle, 13/10/2026: Foco 3 criado (separado de
  F1.3); F2.1 ampliada; ritual do 1:1 com Luís fundido no Recap da Semana;
  revisão quinzenal.
- **v3** — checkpoint de 60 dias com Gabrielle, 16/12/2026: Foco 1 vira
  priorizar e cumprir o combinado (agentes de segurança); Foco 2 junta
  opções comparadas e visão de produto; Foco 3 ganha discordar de
  direcionamento e voltar ao assunto; comunicação assíncrona sai como
  hábito; vender projeto sai como feita; revisão volta a bimestral.
