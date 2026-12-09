---
type: synthesis
status: draft
updated: 2026-12-09
aliases: [agente revisor de código, code reviewer, revisor de código, agente que revisa os repos]
tags: [agent-flow, liveagents, github, design-doc, code-review, security]
---

# Agente revisor de código

> [!note] Desmembrado em 2026-12-07, com MVP para 2026-12-09
> O CTO pediu rapidez; msilva fixou o MVP para quarta, 09/12, e o resto para 18/12. Issue-mãe PRO-1800 (prazo 18/12). MVP: PRO-1816 (aplicativo, aviso do GitHub, escrita só em branch própria, ADR), PRO-1817 (revisão e teste em job no Cloud Run rodando o Codex em três papéis, no lugar da prova do Agent SDK; ligado nos 176 só para o que mudar daqui em diante) e PRO-1818 (aviso ao dono pelos passos 1 e 2, com fallback no #projetos). Para 18/12: PRO-1819 (cobrança e recusa), PRO-1820 (passos 3 a 6), PRO-1821 (custo em cinco e primeira leitura dos 176) e PRO-1822 (suíte de avaliação). Para caber, a Opta de 08/12 passou para 11/12 e o painel do [[Airtable Proxy]] (PRO-671) para 18/12. O aplicativo do GitHub é criado por msilva, administrador da organização, combinado antes com o CTO.

> [!note] Escopo menor para a POC, decidido em 2026-12-08
> Em 08/12 msilva perguntou a [[Thiago Saldanha]] por DM "vamos rodar a POC na org inteira ou em um escopo menor?" e a resposta foi "escopo menor", sem dizer quantos nem quais. msilva recusou restringir por lista de repositórios, porque quer o escopo menor mas variado, e decidiu por uma amostra: sorteio diário de 20% entre os repositórios que publicam e intervalo mínimo de 24 horas entre duas revisões do mesmo repositório, os dois números em configuração (PRO-1832, PR #693). Isso suspende, durante a POC, o Goal 1 e a decisão de 04/12 de começar por todos. No mesmo dia msilva pediu histórico para o relatório do fim da POC: cada revisão guarda o custo por papel, a lista do investigador e o relato dos testes (PRO-1833, PR #694). A PRO-1827 fecha pela regra do intervalo.

> [!note] Base mantida e desenho revisto em 2026-12-09
> A primeira revisão concluída num repositório real (`livemode-geradores`, 08/12, repositório inteiro) custou cerca de US$ 5,63 por estimativa, e msilva pediu para rever se o Codex era o melhor caminho. Depois de uma pesquisa de cerca de 55 SDKs, agentes e produtos prontos, só em documentação, msilva decidiu manter o Codex pela linha de comando e ajustar o desenho: o juiz confere só o que foi refeito, a saída de cada comando ganha limite, a busca na web fica só em modo de cache, a revisão ganha teto de US$ 3 e o resumo por etapa fica mais rico (Interface 3). O texto que chega ao dono, no Slack e no PR, passa a ser escrito por um agente do LiveAgents (Interface 6). Nada disso está implementado. As alternativas de base estão em Alternatives Considered, 16 a 20.

Design doc montado com msilva em 2026-12-04 (sessão de `/design-doc`), seção por seção. Conteúdo aprovado em chat. Em 2026-12-04 virou a issue PRO-1800. Cópia para sign-off do time no Linear, sem nomes de pessoas: [Design doc: agente revisor de código](https://linear.app/projetos-livemode/document/design-doc-agente-revisor-de-codigo-63709340720c) (projeto Infra do Fluxo Agêntico). Sistema-alvo: [[Agent Flow]] (repo `livemode-fluxo-agentico`).

Origem: pedido falado de [[Thiago Saldanha]] a msilva em 2026-12-02 ("MVP de um agente que consiga revisar o código nos repos da livemode-org", nas palavras de msilva na DM a [[Gabrielle Ferreira]] em 03/12, que confirmou o alinhamento). Em 03/12 msilva propôs a ele por DM unir a ideia ao [[Sentinela]] e monitorar também o n8n; sem resposta até 04/12.

## Objective

Dar à LiveMode uma revisão de código que acontece sem alguém precisar pedir.

Hoje a organização tem 176 repositórios no GitHub, e pelo menos 88 tiveram código novo no último mês. A única checagem comum é o [[Sentinela]], que depende de quem construiu rodar o comando. O que muda entre uma checagem e outra não é lido por ninguém.

O MVP é um agente do LiveAgents que lê o código dos repositórios da organização, abre um PR com a correção do que encontrou, testada quando o repositório permite, e avisa o dono do repositório. O dono decide se aceita; o agente nunca altera a versão principal sozinho.

## Background

A LiveMode tem 176 repositórios na organização `livemode-org`, todos privados e um arquivado (contagem de 07/12 com a conta de administrador; a de 04/12, 122, veio de um acesso que não via todos). Boa parte foi construída com assistente de IA por pessoas de áreas de negócio, dentro do programa de governança que tem o Sentinela como peça central (leitura de msilva e do agente a partir dos nomes dos repositórios; não medido).

O Sentinela mede segurança em dois momentos: no início do projeto e antes de o link circular. Quem roda é a própria pessoa que construiu. Ele não acompanha o que muda depois, e não cobre qualidade do código fora de segurança.

Em 24/11 Thiago Saldanha perguntou no #projetos se havia "agentes integrados no git validando o que entra". [[Carolina Bezerra]] respondeu que não há nada organizado. Em 02/12 ele pediu o MVP deste agente.

O LiveAgents já lê repositórios da organização por uma porta comum, só leitura (ADR 0046), usada hoje para medir atividade de projeto. Nenhum agente escreve no GitHub: o curador de skills entrega o veredito ao LiveStry, e é ele que abre o PR. O uso de PR varia muito entre os repositórios: numa amostra de quatro, um tem mais de 100 PRs e outro não tem nenhum. Muita gente publica direto na versão principal.

## Goals

1. **Todo repositório da organização é revisado sem alguém pedir.** Os 176 entram desde o início, e um repositório novo entra sozinho. Durante a POC, desde 08/12, a revisão cai numa amostra sorteada entre eles (Interface 2).
2. **O achado chega como correção pronta e testada.** Cada problema vira um PR que explica, em linguagem de quem não é engenheiro, o que estava errado, o risco e o que a correção muda. O agente escreve um teste para a correção, roda esse teste e os que o repositório já tem, e o PR diz o que passou. Onde o projeto não roda, o PR sai marcado como não testado.
3. **O dono fica sabendo.** Quem responde pelo repositório recebe um aviso com o link do PR. Nenhum PR do agente fica aberto sem que alguém tenha sido avisado.
4. **A pessoa decide.** O agente só propõe. Uma correção recusada não é proposta de novo.
5. **Pouco e relevante.** O agente abre PR para problema que quebra o funcionamento ou expõe dado, e não para gosto de estilo. O dono de um repositório não recebe uma fila de PRs que o faça ignorar todos.
6. **Normalizar o que já existe, quando alguém pede** (Interface 10, desde 08/12). Uma pessoa autorizada pede pelo assistente de IA a normalização de repositórios escolhidos e vê antes de rodar exatamente quais vão ser revisados. O código que já existe neles passa pela mesma revisão do agente proativo, nenhum pedido passa dos freios de gasto, quem quer que peça, e cada pedido é rastreável: quem pediu, quando, quais repositórios e como cada um terminou.

## Non-goals

- **Substituir o Sentinela.** O agente não dá nota, não mantém o inventário e não decide quem recebe endereço oficial. Ele também não testa o site no ar; lê só o código.
- **Barrar código.** O agente não impede ninguém de publicar. Ele revisa e propõe; não é uma trava na entrada.
- **Aceitar a própria correção.** O agente não faz merge e não escreve na versão principal de nenhum repositório.
- **Opinar sobre estilo.** Organização do código, nomes, sugestão de melhoria e dependência desatualizada sem risco conhecido ficam de fora.
- **Garantir que a correção está certa.** O teste do agente reduz o risco, mas não substitui a conferência de quem aceita. (Até a revisão de 04/12 havia aqui o non-goal "rodar o código dos repositórios"; msilva decidiu que o agente cria e roda testes.)
- **Cobrir o que está fora da organização no GitHub.** Fluxos do n8n e repositórios em conta pessoal não entram neste MVP.
- **Painel de acompanhamento.** Não há tela com o estado dos 176 repositórios nesta versão.
- **Na normalização (Interface 10):** pedir pelo Slack, que fica para quando outras pessoas precisarem disparar; regras além das duas classes de hoje; rodar sozinha, sem pedido; repositórios fora da organização; revisar só uma parte do repositório; cancelar um pedido que já está na fila, na primeira versão; passar na frente das revisões do agente proativo; e gerenciar a lista de autorizados pelo assistente.

## Interfaces

**1. Gatilho.** O GitHub avisa o LiveAgents a cada publicação na versão principal de qualquer repositório da organização. O aviso vem do aplicativo do agente, configurado uma vez para a organização inteira, então repositório novo já entra. O LiveAgents confere a assinatura do aviso, guarda o evento na fila comum (ADR 0042) e acorda a rodada do agente. msilva pediu reação a cada mudança; o rascunho anterior era uma rotina diária.

**2. O que é lido.** Para cada repositório, o agente guarda o último commit que revisou e lê só o que mudou desde essa marca. Várias publicações seguidas no mesmo repositório viram uma revisão só. Se já existe PR do agente aberto ali, o evento é descartado sem perda, porque a marca não anda enquanto o PR está aberto. Quando o dono decide o PR, o aviso de PR fechado (Interface 7) dispara a revisão de tudo desde a marca. As mudanças que vieram de um PR do próprio agente ficam fora da leitura: se o intervalo só tem commits do agente, a marca avança sem revisão. Decidido por msilva em 07/12, no lugar de dar à fila comum um estado de espera, que pediria uma ADR substituindo a 0042.

Repositório sem marca é lido inteiro na primeira publicação que chegar, e a marca é gravada ali. Os que não recebem publicação não têm evento que dispare a leitura; eles são lidos à parte, uma vez, espalhados em várias rodadas. Decidido por msilva em 07/12, no lugar de ler só a publicação: a leitura completa começa já no MVP, sem esperar a medição de custo. **Revisto em 08/12, em produção desde 09/12 (PRO-1857):** o agente proativo lê só os commits da publicação que chegou, também no primeiro contato, e a leitura do repositório inteiro fica na normalização (Interface 10) e nos dois casos descritos adiante, o repositório novo e a publicação sem commit em comum. Aviso de repositório sem marca que chega sem o commit anterior (os guardados antes de 09/12 e o fechamento de PR) é descartado com o motivo. O ponto de partida, sem marca, é o commit anterior à publicação, que o aviso do GitHub traz. Detalhado por msilva no mesmo dia: o agente proativo revisa todo aviso que passa pelo sorteio e pelo intervalo, inclusive o force push e o primeiro push de repositório novo. No force push, lê só os commits novos desde onde as duas versões se separam, também quando é a marca que foi reescrita; sem nenhum commit em comum, lê o repositório inteiro. No repositório novo, a mudança é o código inteiro: a leitura é inteira e conta no teto de leituras inteiras do dia; com o teto cheio, o aviso espera na fila. Num repositório sem marca, revisão que morre perde aquele intervalo, porque não há marca para reler desde ela; msilva recusou recuperar o intervalo pela revisão que morreu ("não precisamos disso") e pediu, no lugar, telemetria que mostre cada erro e falha e o motivo. Regra dele: o aviso recebido tem as mudanças analisadas, seja qual for o estado do repositório.

**Amostra da POC.** A cada dia, cada repositório que publica tem a mesma chance de ser revisado, 20%, seja qual for o número de publicações; o sorteio dá a mesma resposta para o mesmo repositório no mesmo dia. O mesmo repositório não é revisado duas vezes em menos de 24 horas, contadas do disparo, então uma revisão que falhou também segura o repositório. O aviso que fica de fora é descartado com o motivo, antes de qualquer leitura do GitHub, e a marca não anda: o que não foi lido é lido quando o repositório voltar a ser sorteado. A chance e o intervalo ficam em configuração; com 100 e 0 o agente revisa tudo, como antes. Decidido por msilva em 08/12, que recusou a lista de repositórios (na instalação do aplicativo ou em configuração), o teto de revisões por dia com sorteio entre os avisos, que favorece quem publica muito, a regra de só revisar depois de um tempo sem publicação e a de tirar do sorteio quem publica demais. Limite aceito: a revisão lê no máximo 250 commits por intervalo, então num repositório que publica dado a cada minuto uma mudança de código no meio pode passar sem leitura; o conserto, ler a diferença da marca até o estado atual, fica para depois da POC. Em algumas semanas o sorteio passa por quase todos os repositórios ativos; essa leitura de "escopo menor" não foi confirmada com o CTO.

**3. Julgamento, correção e teste.** O trabalho acontece numa máquina isolada: um job no Cloud Run, criado para cada revisão e descartado no fim, que roda o Codex, o agente de código da OpenAI (molde do [[Construtor de agentes pelo MCP]]). A revisão passa por duas rodadas do LiveAgents com a máquina no meio, e nenhuma espera a outra:

1. **Disparo.** A rodada que consome a fila de revisões monta o pacote e cria o job: o repositório e o intervalo a revisar (Interface 2); um acesso ao GitHub só de leitura, só daquele repositório, válido por uma hora; o critério mantido no Langfuse (ADR 0003), lido pela rodada; e um link do Cloud Storage que só grava o arquivo de resultado daquela revisão, válido por duas horas. A rodada encerra sem esperar, e várias revisões rodam ao mesmo tempo.
2. **Trabalho.** Dentro da máquina, um script fixo chama o Codex três vezes, uma por papel, cada uma com modelo e esforço de raciocínio próprios, que a rodada passa junto do pacote:
   - **Investigador**, só leitura: lê o que mudou desde a marca e lista os achados, com a classe e o lugar de cada um. Sem achado, a máquina grava "sem achado" e encerra ali.
   - **Executor**: escreve a correção e um teste para cada achado e roda esse teste junto dos que o repositório já tem.
   - **Juiz**, só leitura: confere cada achado e a correção (o problema é real, está nas duas classes, o teste prova a correção) e dá um de três vereditos: mantém, descarta com o motivo, ou confirma o problema e recusa só a correção, dizendo o que falta nela.

   **Rodadas de ajuste.** Enquanto houver correção recusada e rodada sobrando, o executor refaz só essas correções, a partir do que já fez e com o motivo da recusa, e o juiz confere tudo de novo. O limite fica em configuração e começa em três rodadas; com zero, a revisão para no primeiro julgamento. O problema que chega ao fim sem correção aceita não muda arquivo nenhum: vai descrito no fim do PR que a revisão abrir pelos outros problemas, com o lugar, o risco e por que ficou sem correção. Se ele for o único, não abre PR, e a revisão fica registrada como "sem correção". Decidido por msilva em 08/12 (PRO-1838), depois de as duas revisões de prova descartarem uma senha exposta porque a correção estava incompleta. A issue no repositório (Alternativa 5) e o ajuste só da instrução do juiz foram considerados e não escolhidos; o relatório da POC mostra quantas vezes um problema ficou sem correção. Na primeira prova, no mesmo dia, o juiz recusou quatro vezes a correção de uma senha exposta porque faltava confirmar que a senha antiga tinha sido invalidada, o que o executor não tem como fazer. A instrução do juiz passou a dizer que a correção só muda o código e que o que depende de alguém fora dele não é motivo de recusa; o PR já avisa que o segredo precisa ser trocado. Na prova seguinte a correção da senha foi aceita de primeira.

   **Revisto em 09/12 (a implementar).** Nas rodadas de ajuste o juiz passa a conferir só as correções refeitas. Uma correção já aceita volta para a conferência apenas quando a rodada mexeu num arquivo dela. Na revisão do `livemode-geradores` o juiz conferiu os 15 problemas quatro vezes, e as três conferências repetidas foram cerca de um terço do custo. O limite continua em três rodadas: naquela revisão a primeira rodada não rendeu correção nova e as duas seguintes renderam duas cada, então parar na rodada sem ganho perderia correções. Decidido por msilva, que recusou a conferência completa só no fim e recusou reduzir as rodadas.

   **Freios dentro da máquina (decididos por msilva em 09/12, a implementar).** O Codex não tem teto de gasto nem limite de passos, então os freios ficam no script e na configuração da chamada. *Teto de gasto:* contado em dólar, com os preços por modelo na configuração, começa em US$ 3 por revisão; não corta uma etapa no meio, só decide entre etapas se a próxima começa, e a revisão entrega o que já tem. *Saída de cada comando:* passa a ter limite fixado na configuração, com o valor escolhido numa prova no repositório de teste; na revisão do `livemode-geradores`, 4 comandos devolveram mais de 1 milhão de caracteres cada, e a revisão recebeu 12 avisos de pedido grande demais nas mesmas etapas. *Busca na web:* fica só em modo de cache, fixado na chamada (Security 8). msilva recusou contar o teto em tokens, que não acompanham o gasto por causa do cache, e recusou mexer também na instrução dos papéis.

   Só o que o juiz mantém segue para o arquivo. A máquina grava pelo link um único arquivo: os achados com a classe de cada um, os arquivos alterados e o que passou nos testes. Quando o projeto não roda na máquina, a correção volta marcada como não testada. O teste novo entra no PR só quando o repositório já tem testes, no mesmo formato deles; nos outros, fica na máquina, e o PR descreve em linguagem simples o que foi testado e o resultado, sem instalar ferramenta de teste nem mexer em dependências. (Decidido por msilva em 07/12. Os três papéis e o Codex no lugar do Claude Code também foram decididos por msilva em 07/12, porque não há chave da Anthropic; o juiz roda na máquina, e a segunda rodada segue conferindo só por código.)
3. **Aviso de volta.** O arquivo novo no Cloud Storage gera um aviso no Pub/Sub, que o entrega a um endereço do LiveAgents com um token de identidade do Google. O LiveAgents confere o token, guarda o aviso na fila de resultados e acorda a segunda rodada. Quem chama o LiveAgents é o Google Cloud, não a máquina.
4. **Publicação.** A segunda rodada lê o arquivo e o confere antes de usar (Security 8). Só duas classes de problema passam, erro de funcionamento e exposição de dado ou segredo, e o código descarta as outras. Com o que sobrar, abre o PR (Interface 4), registra o efeito, avança a marca e avisa o dono (Interface 6). Sem achado, só avança a marca.

**Histórico de cada revisão.** O registro da revisão guarda o resultado, os achados mantidos, os descartados com o motivo, os arquivos da correção e o link do PR. Desde 08/12 guarda também o consumo de cada papel (modelo, duração e tokens), a lista que o investigador levantou antes do juiz e o relato dos testes, no mesmo registro e na cópia do Langfuse. Guarda ainda os problemas confirmados sem correção aceita e, por rodada de ajuste, cada correção recusada com o motivo; o consumo de um papel soma as rodadas em que ele rodou (PRO-1838). Guardam-se tokens e modelo, não valor em dinheiro; o preço é aplicado no relatório. Esse histórico é registro: o item fora do formato fica de fora sem recusar o resultado. Decidido por msilva em 08/12, que na ocasião recusou guardar a conversa inteira; a recusa foi revista no mesmo dia (parágrafo seguinte).

**Estado de cada revisão e trilha (PRO-1849, ADR 0070, decidido por msilva em 08/12).** Toda revisão disparada termina num desfecho registrado: PR aberto, sem achado, sem correção, falhou (com o motivo) ou sem resposta. O estado fica numa linha da fila comum, numa fila própria que a rodada nunca reclama como trabalho: em andamento ao disparar, depois concluída ou falha, com o desfecho, o resumo por etapa e o nome da trilha. msilva recusou derivar o estado do ledger e criar um tipo de ledger para a falha; o registro de disparo saiu do ledger, e as revisões em andamento, as leituras completas do dia e o intervalo de 24 horas leem da fila. A máquina que falha grava, pelo mesmo link do resultado, um arquivo de falha com a etapa, a mensagem de erro e o consumo até ali. A revisão que falha e a que passa da janela sem devolver nada mandam uma mensagem própria no canal de alertas das rotinas, e a rodada termina normalmente. A "sem resposta" é notada na próxima vez que a rotina acorda, sem agenda nova. Nenhuma revisão que falha é refeita sozinha, e a marca não anda nela. O resumo por etapa guarda, por chamada do Codex, a duração, os tokens, os passos, os comandos que falharam e o último passo, só com o tipo e o comando. A trilha é a saída completa do Codex, linha a linha e com a hora: vai para o mesmo bucket do resultado por um segundo link que só grava, some em sete dias e não dispara o aviso de resultado. Vale para a revisão que terminou e para a que falhou.

**Resumo por etapa mais rico (decidido por msilva em 09/12, a implementar).** O resumo por etapa passa a guardar também o custo em dólar, as buscas na web, a maior saída de comando e os avisos de limite da OpenAI. Hoje esses números só saem lendo a trilha à mão. A linha do tempo passo a passo no Langfuse (PRO-1850) segue no backlog: ela pede que alguém fora da máquina leia a trilha, o que este desenho proíbe.

Se o job morrer sem gravar nem o arquivo de falha, nenhum aviso chega e a marca não anda. A revisão fecha como "sem resposta" e alerta na próxima vez que a rotina acorda, e a próxima publicação no repositório revisa desde a marca, como no limite aceito abaixo.

Decidido por msilva em 07/12, no lugar de a rodada esperar o job: com revisões de minutos em série, algumas publicações seguidas passam do limite de 60 minutos de uma requisição no Cloud Run. Recusada também a máquina entregar o resultado direto ao LiveAgents, porque ela passaria a falar com a produção.

**4. Escrita no GitHub.** Uma porta comum nova, ao lado da de leitura, com três operações: criar branch, gravar arquivos nela e abrir PR. É um efeito declarado no manifesto do agente, com aprovação "nenhuma" escrita de forma explícita, porque o portão humano é o próprio PR. Esta decisão vira uma ADR nova, que substitui o ponto da ADR 0046 que recusou a escrita.

**5. Um PR por repositório de cada vez.** Os achados de uma revisão vão num único PR. Enquanto houver PR do agente aberto num repositório, ele não abre outro ali.

**6. Aviso.** O LiveAgents manda mensagem direta no Slack ao dono, com o link do PR e um resumo em duas frases. A regra de quem é o dono está em Resolved Issues. **Revisto em 09/12 (a implementar):** a mensagem do Slack e a descrição do PR passam a ser escritas por um agente do LiveAgents, fora da máquina de revisão, a partir do relatório que ela devolve. Nas palavras de msilva: "é importante a mensagem que será enviada ao Slack ser montada por um agente". Até aqui o código monta o PR num formato fixo, com o conteúdo de cada correção vindo do juiz, e o aviso no Slack não existe (da PRO-1818 só entrou o resumo do juiz). O agente escreve no lado do LiveAgents porque sabe para quem escreve e porque a mensagem vira fala dele na conversa, para responder quando o dono responder. Proposto e ainda não confirmado por msilva: o agente escreve sem ferramenta nenhuma, porque lê um relatório não confiável; o link do PR, a regra do segredo (Security 5) e os avisos fixos continuam em código; e o formato fixo de hoje serve de reserva se a escrita falhar.

**7. Recusa.** O GitHub avisa quando um PR é fechado. PR fechado sem merge grava os achados como recusados na memória do agente, e eles não voltam. A exceção é o PR que o próprio agente fecha por falta de resposta (Interface 9), que não conta como recusa. Fechado com ou sem merge, o aviso também dispara a revisão do que chegou desde a marca (Interface 2).

**8. Avaliação.** O agente declara uma suíte com repositórios de exemplo que têm problemas plantados e repositórios limpos, rodada pelo mesmo comando dos outros agentes.

**9. Cobrança.** Pedida por msilva depois do fechamento do doc, no mesmo dia ("tipo uma escalada de cobrança"). Uma rotina diária lista os PRs do agente que seguem abertos e mede há quanto tempo cada um espera. Passado o intervalo, o agente cobra de novo, na mesma conversa do aviso original, dizendo desde quando o PR está aberto. A cobrança sobe em degraus:

1. **Primeira cobrança, 3 dias depois da abertura do PR:** mensagem direta ao dono.
2. **Segunda cobrança, 7 dias depois da abertura:** mensagem direta ao dono e à próxima pessoa achada na procura do dono.
3. **Terceira cobrança, 14 dias depois da abertura:** aviso no canal #projetos, só com o nome do repositório e o link do PR.

Depois do terceiro degrau o agente para de cobrar. Se o repositório recebe uma publicação depois disso, o agente substitui o PR parado por um novo (Resolved Issues, "PR ignorado trava o repositório"). Os intervalos ficam em configuração, não no código, e os textos falam em "segunda cobrança" e na data, sem citar semana. A rotina diária existe só para medir o tempo dos PRs abertos; o gatilho da revisão continua sendo cada publicação.

**10. Normalização pelo assistente.** Desenhada em 08/12, a implementar. Pessoas autorizadas pedem, de dentro do assistente de IA, pelo servidor MCP do LiveAgents, que o revisor passe uma vez pelo código que já existe em repositórios escolhidos: ele lê o repositório inteiro, corrige e abre o PR como numa revisão comum. Só roda quando alguém pede e termina quando os repositórios pedidos passaram. É a automação que o CTO separou do agente proativo em 08/12, por DM: "um agente pro ativo corrigindo o que chega.. e uma automacao para normalizar o que tem.. que nao deveria ficar rodando". msilva escolheu o MCP, e não um comando no terminal nem o orquestrador no Slack (Alternativas 8 a 10).

São três operações:

1. **Candidatos**, só consulta. A pessoa informa um filtro, uma lista de repositórios ou "mudou nas últimas N horas", e um limite opcional. A resposta traz quem entra e quem fica de fora, com o motivo: PR do revisor aberto, revisão disparada nas últimas 24 horas, repositório que não existe na organização, arquivado, sem o aplicativo instalado ou acima do limite. Quando os candidatos passam do limite, os que entram são sorteados entre eles. O limite padrão é 5, e o máximo por pedido é 10.
2. **Normalizar**, que dispara. Recebe sempre uma lista explícita de repositórios, normalmente a resposta da consulta, confere de novo as mesmas regras, põe um pedido por repositório na fila do revisor e responde o que entrou e o que foi recusado. Só ela gasta, e roda exatamente o que a pessoa viu.
3. **Situação**, só consulta. Mostra os últimos pedidos e como cada um terminou: na fila, rodando, PR aberto com o link, sem problema encontrado ou falhou.

O nome digitado nunca é usado como veio. A organização é fixa na configuração, e cada nome é conferido no GitHub pelo aplicativo do revisor, que devolve o nome oficial; é esse que aparece na prévia e vai para a fila. Nome que não bate exatamente fica de fora, sem correção automática; o assistente pode sugerir um parecido, como pergunta. No filtro por período os nomes vêm dos avisos de publicação que o próprio GitHub mandou, que a fila guarda sem prazo, inclusive os descartados pelo sorteio; mudanças feitas enquanto o aplicativo esteve restrito ou desligado não aparecem.

O pedido entra na fila do revisor como um terceiro tipo de aviso, ao lado de publicação e PR fechado. A rodada que já existe faz o trabalho, na máquina isolada, com os três papéis, as rodadas de ajuste e o PR para o dono. O pedido não passa pelo sorteio de 20%, porque alguém escolheu os repositórios, mas respeita o intervalo de 24 horas, o PR aberto e os tetos de 3 revisões ao mesmo tempo e 10 leituras inteiras por dia; o que passar disso espera na fila. Com a normalização, o agente proativo deixa de ler o repositório inteiro no primeiro contato (Interface 2; Resolved Issues, "Leitura inteira no primeiro contato").

As ferramentas que os agentes expunham no MCP foram tiradas na PRO-1702; a do revisor volta a usar o mesmo caminho.

**Limite aceito.** Se o LiveAgents estiver fora do ar quando o aviso chegar, o evento se perde. A próxima publicação naquele repositório revisa tudo desde a marca. Um repositório que não receba mais nada fica com a última mudança sem revisão.

## Security

**1. Credencial própria.** O agente escreve com um aplicativo do GitHub criado para ele, e não com a conta de uma pessoa nem com o token de leitura que os outros agentes usam. As permissões são ler código, gravar código e abrir PR. A credencial fica só no processo da rodada, fora da API, do chat e da máquina isolada.

**2. A versão principal é protegida pelo código do agente, não pelo GitHub.** A permissão de gravar código vale para qualquer branch, e a maioria dos repositórios não protege a principal. A porta de escrita só cria branch com prefixo próprio e recusa qualquer outra, com teste que prova isso.

**3. O agente não mexe em automação.** O aplicativo não recebe a permissão de alterar os arquivos de automação do GitHub, então o próprio GitHub recusa. O agente também não propõe mudança em configuração de publicação.

**4. O código lido é texto não confiável.** Um arquivo pode trazer instrução escrita para enganar o agente de código, e a correção que ele devolve pode vir adulterada por isso. Três coisas seguram esse risco: a máquina onde ele trabalha não tem credencial de escrita; a parte que abre o PR não executa nada e só grava no repositório que foi lido, nunca em automação nem em configuração de publicação; e uma pessoa lê o PR antes de aceitar.

**5. Segredo achado não é repetido.** O texto do PR e o aviso no Slack dizem onde está o segredo, sem mostrar o valor. O PR avisa que tirar do arquivo não tira do histórico e que a chave precisa ser trocada.

**6. Registro.** Cada PR aberto fica gravado no registro de efeitos do LiveAgents, com repositório, commit revisado e achados.

**7. Endereço de entrada.** O LiveAgents passa a ter um endereço que o GitHub chama. Ele só aceita aviso com a assinatura do aplicativo do agente e recusa o resto. O conteúdo do aviso não é usado como código nem como instrução; serve só para dizer qual repositório mudou.

**8. Execução isolada.** O código dos repositórios só roda na máquina isolada, que é tratada como possivelmente comprometida. Ela recebe quatro coisas, todas de alcance mínimo: um acesso de leitura que vale só para o repositório daquela revisão e expira em uma hora; uma chave da OpenAI; um link que só grava o arquivo de resultado daquela revisão e expira em duas horas; e, desde a PRO-1849, um segundo link que só grava a trilha daquela revisão, com o mesmo prazo. Não tem credencial de escrita no GitHub, nem outro segredo de produção (banco, Slack, Linear, Langfuse), nem endereço do LiveAgents para chamar. A saída de rede é limitada por nome de domínio ao GitHub, à OpenAI, aos índices de pacotes e ao Cloud Storage (ADR 0069). Desde a PRO-1849 saem da máquina também o arquivo de falha e a trilha (ADR 0070): a trilha traz o código lido e pode trazer o valor de um segredo, fica só no bucket por sete dias, e o Slack e o Langfuse recebem só o repositório, a etapa e a mensagem de erro.

*Busca na web (09/12):* a busca do Codex roda nos servidores da OpenAI e não passa pela regra de rede da máquina; a documentação do Codex diz isso. A trilha do `livemode-geradores` tem 27 buscas, 10 delas abrindo um endereço direto, todas consultas a documentação. O texto de um repositório pode instruir o agente a abrir um endereço com trechos do código dentro. msilva decidiu manter a busca só em modo de cache, que usa um índice mantido pela OpenAI em vez de buscar páginas ao vivo e, segundo a documentação, reduz mas não elimina o risco; recusou desligar e recusou deixar como está. Falta fixar o modo na chamada e provar o que acontece ao abrir um endereço direto (Open Issue 8).

*Lacuna aceita por msilva em 07/12:* não há chave da Anthropic nem chave separada da OpenAI, e msilva não controla as chaves; a máquina usa a mesma chave da OpenAI do produto. Os domínios liberados aceitam gravação de qualquer conta (enviar a um repositório, publicar um pacote, mandar à própria OpenAI com outra chave) e a consulta de nomes passa pelo servidor de metadados, então uma máquina enganada, inclusive por um pacote malicioso instalado para rodar os testes, pode vazar a chave. Quem a tiver pode estourar o limite de gasto, que bloqueia todos os agentes, e a revisão divide esse limite com eles. Proposto e deixado para depois: um repasse no Cloud Run que guarda a chave fora da máquina, aceita só o token de identidade do job (uma hora), só deixa passar geração de texto e corta o revisor num teto diário. A lacuna fecha com chave separada ou com o repasse. O pior que uma máquina enganada consegue é gravar um resultado ruim no próprio arquivo, por isso a segunda rodada o confere antes de usar: só as duas classes de problema, só caminhos dentro do repositório, nenhum arquivo de automação nem de configuração de publicação. O endereço que recebe o aviso do Pub/Sub só aceita o token de identidade do Google emitido para o LiveAgents.

**9. Normalização pelo assistente (Interface 10).** O login do MCP não restringe ninguém: o grupo exigido no LiveAuth para o LiveAgents aceita qualquer e-mail da LiveMode, e vale para o servidor inteiro, não por ferramenta. Por isso a restrição fica dentro das ferramentas, numa lista própria de e-mails na configuração, que começa vazia; lista vazia quer dizer que ninguém usa. A lista inicial, decidida por msilva em 08/12, tem três pessoas: msilva, [[Thiago Saldanha]] e [[Gabrielle Ferreira]]. O e-mail comparado é o do login verificado pelo LiveAuth, nunca um campo do pedido, e a lista vale para as três operações: o disparo gasta e abre PR, e as consultas mostram nomes de repositórios privados. O pedido só carrega nomes de repositório; nenhum texto livre de quem pede chega ao modelo, e a instrução, o modelo e os limites continuam vindo do sistema. Cada pedido fica no registro permanente com quem pediu, quando e quais repositórios. Os freios de gasto não dependem de quem pede, e a máquina e as escritas não mudam (Security 1 a 8).

## Alternatives Considered

**1. Usar a revisão do aplicativo do Claude, já instalado em todos os repositórios.** Nos três repositórios em que está em uso, ele age sob pedido, sobre PR ou issue aberto por uma pessoa. Não cobre quem publica direto na versão principal, que é boa parte dos repositórios, e não propõe a correção como PR próprio. Recusada como solução única; pode conviver com o agente nos repositórios que usam PR.

**2. Usar o SonarQube Cloud, instalado em alguns repositórios.** Aponta problemas por regra fixa, em linguagem de engenheiro, e não corrige. Recusada: o achado precisa chegar como correção que a pessoa entende.

**3. Fazer o Sentinela rodar sozinho.** Ele roda na máquina de quem construiu, testa o site no ar e emite a nota oficial da empresa. Transformá-lo em rotina de servidor muda o produto de outra pessoa. Recusada para o MVP; os dois se complementam, e a ligação entre eles está em Open Issues.

**4. Revisar uma vez por dia, por rotina agendada.** Dispensa o endereço de entrada. Recusada por msilva: o achado chegaria até um dia depois da mudança. Uma rotina diária existe no desenho, mas só para a cobrança dos PRs parados (Interface 9).

**5. Só apontar, sem abrir PR.** O agente mandaria o achado no Slack ou abriria uma issue. Dispensa a permissão de escrita e tira quase todo o risco de segurança. Recusada por msilva: o agente abre PR e avisa o dono.

**6. Ler e propor sem rodar o código.** Era o desenho inicial: mais simples, sem máquina isolada, com revisão em segundos. Recusada por msilva em 04/12 ("o agente pode criar testes e rodá-los"): a correção chegaria sem teste a donos que em boa parte não são engenheiros, em repositórios que publicam sozinhos o que entra na versão principal. O custo da escolha é um MVP maior, com revisão de minutos e gasto maior por revisão.

**Etapa silenciosa antes de ligar (recusada por msilva em 04/12).** O agente rodaria nos 176 só anotando o que faria, sem abrir PR, até uma amostra ser conferida. Recusada: "o agente tem que ser proativo mesmo, essa é a ideia".

**7. Uma automação do GitHub dentro de cada repositório.** Exige colocar e manter um arquivo em 176 repositórios, e cada execução consome a cota de automação da organização. Recusada.

**Na normalização (Interface 10), decididas por msilva em 08/12:**

**8. Comando que roda tudo na máquina de quem pede.** Recusada: exigiria as credenciais de produção no computador da pessoa, e a rodada morreria se o terminal fechasse.

**9. Comando no terminal que só põe o pedido na fila.** Funcionaria, mas pede acesso ao banco de produção na máquina de quem pede, e a identidade seria a conta do Google Cloud, não um login verificado da pessoa. O MCP entrega o e-mail verificado pelo LiveAuth.

**10. Pedir pelo orquestrador no Slack.** Adiada: o revisor precisaria de perfil, porta de mensagens e instrução nova, com avaliação, e põe um modelo no meio de um pedido direto. Vale quando outras pessoas, que não usam o assistente, precisarem disparar.

**11. Aplicar o sorteio de 20% aos pedidos.** Recusada: o sorteio dá a mesma resposta para o mesmo repositório no mesmo dia, então escolheria os que o agente proativo já revisou, e o pedido rodaria em quase nenhum.

**12. Critério fixo, sem filtro no pedido** (sempre os que mudaram nas últimas 24 horas, com sorteio até 10). Recusada: o filtro é escolhido a cada pedido.

**13. Disparar direto pelo filtro, sem prévia.** Recusada: o disparo só aceita lista explícita, então roda exatamente o que a pessoa viu.

**14. Fechar o servidor MCP inteiro com um grupo no LiveAuth.** Recusada: restringiria também as ferramentas que outros agentes venham a expor.

**15. Reaproveitar a lista de administradores do painel.** Recusada: administrar o painel não é o mesmo que poder abrir PR em qualquer repositório da empresa.

**Na base do agente, pesquisadas em 09/12 só em documentação, sem rodar nada. msilva decidiu manter o Codex pela linha de comando:**

**16. SDK do Codex.** A versão em TypeScript chama a mesma linha de comando e troca os mesmos eventos, e a retomada de conversa já existe na própria linha de comando. Não acrescenta nada.

**17. SDK de agentes da OpenAI, laço próprio na API ou um framework** (Deep Agents, Pydantic AI, OpenHands, entre outros). Dão limite de passos, e alguns dão teto de gasto, mas o terminal deles é livre ou pede Docker, que a máquina de revisão não roda. O isolamento do papel que só lê passaria a ser nosso.

**18. Outro agente de código, aberto ou comercial, com a chave da OpenAI.** Nenhum junta melhor que o Codex rodar na nossa máquina, isolar leitura de escrita, responder em formato fixo e informar o consumo. O Qwen Code é o único aberto com isolamento por papel sem Docker.

**19. Claude Agent SDK.** Traz pronto o que falta no Codex: teto em dólar por execução, custo informado e limite de passos. Só roda com modelo Claude, e não há chave da Anthropic; o preço por token do modelo intermediário é igual ao do que usamos.

**20. Produto pronto de revisão.** Nenhum reage à publicação direta na versão principal, abre PR com correção e teste e cobre a organização sem configurar cada repositório. O GitHub Agentic Workflows roda o Codex com chave de API dentro da automação do GitHub, mas pede um arquivo em cada repositório, como a Alternativa 7.

## Open Issues

**1. O aplicativo do Claude já revisa algo na organização?** Conferido em 04/12 pela busca nos arquivos de automação: nenhum repositório revisa PR de forma automática. Três usam o Claude em automação, sempre sob pedido: `taxonomia-rastreabilidade-docs` e `taxonomia-app` respondem quando alguém o menciona, o `taxonomia-app` também revisa um PR quando recebe uma etiqueta, e o `workplacfacilitestime` implementa feedback de usuários. O aplicativo está instalado em todos os repositórios com permissão de gravar código e automação. Falta saber se a revisão gerenciada do aplicativo está ligada, porque ela não aparece nos arquivos dos repositórios. Próximo passo: perguntar a quem administra a organização.

**2. Ligação com o Sentinela.** Opções: independentes; o agente registra os achados no inventário do Sentinela; a nota do Sentinela decide por onde o agente começa. O inventário também seria mais uma fonte para achar o dono. Próximo passo: conversar com Carolina Bezerra.

**3. Fluxos do n8n.** Fora do MVP. Próximo passo: aguardar a resposta de Thiago Saldanha à sugestão de 03/12.

**4. Custo.** Não há estimativa para a primeira leitura dos 176 nem para o dia a dia. A chave de produção do LiveAgents bloqueia tudo quando estoura o limite de gasto; o desenho pedia chave própria, mas desde 07/12 o agente usa a do produto (Security 8), então o gasto é segurado pela rotina: poucas revisões ao mesmo tempo e poucas leituras completas por dia, com os números em configuração. Próximo passo: medir em cinco repositórios, junto de em quantos deles os testes rodam, antes de liberar os 176. Desde 07/12 a leitura completa acontece na primeira publicação de cada repositório (Interface 2), então ela começa no MVP antes dessa medição. Falta saber o limite mensal do projeto da OpenAI e quanto dele já foi usado, para fixar esses números.

**5. Os 12 repositórios sem e-mail da LiveMode nos commits.** Conferido em 04/12: o LiveAgents já busca pessoa no Slack por e-mail (cliente comum do Slack, `users.lookupByEmail`), então os passos 1 e 2 da procura do dono resolvem 106 dos 118 repositórios medidos. O passo 3 não resolveu nenhum dos 12 restantes na amostra de 100 commits por repositório.

**6. Quais são as regras do "padrão"?** Em 08/12 o CTO perguntou quais regras o revisor considera padrão, e a resposta foi as duas classes de hoje. "Normalizar" pode significar mais que isso, como convenções da empresa. msilva decidiu não fechar a questão por enquanto. Próximo passo: retomar com o CTO quando a POC tiver resultado.

**7. A leitura inteira esbarra no limite da OpenAI?** A primeira revisão real, em 08/12 no `livemode-geradores`, morreu no investigador depois de 5 minutos e 40 segundos, sem causa visível: o erro do Codex não sai da máquina. A normalização é toda feita de leituras inteiras, a parte mais exposta ao limite de 50 mil tokens por minuto visto em 07/12. Opções: levar só a mensagem de erro do Codex para o log antes de construir; testar na prática; puxar o freio até a TI confirmar o limite. msilva decidiu testar na prática, com as primeiras normalizações. Desde a PRO-1848 a mensagem de erro do Codex vai para o log da máquina, e com a PRO-1849 a falha fica registrada com o motivo e alerta; a causa da primeira falha segue sem prova.

**8. O modo de cache da busca faz pedido ao endereço aberto?** A documentação do Codex diz que o modo de cache usa um índice da OpenAI em vez de buscar páginas ao vivo, e não diz o que acontece quando o agente abre um endereço direto. Próximo passo: na prova do limite de saída, pedir ao agente que abra um endereço nosso e ver se o pedido chega; se chegar, voltar a msilva antes de soltar o freio.

## Resolved Issues

**Leitura inteira no primeiro contato (resolvida em 2026-12-08).** Desde 07/12, a primeira publicação de um repositório sem marca disparava a leitura dele inteiro (Interface 2). Com a normalização (Interface 10), a leitura inteira ganhou um lugar próprio. Opções: separar, com o agente proativo lendo só a mudança, ou manter as duas fazendo leitura inteira. msilva decidiu separar, como o CTO descreveu: o agente proativo passa a ler só a mudança que chegou, também no primeiro contato, e a leitura do repositório inteiro fica só na normalização. Em produção desde 09/12 (PRO-1857, release #709) e provado no repositório de teste `revisor-de-codigo-teste-3`.

**PR ignorado trava o repositório (resolvida em 2026-12-07).** Como só existe um PR do agente por repositório, um PR que ninguém decide impediria a revisão do que vier depois. Enquanto ninguém publica, o PR antigo fica aberto. Na primeira publicação depois da terceira cobrança, o agente fecha o PR dizendo que foi por falta de resposta, volta a marca para antes dele e abre um PR novo com os achados antigos e os novos; a cobrança recomeça no PR novo. Voltar a marca é o que impede a correção antiga de sumir, porque a revisão lê só o que vem depois da marca. O fechamento por falta de resposta não conta como recusa (Interface 7). Decidido por msilva, que recusou acrescentar os achados ao mesmo PR (cresce sem limite) e deixar o repositório travado.

**Desligar o agente ou tirar um repositório (resolvida em 2026-12-07).** O MVP não tem lista de repositórios fora da revisão nem chave que desligue o agente. Em emergência, desinstala-se o aplicativo do agente na organização, o que corta leitura e escrita de uma vez; reinstalar exige refazer a configuração. Um dono que peça para sair não é atendido no MVP. Decidido por msilva, que recusou a lista com chave geral e a chave geral sozinha.

**Código no provedor do modelo e no Langfuse (resolvida em 2026-12-07).** msilva aceitou enviar o código ao provedor do modelo ("código indo pra provedor do modelo não tem problema"). O Langfuse guarda só o resultado de cada revisão, gravado pela segunda rodada; os arquivos lidos e o raciocínio do agente de código ficam na máquina isolada e somem com ela, e a máquina segue sem acesso ao Langfuse. Recusado registrar também o caminho do agente de código, que guardaria código e segredos achados no Langfuse. Revisto em 08/12 (PRO-1849, ADR 0070): a saída completa do agente de código passa a sair da máquina, mas só para o bucket do resultado, por sete dias; o Langfuse continua só com o resultado e, na falha, com a etapa e a mensagem de erro.

**Prévia das branches do agente (resolvida em 2026-12-07).** A Vercel e a Cloudflare estão instaladas em todos os repositórios e publicam uma prévia de cada branch, então código proposto pelo agente roda numa prévia antes de alguém ler o PR. msilva aceitou no MVP, em vez de desligar a prévia projeto a projeto: explorar o risco exige plantar instrução num repositório da própria organização, e a prévia ajuda o dono a ver a correção rodando. Rever se algum repositório tiver chave de produção nas variáveis de prévia.

**Agente de código na máquina isolada (resolvida em 2026-12-07).** O job roda um agente de código pronto (PRO-1817), sem esperar a prova do Claude Agent SDK prevista no [[Construtor de agentes pelo MCP]]. Primeiro decidido o Claude Code; no mesmo dia msilva trocou pelo Codex da OpenAI, porque não há chave da Anthropic, e recusou o Claude pelo Vertex AI (sem chave, cobrado no Google). Também em 07/12 msilva pediu três papéis em sequência, investigador, executor e juiz, cada um com modelo e esforço próprios (Interface 3).

**Dono do repositório (resolvida em 2026-12-04).**

O GitHub não tem campo de dono para repositório de organização, e a conta do GitHub quase nunca mostra o e-mail. Cada commit, porém, carrega o e-mail de quem o escreveu. A medição de 04/12 leu os 100 commits mais recentes de cada repositório, 5.009 no total, em 118 dos 122: 3.583 (72%) têm e-mail da LiveMode, 589 e-mail pessoal, 403 o nome da máquina (`livemode.local`), 257 o e-mail oculto do GitHub e 175 o do Claude. Em 91 dos 118 repositórios, quem mais publica usa e-mail da LiveMode; 106 têm ao menos um autor assim; 12 não têm nenhum.

Primeira proposta: o autor mais frequente com e-mail da LiveMode e, sem ele, o grupo dos administradores. msilva pediu fallback no canal #projetos e que a procura se esgote antes dele.

O agente procura nesta ordem e para na primeira pessoa que o Slack reconhece como ativa:

1. Quem mais publicou nos commits recentes, com e-mail da LiveMode.
2. Os outros autores do repositório com e-mail da LiveMode, do que mais publicou ao que menos publicou.
3. O e-mail com o nome do computador da empresa (`usuario@livemode.local`), trocado pelo e-mail da LiveMode do mesmo usuário (`usuario@livemode.com`). O git usa esse e-mail quando a pessoa não configurou outro.

Se nenhuma fonte achar alguém, o aviso vai para o canal #projetos, dizendo que o dono não foi encontrado. Essa mensagem leva só o nome do repositório e o link do PR, sem descrever o problema, porque o canal é lido por muita gente.

Pessoa com conta desativada no Slack não conta como achada, e a procura segue. Casar o nome escrito no commit com o nome no Slack ficou de fora: acha mais gente, mas pode avisar a pessoa errada.

Revisto em 2026-12-07, com a conta de administrador da organização: são 176 repositórios (um arquivado, um só criado depois de 04/12), e não 122; a contagem de 04/12 veio de um acesso que não via todos. 168 têm commits, e 20 não têm nenhum autor com e-mail da LiveMode, e não 12. Nesses 20, os antigos passos 3 a 6 acharam uma pessoa só: a conta do GitHub vista em outro repositório, 0; administrador direto do repositório, 1 (`gestao-marcas`; a conta compartilhada `tech-livemode` aparece como administradora em 9 e não conta como pessoa); arquivo de responsáveis, 0; líder do projeto no Linear, 0. A troca de `livemode.local` acha 5 pessoas ativas no Slack (`gestao-marcas`, `hubti`, `n8n-k3s-manifests`, `lokka-equipe`, `snake`); a sexta (`cazetv-posts-app`) não está no Slack. msilva trocou os passos 3 a 6 por ela. Os outros 15 só têm commits de e-mail pessoal ou oculto (9 de um mesmo Gmail, 4 de outro, mais dois avulsos) e caem no #projetos. Diferente de casar nomes, a troca usa o próprio usuário da empresa, por isso não tem o mesmo risco de avisar a pessoa errada.

**Varrer tudo ou revisar o que entra (resolvida em 2026-12-04).** As duas coisas, com um mecanismo só: a marca do último commit revisado. A primeira leitura é do repositório inteiro; depois, só do que mudou. msilva decidiu começar por todos, não por um piloto. Revisto em 2026-12-08: o CTO pediu escopo menor para a POC, e a revisão passa a cair numa amostra sorteada (Interface 2). O mecanismo da marca não muda.

**Quem cria o aplicativo do agente no GitHub (resolvida em 2026-12-04).** Criar um aplicativo na organização exige ser administrador dela, e msilva é (conferido pelo GitHub em 04/12; são 11 administradores, entre eles o CTO). A organização já tem dois aplicativos próprios com o mesmo formato de permissão (ler e gravar código, abrir PR): `livestry` e `livemode-skills-sync`, da curadoria de skills. O do agente pede as mesmas permissões, é instalado em todos os repositórios e recebe os avisos de publicação e de PR. Por dar escrita em toda a organização, a criação é combinada com o CTO antes.
