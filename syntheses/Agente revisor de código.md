---
type: synthesis
status: draft
updated: 2026-12-04
aliases: [agente revisor de código, code reviewer, revisor de código, agente que revisa os repos]
tags: [agent-flow, liveagents, github, design-doc, code-review, security]
---

# Agente revisor de código

> [!note] Desmembrado em 2026-12-07, com MVP para 2026-12-09
> O CTO pediu rapidez; msilva fixou o MVP para quarta, 09/12, e o resto para 18/12. Issue-mãe PRO-1800 (prazo 18/12). MVP: PRO-1816 (aplicativo, aviso do GitHub, escrita só em branch própria, ADR), PRO-1817 (revisão e teste em job no Cloud Run rodando o Claude Code, no lugar da prova do Agent SDK; ligado nos 122 só para o que mudar daqui em diante) e PRO-1818 (aviso ao dono pelos passos 1 e 2, com fallback no #projetos). Para 18/12: PRO-1819 (cobrança e recusa), PRO-1820 (passos 3 a 6), PRO-1821 (custo em cinco e primeira leitura dos 122) e PRO-1822 (suíte de avaliação). Para caber, a Opta de 08/12 passou para 11/12 e o painel do [[Airtable Proxy]] (PRO-671) para 18/12. O aplicativo do GitHub é criado por msilva, administrador da organização, combinado antes com o CTO.

Design doc montado com msilva em 2026-12-04 (sessão de `/design-doc`), seção por seção. Conteúdo aprovado em chat. Em 2026-12-04 virou a issue PRO-1800. Cópia para sign-off do time no Linear, sem nomes de pessoas: [Design doc: agente revisor de código](https://linear.app/projetos-livemode/document/design-doc-agente-revisor-de-codigo-63709340720c) (projeto Infra do Fluxo Agêntico). Sistema-alvo: [[Agent Flow]] (repo `livemode-fluxo-agentico`).

Origem: pedido falado de [[Thiago Saldanha]] a msilva em 2026-12-02 ("MVP de um agente que consiga revisar o código nos repos da livemode-org", nas palavras de msilva na DM a [[Gabrielle Ferreira]] em 03/12, que confirmou o alinhamento). Em 03/12 msilva propôs a ele por DM unir a ideia ao [[Sentinela]] e monitorar também o n8n; sem resposta até 04/12.

## Objective

Dar à LiveMode uma revisão de código que acontece sem alguém precisar pedir.

Hoje a organização tem 122 repositórios no GitHub, 88 deles com código novo no último mês. A única checagem comum é o [[Sentinela]], que depende de quem construiu rodar o comando. O que muda entre uma checagem e outra não é lido por ninguém.

O MVP é um agente do LiveAgents que lê o código dos repositórios da organização, abre um PR com a correção do que encontrou, testada quando o repositório permite, e avisa o dono do repositório. O dono decide se aceita; o agente nunca altera a versão principal sozinho.

## Background

A LiveMode tem 122 repositórios na organização `livemode-org`, todos privados e nenhum arquivado (contagem de 04/12 com o acesso de msilva). Boa parte foi construída com assistente de IA por pessoas de áreas de negócio, dentro do programa de governança que tem o Sentinela como peça central (leitura de msilva e do agente a partir dos nomes dos repositórios; não medido).

O Sentinela mede segurança em dois momentos: no início do projeto e antes de o link circular. Quem roda é a própria pessoa que construiu. Ele não acompanha o que muda depois, e não cobre qualidade do código fora de segurança.

Em 24/11 Thiago Saldanha perguntou no #projetos se havia "agentes integrados no git validando o que entra". [[Carolina Bezerra]] respondeu que não há nada organizado. Em 02/12 ele pediu o MVP deste agente.

O LiveAgents já lê repositórios da organização por uma porta comum, só leitura (ADR 0046), usada hoje para medir atividade de projeto. Nenhum agente escreve no GitHub: o curador de skills entrega o veredito ao LiveStry, e é ele que abre o PR. O uso de PR varia muito entre os repositórios: numa amostra de quatro, um tem mais de 100 PRs e outro não tem nenhum. Muita gente publica direto na versão principal.

## Goals

1. **Todo repositório da organização é revisado sem alguém pedir.** Os 122 entram desde o início, e um repositório novo entra sozinho.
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
- **Painel de acompanhamento.** Não há tela com o estado dos 122 repositórios nesta versão.

## Interfaces

**1. Gatilho.** O GitHub avisa o LiveAgents a cada publicação na versão principal de qualquer repositório da organização. O aviso vem do aplicativo do agente, configurado uma vez para a organização inteira, então repositório novo já entra. O LiveAgents confere a assinatura do aviso, guarda o evento na fila comum (ADR 0042) e acorda a rodada do agente. msilva pediu reação a cada mudança; o rascunho anterior era uma rotina diária.

**2. O que é lido.** Para cada repositório, o agente guarda o último commit que revisou e lê só o que mudou desde essa marca. Várias publicações seguidas no mesmo repositório viram uma revisão só. Se já existe PR do agente aberto ali, o evento fica guardado e a revisão acontece quando o dono decidir o PR.

A primeira leitura dos 122, de repositório inteiro, não tem evento que a dispare. Ela roda à parte, uma vez, espalhada em várias rodadas.

**3. Julgamento, correção e teste.** O trabalho acontece numa máquina isolada, criada para cada revisão e descartada no fim. Ela recebe uma cópia do repositório e o critério mantido no Langfuse (ADR 0003). Lá dentro, um agente de código aponta os problemas, escreve a correção e um teste para ela, e roda esse teste junto dos que o repositório já tem. A máquina devolve só o resultado: os achados, a mudança proposta e o que passou nos testes. Só duas classes de problema passam: erro de funcionamento e exposição de dado ou segredo. Quando o projeto não roda na máquina, a correção volta marcada como não testada. O desenho da máquina segue o do [[Construtor de agentes pelo MCP]]: um job no Cloud Run, que não escreve em nada.

**4. Escrita no GitHub.** Uma porta comum nova, ao lado da de leitura, com três operações: criar branch, gravar arquivos nela e abrir PR. É um efeito declarado no manifesto do agente, com aprovação "nenhuma" escrita de forma explícita, porque o portão humano é o próprio PR. Esta decisão vira uma ADR nova, que substitui o ponto da ADR 0046 que recusou a escrita.

**5. Um PR por repositório de cada vez.** Os achados de uma revisão vão num único PR. Enquanto houver PR do agente aberto num repositório, ele não abre outro ali.

**6. Aviso.** O LiveAgents manda mensagem direta no Slack ao dono, com o link do PR e um resumo em duas frases. A regra de quem é o dono está em Resolved Issues.

**7. Recusa.** O GitHub avisa quando um PR é fechado. PR fechado sem merge grava os achados como recusados na memória do agente, e eles não voltam.

**8. Avaliação.** O agente declara uma suíte com repositórios de exemplo que têm problemas plantados e repositórios limpos, rodada pelo mesmo comando dos outros agentes.

**9. Cobrança.** Pedida por msilva depois do fechamento do doc, no mesmo dia ("tipo uma escalada de cobrança"). Uma rotina diária lista os PRs do agente que seguem abertos e mede há quanto tempo cada um espera. Passado o intervalo, o agente cobra de novo, na mesma conversa do aviso original, dizendo desde quando o PR está aberto. A cobrança sobe em degraus:

1. **Primeira cobrança, 3 dias depois da abertura do PR:** mensagem direta ao dono.
2. **Segunda cobrança, 7 dias depois da abertura:** mensagem direta ao dono e à próxima pessoa achada na procura do dono.
3. **Terceira cobrança, 14 dias depois da abertura:** aviso no canal #projetos, só com o nome do repositório e o link do PR.

Depois do terceiro degrau o agente para de cobrar. Os intervalos ficam em configuração, não no código, e os textos falam em "segunda cobrança" e na data, sem citar semana. A rotina diária existe só para medir o tempo dos PRs abertos; o gatilho da revisão continua sendo cada publicação.

**Limite aceito.** Se o LiveAgents estiver fora do ar quando o aviso chegar, o evento se perde. A próxima publicação naquele repositório revisa tudo desde a marca. Um repositório que não receba mais nada fica com a última mudança sem revisão.

## Security

**1. Credencial própria.** O agente escreve com um aplicativo do GitHub criado para ele, e não com a conta de uma pessoa nem com o token de leitura que os outros agentes usam. As permissões são ler código, gravar código e abrir PR. A credencial fica só no processo da rodada, fora da API, do chat e da máquina isolada.

**2. A versão principal é protegida pelo código do agente, não pelo GitHub.** A permissão de gravar código vale para qualquer branch, e a maioria dos repositórios não protege a principal. A porta de escrita só cria branch com prefixo próprio e recusa qualquer outra, com teste que prova isso.

**3. O agente não mexe em automação.** O aplicativo não recebe a permissão de alterar os arquivos de automação do GitHub, então o próprio GitHub recusa. O agente também não propõe mudança em configuração de publicação.

**4. O código lido é texto não confiável.** Um arquivo pode trazer instrução escrita para enganar o agente de código, e a correção que ele devolve pode vir adulterada por isso. Três coisas seguram esse risco: a máquina onde ele trabalha não tem credencial de escrita; a parte que abre o PR não executa nada e só grava no repositório que foi lido, nunca em automação nem em configuração de publicação; e uma pessoa lê o PR antes de aceitar.

**5. Segredo achado não é repetido.** O texto do PR e o aviso no Slack dizem onde está o segredo, sem mostrar o valor. O PR avisa que tirar do arquivo não tira do histórico e que a chave precisa ser trocada.

**6. Registro.** Cada PR aberto fica gravado no registro de efeitos do LiveAgents, com repositório, commit revisado e achados.

**7. Endereço de entrada.** O LiveAgents passa a ter um endereço que o GitHub chama. Ele só aceita aviso com a assinatura do aplicativo do agente e recusa o resto. O conteúdo do aviso não é usado como código nem como instrução; serve só para dizer qual repositório mudou.

**8. Execução isolada.** O código dos repositórios só roda na máquina isolada, que é tratada como possivelmente comprometida. Ela tem dois segredos: um acesso de leitura que vale só para o repositório daquela revisão, e uma chave do modelo própria, com limite de gasto separado. Não tem credencial de escrita no GitHub nem segredo de produção (banco, Slack, Linear, Langfuse). A saída de rede é limitada ao GitHub, ao provedor do modelo e aos índices de pacotes. A rodada confere o que a máquina devolve antes de usar: só caminhos dentro do repositório, e nenhum arquivo de automação.

## Alternatives Considered

**1. Usar a revisão do aplicativo do Claude, já instalado em todos os repositórios.** Nos três repositórios em que está em uso, ele age sob pedido, sobre PR ou issue aberto por uma pessoa. Não cobre quem publica direto na versão principal, que é boa parte dos repositórios, e não propõe a correção como PR próprio. Recusada como solução única; pode conviver com o agente nos repositórios que usam PR.

**2. Usar o SonarQube Cloud, instalado em alguns repositórios.** Aponta problemas por regra fixa, em linguagem de engenheiro, e não corrige. Recusada: o achado precisa chegar como correção que a pessoa entende.

**3. Fazer o Sentinela rodar sozinho.** Ele roda na máquina de quem construiu, testa o site no ar e emite a nota oficial da empresa. Transformá-lo em rotina de servidor muda o produto de outra pessoa. Recusada para o MVP; os dois se complementam, e a ligação entre eles está em Open Issues.

**4. Revisar uma vez por dia, por rotina agendada.** Dispensa o endereço de entrada. Recusada por msilva: o achado chegaria até um dia depois da mudança. Uma rotina diária existe no desenho, mas só para a cobrança dos PRs parados (Interface 9).

**5. Só apontar, sem abrir PR.** O agente mandaria o achado no Slack ou abriria uma issue. Dispensa a permissão de escrita e tira quase todo o risco de segurança. Recusada por msilva: o agente abre PR e avisa o dono.

**6. Ler e propor sem rodar o código.** Era o desenho inicial: mais simples, sem máquina isolada, com revisão em segundos. Recusada por msilva em 04/12 ("o agente pode criar testes e rodá-los"): a correção chegaria sem teste a donos que em boa parte não são engenheiros, em repositórios que publicam sozinhos o que entra na versão principal. O custo da escolha é um MVP maior, com revisão de minutos e gasto maior por revisão.

**Etapa silenciosa antes de ligar (recusada por msilva em 04/12).** O agente rodaria nos 122 só anotando o que faria, sem abrir PR, até uma amostra ser conferida. Recusada: "o agente tem que ser proativo mesmo, essa é a ideia".

**7. Uma automação do GitHub dentro de cada repositório.** Exige colocar e manter um arquivo em 122 repositórios, e cada execução consome a cota de automação da organização. Recusada.

## Open Issues

> [!note] Resolvida em parte em 2026-12-07
> msilva: "código indo pra provedor do modelo não tem problema". Fica aberto só o registro no Langfuse (guardar o código ou só o resultado).

**1. O código sai para o provedor do modelo e para o Langfuse.** O registro de cada chamada guarda o que o modelo recebeu, o que incluiria o código e os segredos encontrados. Opções: aceitar como está; guardar no registro só o resultado, sem o código; excluir repositórios marcados como sensíveis. Próximo passo: perguntar a Thiago Saldanha.

> [!note] Resolvida em 2026-12-07: prévia aceita no MVP
> msilva escolheu aceitar a prévia das branches do agente, em vez de desligá-la projeto a projeto. Motivo: explorar o risco exige plantar instrução num repositório da própria organização, e a prévia ajuda o dono a ver a correção rodando. Rever se algum repositório tiver chave de produção nas variáveis de prévia.

**2. Cada branch do agente publica uma prévia.** A Vercel e a Cloudflare estão instaladas em todos os repositórios e publicam uma prévia de cada branch. Se o agente for enganado e propuser código ruim, esse código roda numa prévia antes de alguém ler o PR. Opções: aceitar o risco; desligar a prévia para as branches do agente, projeto a projeto. Próximo passo: medir quantos repositórios publicam prévia e levar a Thiago Saldanha.

**3. O aplicativo do Claude já revisa algo na organização?** Conferido em 04/12 pela busca nos arquivos de automação: nenhum repositório revisa PR de forma automática. Três usam o Claude em automação, sempre sob pedido: `taxonomia-rastreabilidade-docs` e `taxonomia-app` respondem quando alguém o menciona, o `taxonomia-app` também revisa um PR quando recebe uma etiqueta, e o `workplacfacilitestime` implementa feedback de usuários. O aplicativo está instalado em todos os repositórios com permissão de gravar código e automação. Falta saber se a revisão gerenciada do aplicativo está ligada, porque ela não aparece nos arquivos dos repositórios. Próximo passo: perguntar a quem administra a organização.

**4. Ligação com o Sentinela.** Opções: independentes; o agente registra os achados no inventário do Sentinela; a nota do Sentinela decide por onde o agente começa. O inventário também seria mais uma fonte para achar o dono. Próximo passo: conversar com Carolina Bezerra.

**5. Fluxos do n8n.** Fora do MVP. Próximo passo: aguardar a resposta de Thiago Saldanha à sugestão de 03/12.

**6. Custo.** Não há estimativa para a primeira leitura dos 122 nem para o dia a dia. A chave de produção do LiveAgents bloqueia tudo quando estoura o limite de gasto, então o agente usa chave própria. Próximo passo: medir em cinco repositórios, junto de em quantos deles os testes rodam, antes de liberar os 122.

**7. Os 12 repositórios sem e-mail da LiveMode nos commits.** Conferido em 04/12: o LiveAgents já busca pessoa no Slack por e-mail (cliente comum do Slack, `users.lookupByEmail`), então os passos 1 e 2 da procura do dono resolvem 106 dos 118 repositórios medidos. O passo 3 não resolveu nenhum dos 12 restantes na amostra de 100 commits por repositório. Eles dependem dos passos 4 a 6, ainda não medidos. Próximo passo: medir os passos 4 a 6 nesses 12 antes de codar.

**8. PR ignorado trava o repositório.** Como só existe um PR do agente por repositório, um PR que ninguém decide impede a revisão do que vier depois, mesmo passadas as três cobranças. Opções: o agente acrescenta os achados novos ao mesmo PR; ou fecha o PR depois da terceira cobrança e abre outro quando houver mudança. Próximo passo: decidir antes de codar a cobrança.

**9. Qual agente de código roda na máquina isolada.** É a mesma pergunta aberta no desenho do [[Construtor de agentes pelo MCP]] (a prova do Claude Agent SDK). Próximo passo: fazer a prova uma vez, servindo aos dois.

## Resolved Issues

**Dono do repositório (resolvida em 2026-12-04).**

O GitHub não tem campo de dono para repositório de organização, e a conta do GitHub quase nunca mostra o e-mail. Cada commit, porém, carrega o e-mail de quem o escreveu. A medição de 04/12 leu os 100 commits mais recentes de cada repositório, 5.009 no total, em 118 dos 122: 3.583 (72%) têm e-mail da LiveMode, 589 e-mail pessoal, 403 o nome da máquina (`livemode.local`), 257 o e-mail oculto do GitHub e 175 o do Claude. Em 91 dos 118 repositórios, quem mais publica usa e-mail da LiveMode; 106 têm ao menos um autor assim; 12 não têm nenhum.

Primeira proposta: o autor mais frequente com e-mail da LiveMode e, sem ele, o grupo dos administradores. msilva pediu fallback no canal #projetos e que a procura se esgote antes dele.

O agente procura nesta ordem e para na primeira pessoa que o Slack reconhece como ativa:

1. Quem mais publicou nos commits recentes, com e-mail da LiveMode.
2. Os outros autores do repositório com e-mail da LiveMode, do que mais publicou ao que menos publicou.
3. A conta do GitHub de cada autor, procurada nos outros repositórios da organização até aparecer com e-mail da LiveMode.
4. Quem tem acesso direto de administração ao repositório, ligado à pessoa pelo mesmo caminho do passo 3.
5. O arquivo de responsáveis do repositório, quando existe.
6. O líder do projeto no Linear, quando o repositório está vinculado a um projeto.

Se nenhuma fonte achar alguém, o aviso vai para o canal #projetos, dizendo que o dono não foi encontrado. Essa mensagem leva só o nome do repositório e o link do PR, sem descrever o problema, porque o canal é lido por muita gente.

Pessoa com conta desativada no Slack não conta como achada, e a procura segue. Casar o nome escrito no commit com o nome no Slack ficou de fora: acha mais gente, mas pode avisar a pessoa errada.

**Varrer tudo ou revisar o que entra (resolvida em 2026-12-04).** As duas coisas, com um mecanismo só: a marca do último commit revisado. A primeira leitura é do repositório inteiro; depois, só do que mudou. msilva decidiu começar pelos 122, não por um piloto.

**Quem cria o aplicativo do agente no GitHub (resolvida em 2026-12-04).** Criar um aplicativo na organização exige ser administrador dela, e msilva é (conferido pelo GitHub em 04/12; são 11 administradores, entre eles o CTO). A organização já tem dois aplicativos próprios com o mesmo formato de permissão (ler e gravar código, abrir PR): `livestry` e `livemode-skills-sync`, da curadoria de skills. O do agente pede as mesmas permissões, é instalado em todos os repositórios e recebe os avisos de publicação e de PR. Por dar escrita em toda a organização, a criação é combinada com o CTO antes.
