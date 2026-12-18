---
type: meeting-prep
status: stable
date: 2026-12-17
updated: 2026-12-17
attendees: [Gabrielle Ferreira, Maria Fernanda Lemos, Yasmin Macedo, Camila Schueler, Matheus Oliveira da Silva]
tags: [recap, prep, opta, agente-revisor, liveagents, seguranca]
---

# Recap da Semana · 2026-12-17 · prep

Quinta, 15:00, sala Atletismo. Janela: do Recap de 2026-12-10 (15h) até 2026-12-17. Todos os convidados com aceite.

*Opta = dados de futebol, servidos pela nossa API e pelo conector do Claude. Agente revisor = agente que revisa o código publicado nos repositórios da LiveMode. LiveAgents = os agentes de IA que acompanham os projetos. n8n = a ferramenta de automações.*

## Opta

- **A API e o conector pararam de depender do n8n para falar com a [[Opta]]** (PRO-1112, segue aberta). A API pede o acesso ao fornecedor sozinha, o conector do Claude busca tudo pela nossa API com conta própria, e o painel de uso separa o que chega pelo conector (2026-12-11 e 2026-12-14).
- **A API já usa a chave nova da conta na Opta**, sem os clientes mudarem nada (PRO-1230, 2026-12-15). A chave fica num cofre.
- **Fluxos antigos do n8n**: recorte fechado, com dez desligados e um que não usa a Opta (PRO-1228, 2026-12-16). O mapa no site de docs mostra o estado de cada um.
- **Chaves da API**: as 28 têm dono registrado e as ociosas foram revogadas (PRO-694, 2026-12-14).
- **Segurança**: os ajustes apontados pelo [[Sentinela]] foram fechados (PRO-1536, 2026-12-14). A API não repassa mais a chave do cliente à Opta, aceita só leitura e saiu de versões de biblioteca com falha conhecida.
- **Conector do Claude**:
  - competições e temporadas do contrato aparecem sozinhas (PRO-683, 2026-12-11);
  - dá para pedir os jogos de um time sem baixar o campeonato inteiro (PRO-1107, 2026-12-16);
  - a consulta de elencos devolve todos os times (PRO-1908, 2026-12-16).
- **Site de docs** saiu da Vercel e roda na Cloudflare (PRO-1875, 2026-12-11).

## Agente revisor de código

- **A primeira versão do [[Agente revisor de código]] fechou em 2026-12-11** (PRO-1800, segue aberta para a segunda leva). Ele recebe cada mudança no GitHub, revisa numa máquina isolada e propõe a correção sem tocar na versão principal. Tem teto de gasto por revisão e aceita pedido de revisão completa.
- **O dono do repositório recebe no Slack o aviso da correção proposta**, escrito por um agente (PRO-1818, 2026-12-14).

## LiveAgents

- **O banco saiu do Supabase para o Google Cloud** e o banco antigo já foi desligado (PRO-1787, 2026-12-11).
- **O que os agentes fizeram fica num registro único**, separado do que eles sabem (PRO-1803, 2026-12-11).
- **A rota do Slack sempre responde antes de processar**, e código e configuração saíram da Vercel (2026-12-11).
- O agente de teste Hermes foi desligado no Google Cloud (PRO-1804, 2026-12-11).

## Segurança dos repositórios

- **Falha do Vite (CVE-2026-140097)**: corrigida em 2026-12-17 no painel do LiveAgents e no livemode-ui. Os donos dos outros projetos afetados receberam o pedido com o prompt pronto; o PR do agente-relatorios-ocorrencia já foi aberto pela dona.
- **Proposta do primeiro ciclo da esteira agêntica de desenvolvimento** enviada a [[Gabrielle Ferreira]] e [[Thiago Saldanha]] em 2026-12-16. A varredura mostrou que só 20 dos 174 repositórios exigem PR na versão principal, e 60 receberam commit direto nos últimos 90 dias.

## Decisões

- [[Gabrielle Ferreira]] validou o caminho sugerido na proposta da esteira (2026-12-17, pelo Slack).
- No código do LiveAgents, duas regras passaram a ser conferidas pela máquina: todo arquivo abre dizendo o que faz (ADR 0072) e comentário só entra onde o código não diz o porquê (ADR 0073).

## Ficou de fora

- PRO-1535 (senhas da Opta legíveis por quem tinha só leitura): fechou em 2026-12-10 antes do Recap anterior.
- Os PRs do second brain de 2026-12-10 (instalação e comandos do dia a dia): não foi confirmado se saíram antes ou depois do Recap anterior (unverified).
- PRO-1904 (gols e partidas direto da Opta): PR aberto, ainda não mergeado em 2026-12-17.
