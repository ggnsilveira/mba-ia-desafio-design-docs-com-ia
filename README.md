# Design Docs com IA: Sistema de Webhooks de Notificação de Pedidos

Entrega do desafio "Da Reunião ao Documento" do MBA FullCycle. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa com um Order Management System em produção decidiu, numa reunião de cerca de 55 minutos, construir webhooks que avisam clientes B2B quando o status de um pedido muda. Da reunião só ficou a transcrição ([TRANSCRICAO.md](TRANSCRICAO.md)). A tarefa foi transformar essa transcrição e o código existente (Node.js, TypeScript, Prisma e MySQL) num pacote de design docs pronto para o time começar a implementar: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade.

A exigência central é que nada seja inventado. Cada requisito, decisão ou restrição precisa apontar para uma fala (`[hh:mm] Nome`) ou para um arquivo real do código. O que a reunião descartou ou adiou não pode virar requisito, e o que ninguém decidiu tem de aparecer como questão em aberto. A entrega é só documental: `src/`, `prisma/` e `tests/` não foram alterados.

## Ferramentas de IA utilizadas

- **Claude Code (app desktop, modelo Claude Opus):** única ferramenta de IA. Leu o código e a transcrição, montou o inventário, escreveu todos os documentos e fez as checagens.
- **Scripts Python gerados pela própria IA durante o trabalho:** conferiram cada citação contra a transcrição, a existência de cada caminho de código e cada link entre documentos, e geraram o tracker a partir do inventário. São ferramentas de verificação, não de IA, e não fazem parte da entrega.

## Workflow adotado

O trabalho seguiu cinco fases, com uma parada para revisão ao fim de cada uma, depois uma avaliação independente e, por fim, uma conferência com o formato do curso, que o enunciado exige. A ordem é a sugerida no enunciado: decisões primeiro, PRD por último.

1. **Inventário.** Antes de qualquer documento, a IA montou um arquivo de trabalho, fora da entrega, com:
   - cada fala relevante da transcrição, com trecho literal, categoria (decisão, requisito, restrição, descartado, adiado, em aberto) e `[hh:mm] Nome`;
   - os valores canônicos (tentativas, backoff, timeout, tamanho de payload, carência da secret, intervalo de polling) e os conflitos entre eles;
   - os arquivos de código que a feature toca e o que cada um faz hoje;
   - as falas ambíguas, que a IA me trouxe como perguntas com as leituras possíveis. Eu escolhi a leitura de cada uma.
2. **ADRs e RFC**, escritos só a partir do inventário.
3. **FDD**, com a seção "Integração com o sistema existente" apoiada no mapa de código da fase 1.
4. **PRD e Tracker.** O tracker foi gerado por script a partir do inventário, e não escrito de memória.
5. **Autochecagem.** Foi feita critério a critério do enunciado, com grep de toda referência `[hh:mm] Nome` e de todo caminho citado, e com o confronto dos números com os valores canônicos.
6. **Avaliação independente.** Uma sessão nova, sem o histórico da escrita, fez o papel de corretor exigente. Na primeira rodada, só de leitura, ela comparou esta entrega com outras duas versões que eu tinha feito do mesmo desafio e listou os problemas por gravidade. Eu escolhi quais corrigir. Depois, a mesma sessão aplicou as correções que aprovei e reavaliou o resultado mais três vezes.
7. **Conferência com o formato do curso.** O enunciado pede que PRD, RFC e FDD sigam o formato apresentado no curso. Pedi que o avaliador conferisse a entrega também contra o material do professor: os prompts de PRD e de FDD, com seus esqueletos e checagens de consistência, e o plugin de ADRs. Aprovei a reestruturação do PRD e do FDD nesse formato e a remoção dos travessões. Nos ADRs, decidi manter a variante de MADR aceita pelo enunciado, sem passar para o MADR estrito do plugin.

Duas regras guiaram a interação:
- **Fronteira entre documentos:** cada conteúdo mora num lugar só, e os outros documentos usam link.
- **Lacunas:** quando faltava fonte, o texto diz "Proposta, validar com <papel>" ou a lacuna vira questão em aberto do RFC.

## Prompts customizados

