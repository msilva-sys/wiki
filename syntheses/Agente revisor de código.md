---
type: synthesis
status: draft
updated: 2026-12-07
aliases: [agente revisor de código, code reviewer, revisor de código, agente que revisa os repos]
tags: [agent-flow, liveagents, github, design-doc, code-review, security]
---

# Agente revisor de código

> [!note] Desmembrado em 2026-12-07, com MVP para 2026-12-09
> O CTO pediu rapidez; msilva fixou o MVP para quarta, 09/12, e o resto para 18/12. Issue-mãe PRO-1800 (prazo 18/12). MVP: PRO-1816 (aplicativo, aviso do GitHub, escrita só em branch própria, ADR), PRO-1817 (revisão e teste em job no Cloud Run rodando o Codex em três papéis, no lugar da prova do Agent SDK; ligado nos 176 só para o que mudar daqui em diante) e PRO-1818 (aviso ao dono pelos passos 1 e 2, com fallback no #projetos). Para 18/12: PRO-1819 (cobrança e recusa), PRO-1820 (passos 3 a 6), PRO-1821 (custo em cinco e primeira leitura dos 176) e PRO-1822 (suíte de avaliação). Para caber, a Opta de 08/12 passou para 11/12 e o painel do [[Airtable Proxy]] (PRO-671) para 18/12. O aplicativo do GitHub é criado por msilva, administrador da organização, combinado antes com o CTO.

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

1. **Todo repositório da organização é revisado sem alguém pedir.** Os 176 entram desde o início, e um repositório novo entra sozinho.
2. **O achado chega como correção pronta e testada.** Cada problema vira um PR que explica, em linguagem de quem não é engenheiro, o que estava errado, o risco e o que a correção muda. O agente escreve um teste para a correção, roda esse teste e os que o repositório já tem, e o PR diz o que passou. Onde o projeto não roda, o PR sai marcado como não testado.
3. **O dono fica sabendo.** Quem responde pelo repositório recebe um aviso com o link do PR. Nenhum PR do agente fica aberto sem que alguém tenha sido avisado.
4. **A pessoa decide.** O agente só propõe. Uma correção recusada não é proposta de novo.
5. **Pouco e relevante.** O agente abre PR para problema que quebra o funcionamento ou expõe dado, e não para gosto de estilo. O dono de um repositório não recebe uma fila de PRs que o faça ignorar todos.

## Non-goals

- **Substituir o Sentinela.** O agente não dá nota, não mantém o inventário e não decide quem recebe endereço oficial. Ele também não testa o site no ar; lê só o código.
- **Barrar código.** O agente não impede ninguém de publicar. Ele revisa e propõe; não é uma trava na entrada.
- **Aceitar a própria correção.** O agente não faz merge e não escreve na versão principal de nenhum repositório.
- **Opinar sobre estilo.** Organização do código, nomes, sugestão de melhoria e dependência desatualizada sem risco conhecido ficam de fora.
- **Garantir que a correção está certa.** O teste do agente reduz o risco, mas não substitui a conferência de quem aceita. (Até a revisão de 04/12 havia aqui o non-goal "rodar o código dos repositórios"; msilva decidiu que o agente cria e roda testes.)
- **Cobrir o que está fora da organização no GitHub.** Fluxos do n8n e repositórios em conta pessoal não entram neste MVP.
- **Painel de acompanhamento.** Não há tela com o estado dos 176 repositórios nesta versão.

## Interfaces

**1. Gatilho.** O GitHub avisa o LiveAgents a cada publicação na versão principal de qualquer repositório da organização. O aviso vem do aplicativo do agente, configurado uma vez para a organização inteira, então repositório novo já entra. O LiveAgents confere a assinatura do aviso, guarda o evento na fila comum (ADR 0042) e acorda a rodada do agente. msilva pediu reação a cada mudança; o rascunho anterior era uma rotina diária.

**2. O que é lido.** Para cada repositório, o agente guarda o último commit que revisou e lê só o que mudou desde essa marca. Várias publicações seguidas no mesmo repositório viram uma revisão só. Se já existe PR do agente aberto ali, o evento é descartado sem perda, porque a marca não anda enquanto o PR está aberto. Quando o dono decide o PR, o aviso de PR fechado (Interface 7) dispara a revisão de tudo desde a marca. As mudanças que vieram de um PR do próprio agente ficam fora da leitura: se o intervalo só tem commits do agente, a marca avança sem revisão. Decidido por msilva em 07/12, no lugar de dar à fila comum um estado de espera, que pediria uma ADR substituindo a 0042.

Repositório sem marca é lido inteiro na primeira publicação que chegar, e a marca é gravada ali. Os que não recebem publicação não têm evento que dispare a leitura; eles são lidos à parte, uma vez, espalhados em várias rodadas. Decidido por msilva em 07/12, no lugar de ler só a publicação: a leitura completa começa já no MVP, sem esperar a medição de custo.

**3. Julgamento, correção e teste.** O trabalho acontece numa máquina isolada: um job no Cloud Run, criado para cada revisão e descartado no fim, que roda o Codex, o agente de código da OpenAI (molde do [[Construtor de agentes pelo MCP]]). A revisão passa por duas rodadas do LiveAgents com a máquina no meio, e nenhuma espera a outra:

1. **Disparo.** A rodada que consome a fila de revisões monta o pacote e cria o job: o repositório e o intervalo a revisar (Interface 2); um acesso ao GitHub só de leitura, só daquele repositório, válido por uma hora; o critério mantido no Langfuse (ADR 0003), lido pela rodada; e um link do Cloud Storage que só grava o arquivo de resultado daquela revisão, válido por duas horas. A rodada encerra sem esperar, e várias revisões rodam ao mesmo tempo.
2. **Trabalho.** Dentro da máquina, um script fixo chama o Codex três vezes, uma por papel, cada uma com modelo e esforço de raciocínio próprios, que a rodada passa junto do pacote:
   - **Investigador**, só leitura: lê o que mudou desde a marca e lista os achados, com a classe e o lugar de cada um. Sem achado, a máquina grava "sem achado" e encerra ali.
   - **Executor**: escreve a correção e um teste para cada achado e roda esse teste junto dos que o repositório já tem.
   - **Juiz**, só leitura: confere cada achado e a correção (o problema é real, está nas duas classes, o teste prova a correção) e descarta o que não se sustenta, com o motivo.

   Só o que o juiz mantém segue para o arquivo. A máquina grava pelo link um único arquivo: os achados com a classe de cada um, os arquivos alterados e o que passou nos testes. Quando o projeto não roda na máquina, a correção volta marcada como não testada. O teste novo entra no PR só quando o repositório já tem testes, no mesmo formato deles; nos outros, fica na máquina, e o PR descreve em linguagem simples o que foi testado e o resultado, sem instalar ferramenta de teste nem mexer em dependências. (Decidido por msilva em 07/12. Os três papéis e o Codex no lugar do Claude Code também foram decididos por msilva em 07/12, porque não há chave da Anthropic; o juiz roda na máquina, e a segunda rodada segue conferindo só por código.)
3. **Aviso de volta.** O arquivo novo no Cloud Storage gera um aviso no Pub/Sub, que o entrega a um endereço do LiveAgents com um token de identidade do Google. O LiveAgents confere o token, guarda o aviso na fila de resultados e acorda a segunda rodada. Quem chama o LiveAgents é o Google Cloud, não a máquina.
4. **Publicação.** A segunda rodada lê o arquivo e o confere antes de usar (Security 8). Só duas classes de problema passam, erro de funcionamento e exposição de dado ou segredo, e o código descarta as outras. Com o que sobrar, abre o PR (Interface 4), registra o efeito, avança a marca e avisa o dono (Interface 6). Sem achado, só avança a marca.

Se o job morrer sem gravar o arquivo, nenhum aviso chega e a marca não anda; a próxima publicação no repositório revisa desde a marca, como no limite aceito abaixo.

Decidido por msilva em 07/12, no lugar de a rodada esperar o job: com revisões de minutos em série, algumas publicações seguidas passam do limite de 60 minutos de uma requisição no Cloud Run. Recusada também a máquina entregar o resultado direto ao LiveAgents, porque ela passaria a falar com a produção.

**4. Escrita no GitHub.** Uma porta comum nova, ao lado da de leitura, com três operações: criar branch, gravar arquivos nela e abrir PR. É um efeito declarado no manifesto do agente, com aprovação "nenhuma" escrita de forma explícita, porque o portão humano é o próprio PR. Esta decisão vira uma ADR nova, que substitui o ponto da ADR 0046 que recusou a escrita.

**5. Um PR por repositório de cada vez.** Os achados de uma revisão vão num único PR. Enquanto houver PR do agente aberto num repositório, ele não abre outro ali.

**6. Aviso.** O LiveAgents manda mensagem direta no Slack ao dono, com o link do PR e um resumo em duas frases. A regra de quem é o dono está em Resolved Issues.

**7. Recusa.** O GitHub avisa quando um PR é fechado. PR fechado sem merge grava os achados como recusados na memória do agente, e eles não voltam. A exceção é o PR que o próprio agente fecha por falta de resposta (Interface 9), que não conta como recusa. Fechado com ou sem merge, o aviso também dispara a revisão do que chegou desde a marca (Interface 2).

**8. Avaliação.** O agente declara uma suíte com repositórios de exemplo que têm problemas plantados e repositórios limpos, rodada pelo mesmo comando dos outros agentes.

**9. Cobrança.** Pedida por msilva depois do fechamento do doc, no mesmo dia ("tipo uma escalada de cobrança"). Uma rotina diária lista os PRs do agente que seguem abertos e mede há quanto tempo cada um espera. Passado o intervalo, o agente cobra de novo, na mesma conversa do aviso original, dizendo desde quando o PR está aberto. A cobrança sobe em degraus:

1. **Primeira cobrança, 3 dias depois da abertura do PR:** mensagem direta ao dono.
2. **Segunda cobrança, 7 dias depois da abertura:** mensagem direta ao dono e à próxima pessoa achada na procura do dono.
3. **Terceira cobrança, 14 dias depois da abertura:** aviso no canal #projetos, só com o nome do repositório e o link do PR.

Depois do terceiro degrau o agente para de cobrar. Se o repositório recebe uma publicação depois disso, o agente substitui o PR parado por um novo (Resolved Issues, "PR ignorado trava o repositório"). Os intervalos ficam em configuração, não no código, e os textos falam em "segunda cobrança" e na data, sem citar semana. A rotina diária existe só para medir o tempo dos PRs abertos; o gatilho da revisão continua sendo cada publicação.

**Limite aceito.** Se o LiveAgents estiver fora do ar quando o aviso chegar, o evento se perde. A próxima publicação naquele repositório revisa tudo desde a marca. Um repositório que não receba mais nada fica com a última mudança sem revisão.

## Security

**1. Credencial própria.** O agente escreve com um aplicativo do GitHub criado para ele, e não com a conta de uma pessoa nem com o token de leitura que os outros agentes usam. As permissões são ler código, gravar código e abrir PR. A credencial fica só no processo da rodada, fora da API, do chat e da máquina isolada.

**2. A versão principal é protegida pelo código do agente, não pelo GitHub.** A permissão de gravar código vale para qualquer branch, e a maioria dos repositórios não protege a principal. A porta de escrita só cria branch com prefixo próprio e recusa qualquer outra, com teste que prova isso.

**3. O agente não mexe em automação.** O aplicativo não recebe a permissão de alterar os arquivos de automação do GitHub, então o próprio GitHub recusa. O agente também não propõe mudança em configuração de publicação.

**4. O código lido é texto não confiável.** Um arquivo pode trazer instrução escrita para enganar o agente de código, e a correção que ele devolve pode vir adulterada por isso. Três coisas seguram esse risco: a máquina onde ele trabalha não tem credencial de escrita; a parte que abre o PR não executa nada e só grava no repositório que foi lido, nunca em automação nem em configuração de publicação; e uma pessoa lê o PR antes de aceitar.

**5. Segredo achado não é repetido.** O texto do PR e o aviso no Slack dizem onde está o segredo, sem mostrar o valor. O PR avisa que tirar do arquivo não tira do histórico e que a chave precisa ser trocada.

**6. Registro.** Cada PR aberto fica gravado no registro de efeitos do LiveAgents, com repositório, commit revisado e achados.

**7. Endereço de entrada.** O LiveAgents passa a ter um endereço que o GitHub chama. Ele só aceita aviso com a assinatura do aplicativo do agente e recusa o resto. O conteúdo do aviso não é usado como código nem como instrução; serve só para dizer qual repositório mudou.

**8. Execução isolada.** O código dos repositórios só roda na máquina isolada, que é tratada como possivelmente comprometida. Ela recebe três coisas, todas de alcance mínimo: um acesso de leitura que vale só para o repositório daquela revisão e expira em uma hora; uma chave da OpenAI; e um link que só grava o arquivo de resultado daquela revisão e expira em duas horas. Não tem credencial de escrita no GitHub, nem outro segredo de produção (banco, Slack, Linear, Langfuse), nem endereço do LiveAgents para chamar. A saída de rede é limitada por nome de domínio ao GitHub, à OpenAI, aos índices de pacotes e ao Cloud Storage (ADR 0069).

*Lacuna aceita por msilva em 07/12:* não há chave da Anthropic nem chave separada da OpenAI, e msilva não controla as chaves; a máquina usa a mesma chave da OpenAI do produto. Os domínios liberados aceitam gravação de qualquer conta (enviar a um repositório, publicar um pacote, mandar à própria OpenAI com outra chave) e a consulta de nomes passa pelo servidor de metadados, então uma máquina enganada, inclusive por um pacote malicioso instalado para rodar os testes, pode vazar a chave. Quem a tiver pode estourar o limite de gasto, que bloqueia todos os agentes, e a revisão divide esse limite com eles. Proposto e deixado para depois: um repasse no Cloud Run que guarda a chave fora da máquina, aceita só o token de identidade do job (uma hora), só deixa passar geração de texto e corta o revisor num teto diário. A lacuna fecha com chave separada ou com o repasse. O pior que uma máquina enganada consegue é gravar um resultado ruim no próprio arquivo, por isso a segunda rodada o confere antes de usar: só as duas classes de problema, só caminhos dentro do repositório, nenhum arquivo de automação nem de configuração de publicação. O endereço que recebe o aviso do Pub/Sub só aceita o token de identidade do Google emitido para o LiveAgents.

## Alternatives Considered

**1. Usar a revisão do aplicativo do Claude, já instalado em todos os repositórios.** Nos três repositórios em que está em uso, ele age sob pedido, sobre PR ou issue aberto por uma pessoa. Não cobre quem publica direto na versão principal, que é boa parte dos repositórios, e não propõe a correção como PR próprio. Recusada como solução única; pode conviver com o agente nos repositórios que usam PR.

**2. Usar o SonarQube Cloud, instalado em alguns repositórios.** Aponta problemas por regra fixa, em linguagem de engenheiro, e não corrige. Recusada: o achado precisa chegar como correção que a pessoa entende.

**3. Fazer o Sentinela rodar sozinho.** Ele roda na máquina de quem construiu, testa o site no ar e emite a nota oficial da empresa. Transformá-lo em rotina de servidor muda o produto de outra pessoa. Recusada para o MVP; os dois se complementam, e a ligação entre eles está em Open Issues.

**4. Revisar uma vez por dia, por rotina agendada.** Dispensa o endereço de entrada. Recusada por msilva: o achado chegaria até um dia depois da mudança. Uma rotina diária existe no desenho, mas só para a cobrança dos PRs parados (Interface 9).

**5. Só apontar, sem abrir PR.** O agente mandaria o achado no Slack ou abriria uma issue. Dispensa a permissão de escrita e tira quase todo o risco de segurança. Recusada por msilva: o agente abre PR e avisa o dono.

**6. Ler e propor sem rodar o código.** Era o desenho inicial: mais simples, sem máquina isolada, com revisão em segundos. Recusada por msilva em 04/12 ("o agente pode criar testes e rodá-los"): a correção chegaria sem teste a donos que em boa parte não são engenheiros, em repositórios que publicam sozinhos o que entra na versão principal. O custo da escolha é um MVP maior, com revisão de minutos e gasto maior por revisão.

**Etapa silenciosa antes de ligar (recusada por msilva em 04/12).** O agente rodaria nos 176 só anotando o que faria, sem abrir PR, até uma amostra ser conferida. Recusada: "o agente tem que ser proativo mesmo, essa é a ideia".

**7. Uma automação do GitHub dentro de cada repositório.** Exige colocar e manter um arquivo em 176 repositórios, e cada execução consome a cota de automação da organização. Recusada.

## Open Issues

**1. O aplicativo do Claude já revisa algo na organização?** Conferido em 04/12 pela busca nos arquivos de automação: nenhum repositório revisa PR de forma automática. Três usam o Claude em automação, sempre sob pedido: `taxonomia-rastreabilidade-docs` e `taxonomia-app` respondem quando alguém o menciona, o `taxonomia-app` também revisa um PR quando recebe uma etiqueta, e o `workplacfacilitestime` implementa feedback de usuários. O aplicativo está instalado em todos os repositórios com permissão de gravar código e automação. Falta saber se a revisão gerenciada do aplicativo está ligada, porque ela não aparece nos arquivos dos repositórios. Próximo passo: perguntar a quem administra a organização.

**2. Ligação com o Sentinela.** Opções: independentes; o agente registra os achados no inventário do Sentinela; a nota do Sentinela decide por onde o agente começa. O inventário também seria mais uma fonte para achar o dono. Próximo passo: conversar com Carolina Bezerra.

**3. Fluxos do n8n.** Fora do MVP. Próximo passo: aguardar a resposta de Thiago Saldanha à sugestão de 03/12.

**4. Custo.** Não há estimativa para a primeira leitura dos 176 nem para o dia a dia. A chave de produção do LiveAgents bloqueia tudo quando estoura o limite de gasto; o desenho pedia chave própria, mas desde 07/12 o agente usa a do produto (Security 8), então o gasto é segurado pela rotina: poucas revisões ao mesmo tempo e poucas leituras completas por dia, com os números em configuração. Próximo passo: medir em cinco repositórios, junto de em quantos deles os testes rodam, antes de liberar os 176. Desde 07/12 a leitura completa acontece na primeira publicação de cada repositório (Interface 2), então ela começa no MVP antes dessa medição. Falta saber o limite mensal do projeto da OpenAI e quanto dele já foi usado, para fixar esses números.

**5. Os 12 repositórios sem e-mail da LiveMode nos commits.** Conferido em 04/12: o LiveAgents já busca pessoa no Slack por e-mail (cliente comum do Slack, `users.lookupByEmail`), então os passos 1 e 2 da procura do dono resolvem 106 dos 118 repositórios medidos. O passo 3 não resolveu nenhum dos 12 restantes na amostra de 100 commits por repositório. ## Resolved Issues

**PR ignorado trava o repositório (resolvida em 2026-12-07).** Como só existe um PR do agente por repositório, um PR que ninguém decide impediria a revisão do que vier depois. Enquanto ninguém publica, o PR antigo fica aberto. Na primeira publicação depois da terceira cobrança, o agente fecha o PR dizendo que foi por falta de resposta, volta a marca para antes dele e abre um PR novo com os achados antigos e os novos; a cobrança recomeça no PR novo. Voltar a marca é o que impede a correção antiga de sumir, porque a revisão lê só o que vem depois da marca. O fechamento por falta de resposta não conta como recusa (Interface 7). Decidido por msilva, que recusou acrescentar os achados ao mesmo PR (cresce sem limite) e deixar o repositório travado.

**Desligar o agente ou tirar um repositório (resolvida em 2026-12-07).** O MVP não tem lista de repositórios fora da revisão nem chave que desligue o agente. Em emergência, desinstala-se o aplicativo do agente na organização, o que corta leitura e escrita de uma vez; reinstalar exige refazer a configuração. Um dono que peça para sair não é atendido no MVP. Decidido por msilva, que recusou a lista com chave geral e a chave geral sozinha.

**Código no provedor do modelo e no Langfuse (resolvida em 2026-12-07).** msilva aceitou enviar o código ao provedor do modelo ("código indo pra provedor do modelo não tem problema"). O Langfuse guarda só o resultado de cada revisão, gravado pela segunda rodada; os arquivos lidos e o raciocínio do agente de código ficam na máquina isolada e somem com ela, e a máquina segue sem acesso ao Langfuse. Recusado registrar também o caminho do agente de código, que guardaria código e segredos achados no Langfuse.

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

**Varrer tudo ou revisar o que entra (resolvida em 2026-12-04).** As duas coisas, com um mecanismo só: a marca do último commit revisado. A primeira leitura é do repositório inteiro; depois, só do que mudou. msilva decidiu começar por todos, não por um piloto.

**Quem cria o aplicativo do agente no GitHub (resolvida em 2026-12-04).** Criar um aplicativo na organização exige ser administrador dela, e msilva é (conferido pelo GitHub em 04/12; são 11 administradores, entre eles o CTO). A organização já tem dois aplicativos próprios com o mesmo formato de permissão (ler e gravar código, abrir PR): `livestry` e `livemode-skills-sync`, da curadoria de skills. O do agente pede as mesmas permissões, é instalado em todos os repositórios e recebe os avisos de publicação e de PR. Por dar escrita em toda a organização, a criação é combinada com o CTO antes.