Os três primeiros blocos vieram juntos, na primeira mensagem da sessão. Depois dela, as mensagens foram só respostas às paradas de cada fase e às perguntas sobre falas ambíguas. O quarto bloco abriu a sessão de avaliação.

**1. Regras de rastreabilidade e fronteira entre documentos.** É o centro contra alucinação: obriga a ter fonte, proíbe preencher lacunas em silêncio e manda perguntar quando a fala é ambígua.

```text
## Regras de rastreabilidade (valem para tudo)
1. Cada afirmação tem origem: [hh:mm] Nome da transcrição ou caminho real do
   código. Antes de citar, confira com grep se o falante e o sentido batem.
   Não troque palavras (ex.: "tentativas" ≠ "retentativas").
2. Sem fonte direta: escreva "Proposta, validar com <papel>" ou leve para as
   questões em aberto do RFC. Nunca preencha uma lacuna em silêncio.
3. Fala ambígua na reunião: registre as leituras possíveis como questão em
   aberto e me pergunte qual adotar.
4. O que foi descartado ou adiado nunca vira requisito.

## Fronteira entre documentos
PRD = por quê e o quê (negócio). RFC = proposta, alternativas e questões em
aberto, de 2 a 4 páginas, sem detalhe de implementação. ADR = uma decisão
fechada por arquivo. FDD = como construir. Cada conteúdo mora em um lugar
só; nos outros documentos, use link.

## Quantidade
Os mínimos dos critérios são piso, não alvo. Inclua tudo o que é rastreável
e relevante, e nada que não seja.
```

**2. Fases com parada para revisão.** Separa a coleta de fatos da escrita e faz o tracker sair do inventário. Também define como é a autochecagem.

```text
## Fases (pare ao fim de cada uma para eu revisar)
Fase 1: Inventário (arquivo de trabalho fora de docs/, não é entregável):
  a) Transcrição: tabela com id | categoria (decisão fechada, requisito,
     restrição, descartado, adiado, em aberto, detalhe secundário) |
     trecho LITERAL | [hh:mm] Nome.
  b) Valores canônicos: cada número decidido (tentativas, backoff, timeout,
     tamanho, carência, intervalo de polling) com a fonte. Aponte conflitos.
  c) Código: arquivos que a feature toca (changeStatus, erros, middlewares,
     roles, logger, schema Prisma), com o que cada um faz hoje.
Fase 2: ADRs e RFC, usando só o inventário.
Fase 3: FDD (com "Integração com o sistema existente" apoiada na fase 1c).
Fase 4: PRD e TRACKER (o tracker é gerado do inventário, não de memória).
Fase 5: Autochecagem: critério a critério (✅/❌ com arquivo e linha), grep
  de todo [hh:mm] Nome e de todo caminho citado, e confronto dos números com
  os valores canônicos. Liste o que corrigiu.
O README do processo fica para o fim, quando eu pedir.
```

**3. Limites da entrega.** Impede mexer no código e mantém o inventário fora do commit.

```text
Entrega só documental: edite apenas README.md e docs/. Não toque em src/,
prisma/, tests/ nem configs. Não commite.

Observação: o arquivo de inventário da Fase 1 deve ficar fora de docs/ e não
pode ir para o commit.
```

**4. Avaliação independente (trecho literal do pedido, feito numa sessão separada).** Põe um corretor sem o contexto da escrita para achar o que a autochecagem deixou passar. O pedido completo também descrevia as três versões comparadas (esta e duas anteriores minhas), com caminhos locais, e uma parte 2 de comparação entre elas; aqui ficam a abertura e a parte 1, sem cortes.

```text
Atue como AVALIADOR (corretor) exigente do desafio "Da Reunião ao Documento: Design Docs Gerados por IA" do MBA FullCycle. É uma revisão SOMENTE LEITURA: não altere nenhum arquivo, não commite, não dê push e não instale nada.

## Parte 1: avaliar cada versão separadamente

Para cada versão, verifique:

1. **Critérios de aceite.** Cada critério do enunciado, com ✅/⚠️/❌ e a evidência em arquivo:linha.
2. **Rastreabilidade.**
   - Extraia todas as citações [hh:mm] Nome e confira se cada uma existe na transcrição com o falante certo.
   - Por amostragem, confira se a fala sustenta a afirmação, sem trocar palavras (por exemplo, "tentativas" ≠ "retentativas").
   - Confira se os caminhos de código citados existem ou estão marcados como novos.
3. **Consistência de números.** Tentativas, backoff, timeout, 64 KB, 24 h, 10 s e 2 s, entre os documentos da versão.
4. **Fidelidade à reunião.**
   - Decisões inventadas.
   - Decisões importantes que ficaram de fora.
   - Itens descartados ou adiados que viraram requisito.
   - Lacunas preenchidas sem marca de proposta ou hipótese.
   - Afirmações falsas sobre o código existente.
5. **Fronteira entre documentos.**
   - O RFC tem de 2 a 4 páginas e não traz detalhe de implementação.
   - Não há duplicação onde caberia um link.
6. **Qualidade.**
   - ADRs: uma decisão fechada por arquivo, com alternativas reais.
   - FDD: dá para implementar a partir dele.
   - Tracker: tipos coerentes, cobertura de pelo menos 80%, pelo menos 70% de linhas TRANSCRICAO e pelo menos 5 linhas CODIGO, sem propostas disfarçadas de fala da reunião.
   - Legibilidade: tamanho e redundância.
7. **Diff com o upstream.** `git diff upstream/main --stat` toca só docs/ e README.md.
```

## Iterações e ajustes

Foram sete iterações principais: uma por fase, cada uma fechada com revisão antes da seguinte, a da avaliação independente e a da conferência com o formato do curso. Dentro delas, as checagens automáticas pegaram erros que a primeira versão da IA deixou passar.

**Falas ambíguas (fase 1).** A IA encontrou 10 pontos em que a transcrição admite mais de uma leitura e parou para perguntar. Os principais:
- **"5 tentativas"** ([09:17] Larissa): com 5 intervalos de backoff e "quase 15 horas" de janela, a conta só fecha se o envio inicial não for uma das 5. A frase ficou literal e a dúvida virou a questão Q2 do RFC.
- **Prazo do cliente:** foi citado como "fim do trimestre" e como "fim de novembro". Os dois entraram como risco e como questão em aberto.
- **Código de erro da URL http:** a reunião citou tanto "erro de validação" do Zod quanto `WEBHOOK_INVALID_URL`. Adotamos o segundo, checado fora do `validate()`.

**Citações erradas (fases 2 a 4).** Um script comparou cada trecho entre aspas com a fala indicada. Ele pegou:
- "últimas 100" escrito como citação, quando a fala é "últimos 100 webhooks";
- "tentativas" no lugar de "retentaria" na alternativa de 3 tentativas;
- quatro questões em aberto do RFC atribuídas a quem falou perto, não a quem disse a frase;
- a ordem dos falantes invertida num item de fora de escopo do PRD.

Na autochecagem final, um requisito não funcional trocava "tentativas" por "retentativas" e foi reescrito para seguir a fala de [09:17] Diego.

**Código citado como se existisse (fase 1).** O `src/worker.ts` aparecia como arquivo do projeto, mas ainda não existe. Passou a ser apresentado como arquivo novo, nomeado pela própria reunião ([09:11] Larissa). Os números de linha citados para `src/modules/users/user.routes.ts` também estavam errados e foram corrigidos.

**Exemplo técnico com defeito (fase 3).** O exemplo de verificação de HMAC no FDD quebrava quando a assinatura recebida tinha tamanho diferente da esperada. Ganhou a checagem de tamanho antes da comparação. O contrato de `PATCH` estava sem exemplo de resposta e também foi completado.

**Tracker desalinhado (fase 4).** Na primeira geração, 46 linhas do tracker apontavam uma fonte que não aparecia junto do item no documento:
- algumas tabelas tinham só o link para o ADR, sem a fala de origem;
- 12 falas citadas nos documentos não estavam no inventário.

As fontes foram acrescentadas e o inventário completado, até zero divergências. Também saíram do tracker 5 linhas que eram só referências a outros itens ou propostas já listadas à parte.

**Conflito com o template (fase 5).** O `docs/adrs/README.md` original mandava nomear ADRs como `0001-…`, o que contradiz o formato exigido. Ele virou um índice dos ADRs.

**Avaliação independente (fase 6).** O avaliador achou problemas que as checagens por script não pegam, porque a citação existia mas o conteúdo saía do que a reunião disse:
- **Rota fora das opções da reunião.** A listagem usava `GET /webhooks?customerId=`, mas a reunião só admitiu o `customer_id` “no body ou no path” ([09:32] Larissa). Virou `GET /customers/:customerId/webhooks`.
- **Lacunas preenchidas sem marca.** “`FAILED` é a falha temporária” estava como decisão no ADR-003 e no FDD, e a meta de 100% do PRD não dizia que era derivada. As duas viraram proposta, e o significado do estado “falhou” virou a questão Q14 do RFC.
- **Proposta que piorava o risco que devia mitigar.** O FDD recusava uma nova rotação de secret durante as 24 h de convivência, o que deixaria uma secret vazada valendo. Passou a propor que a segunda rotação derrube a secret mais antiga.
- **Efeitos no código existente que faltavam.** Apagar um customer com webhook cai no erro P2003 do Prisma, que o `error.middleware.ts` não trata e devolve 500. E o worker precisa de `JWT_SECRET`, porque o `env.ts` exige essa variável ao ser importado pelo logger e pelo `database.ts`. Os dois pontos entraram no FDD.
- **Falas principais erradas no tracker.** Quatro linhas apontavam uma fala vizinha em vez da que sustenta o item, por exemplo o critério de que só um ADMIN reprocessa e o reprocessamento fica registrado, que vem de [09:36] Sofia e não de [09:18] Diego.
- **Riscos repetidos.** Os mesmos riscos estavam no PRD, no RFC e no FDD. Cada um ficou só no documento da sua altura (produto, arquitetura ou implementação), com link entre eles.
- **Formato dos ADRs.** O Status era um item da lista de metadados e virou a seção `## Status`, como pede o enunciado.

Uma segunda rodada da avaliação, sobre a versão corrigida, achou efeitos colaterais da própria correção: o resumo do RFC ainda falava em 13 questões, a nova rota de listagem não cabia no router montado em `/webhooks`, e três critérios de aceite do FDD afirmavam como fato o que o corpo do documento marcava como proposta. Os três foram ajustados.

**Formato do curso (fase 7).** Até aqui, o avaliador só usava os critérios de aceite do enunciado, e a entrega passava em todos. Quando ele conferiu também o formato do curso, apareceram lacunas:
- **PRD:** os requisitos funcionais eram uma linha de tabela, sem fluxo principal, exceções, erros previstos e prioridade. Faltavam a seção "Arquitetura e abordagem", os requisitos não funcionais por categoria (com disponibilidade) e o plano de contingência de cada risco.
- **FDD:** faltavam suposições e restrições, parâmetros com valor default, invariantes, spans e amostragem de tracing, dashboards e alertas, versões mínimas das dependências e contingência nos riscos.
- **Estilo:** os prompts do professor pedem para não usar travessões, e eles apareciam em títulos, links e no tracker.

Tudo o que a reunião não definiu, como prioridades, meta de disponibilidade e planos de contingência, entrou como "Proposta, validar com <papel>" e ganhou linha na seção de propostas do tracker.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [docs/PRD.md](docs/PRD.md): problema, público, objetivos, escopo e o que ficou fora, requisitos no formato do curso, arquitetura em resumo, riscos com contingência e critérios de aceitação.
2. [docs/RFC.md](docs/RFC.md): a proposta técnica, as 11 alternativas descartadas na reunião e as 14 questões em aberto.
3. [docs/adrs/](docs/adrs/README.md): 8 ADRs, um por decisão. Os seis primeiros são as decisões principais da reunião; o 007 e o 008 tratam de payload e de filtro de status.
4. [docs/FDD.md](docs/FDD.md): modelo de dados, fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e integração com o código existente.
5. [docs/TRACKER.md](docs/TRACKER.md): origem de cada item, com 417 linhas. São 82% da transcrição e 18% do código, e as 69 propostas sem fonte direta ficam numa seção à parte.

Tudo o que aparece como "Proposta, validar com <papel>" não veio da reunião e precisa da confirmação da pessoa indicada.
