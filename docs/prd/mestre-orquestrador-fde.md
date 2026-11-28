# Mestre — núcleo do orquestrador FDE (primeiro corte)

## Objetivo
Sergio Otavio submete tickets de clientes ao orquestrador Mestre, que conduz cada ticket pelos estágios FDE com travas de confiança, checagens automáticas e aprovação humana, para medir quantos tickets chegam a protótipo pronto sem código manual.

## Regras de negócio

### Ticket e run
- RN-1: **Ticket** é o pedido de um cliente que o Mestre deve transformar em protótipo pronto. Campos:
  - `id`: gerado pelo orquestrador na criação;
  - `origem`: um entre `ticket` (chamado de suporte), `transcricao` (transcrição de reunião) e `dados` (despejo de dados). Só classifica; não muda o comportamento;
  - `texto`: o pedido em texto livre, obrigatório e não vazio;
  - `criadoPor`: identificador de quem submeteu, obrigatório e não vazio.
- RN-2: Cada ticket gera exatamente um **run**, a execução do ticket pelos estágios. O run guarda a **fonte única de verdade**: o ticket, o enunciado do problema, as versões de artefato de cada estágio e os riscos registrados. Neste corte, riscos só são acrescentados, nunca fechados.

### Estágios
- RN-3: A ordem fixa é 1 → 2 → 3 → 5 → 6. O estágio 4 está fora deste corte e nunca é visitado.
- RN-4: Os estágios 2, 3 e 5 são **automatizados**: cada um tem um agente. Os estágios 1 e 6 são **humanos**: não têm agente neste corte e só terminam por aprovação.
  - Estágio 1: o aprovador escreve o enunciado do problema a partir do texto do ticket. Até essa aprovação, o enunciado fica vazio.
  - Estágio 6: o aprovador informa `codigoManual` (sim ou não), e o run fica `concluido`.
- RN-5: Contrato do agente: recebe a fonte de verdade e devolve `artefato`, `confianca` (número de 0 a 1), `checagens` (lista com pelo menos um item `{nome, passou}`) e, opcionalmente, `viradaProducao` (sim ou não). Neste corte não há agente real: o núcleo é testado com agentes falsos.

### Ações e avanço
- RN-6: As ações sobre um run são **criar**, **avançar**, **aprovar** e **rejeitar**. Cada "avançar" executa o agente do estágio atual uma única vez; o Mestre não encadeia estágios sozinho.
- RN-7: O resultado de cada execução é avaliado nesta ordem, e a primeira regra que se aplica decide:
  1. o agente lançou exceção → `falha_agente` (CE-3);
  2. `viradaProducao = sim` → `recusado_seguranca` (RN-13);
  3. resultado inválido → `falha_agente` (CE-2);
  4. alguma checagem falhou → `bloqueado_checagem`, mesmo com confiança alta;
  5. `confianca` abaixo do limiar do estágio → `bloqueado_confianca`;
  6. caso contrário, o estágio passa.
- RN-8: O limiar padrão é 0,8 e pode ser configurado para cada estágio automatizado. Confiança igual ao limiar passa.
- RN-9: Quando um estágio passa, o run vai para o próximo estágio em `aguardando_execucao`; ao chegar ao estágio 6, fica em `aguardando_humano`. Se a fronteira tiver trava humana configurada, o run fica no estágio atual em `aguardando_humano` até a aprovação.
- RN-10: Travas humanas são obrigatórias ao fim dos estágios 1 e 6, e opcionais, por configuração, nas fronteiras 2→3 e 3→5.
- RN-11: Cada execução do agente conta uma tentativa no estágio, e toda tentativa que não passa registra um risco com o estágio e o motivo. Se a 3ª tentativa terminar em bloqueio ou `falha_agente`, o run vai para `aguardando_humano` com o risco "tentativas esgotadas", e o agente não executa uma 4ª vez.

### Aprovação humana
- RN-12: Aprovar e rejeitar só valem com o run em `aguardando_humano`.
  - Aprovar exige `aprovadorId` não vazio, mais o enunciado no estágio 1 e `codigoManual` no estágio 6. Leva o run ao próximo estágio, ou a `concluido` no estágio 6. Com tentativas esgotadas, aprovar faz o estágio passar por decisão humana.
  - Rejeitar exige `aprovadorId` e `motivo` não vazios e leva o run a `rejeitado`.

### Segurança, versões e auditoria
- RN-13: Nenhum agente faz virada para produção. Resultado com `viradaProducao = sim`, em qualquer estágio, é recusado: o artefato não é gravado e o run vai para `recusado_seguranca`.
- RN-14: Artefatos são versionados por acréscimo: cada resultado válido (que passou ou foi bloqueado) gera uma nova versão do artefato do estágio, numerada a partir de 1. Nenhuma versão é sobrescrita.
- RN-15: A trilha de auditoria recebe um evento por criação, execução de agente (com o resultado), espera por humano (com o motivo: estágio humano, trava configurada ou tentativas esgotadas), aprovação, rejeição e conclusão. Cada evento tem `runId`, estágio, tipo, horário e, quando houver, confiança e `aprovadorId`. A trilha **nunca** guarda texto livre: texto do ticket, enunciado, conteúdo de artefato, motivo de rejeição ou mensagem de erro (o repositório já tem contrato de privacidade em `architecture.md`).

### Estados do run
- RN-16: Estados possíveis:
  - `aguardando_execucao`: estágio automatizado esperando "avançar";
  - `bloqueado_confianca`, `bloqueado_checagem` e `falha_agente`: a última tentativa não passou e ainda há tentativas; "avançar" executa o agente de novo;
  - `aguardando_humano`: esperando aprovação ou rejeição;
  - terminais: `concluido`, `rejeitado` e `recusado_seguranca`. Run terminal não aceita nenhuma ação.

### Métrica e restrição do corte
- RN-17: **Taxa de protótipo pronto sem código manual** = runs `concluido` com `codigoManual = não` ÷ runs encerrados (`concluido`, `rejeitado` e `recusado_seguranca`). Runs em andamento ficam fora da conta. O resultado é uma fração de 0 a 1.
- RN-18: Neste corte, runs ficam em memória, atrás de uma interface de armazenamento. O adaptador Supabase vem no próximo corte, pois exige migration e aprovação.

## Critérios de aceitação
- CA-1: Dado um ticket com `origem`, `texto` e `criadoPor` válidos, quando o run é criado, então o ticket recebe um `id` e o run fica no estágio 1 em `aguardando_humano`, com enunciado vazio, nenhum artefato e nenhum risco.
- CA-2: Dado um run no estágio 1, quando é aprovado com `aprovadorId` e enunciado, então o enunciado fica gravado na fonte de verdade e o run vai para o estágio 2 em `aguardando_execucao`.
- CA-3: Dado o estágio 1 aprovado e agentes que sempre passam, quando o run é avançado repetidas vezes, então os estágios visitados são 2, 3, 5 e 6, nessa ordem, o estágio 4 nunca aparece e o run para no estágio 6 em `aguardando_humano`.
- CA-4: Dado um agente com confiança 0,8 (igual ao limiar padrão) e todas as checagens passando, quando o estágio é avançado, então o run vai para o próximo estágio.
- CA-5: Dado um agente com confiança 0,79 e todas as checagens passando, quando o estágio é avançado, então o run fica no mesmo estágio em `bloqueado_confianca` e um risco de confiança é registrado.
- CA-6: Dado um agente com a checagem `schema_valido` falhando, com confiança 0,95 e, em outro caso, 0,5, quando o estágio é avançado, então nos dois casos o run fica em `bloqueado_checagem` e o risco registrado cita `schema_valido`.
- CA-7: Dado um run em `aguardando_humano`, quando se tenta avançar, então a ação é recusada com `aguardando_aprovacao`, nenhum agente é executado e o run não muda.
- CA-8: Dada trava humana configurada na fronteira 3→5, quando o estágio 3 passa, então o run fica no estágio 3 em `aguardando_humano`; depois da aprovação, vai para o estágio 5 em `aguardando_execucao`.
- CA-9: Dado limiar 0,9 no estágio 5 e o padrão 0,8 no estágio 3, quando os agentes dos dois estágios devolvem 0,85 com checagens passando, então o estágio 3 passa e o estágio 5 fica em `bloqueado_confianca`.
- CA-10: Dado um estágio bloqueado que é avançado de novo, quando o agente devolve outro artefato, então a fonte de verdade guarda as versões 1 e 2 desse estágio, cada uma com seu conteúdo.
- CA-11: Dados um ticket, um enunciado, artefatos e um motivo de rejeição com marcadores de texto únicos, quando o run é criado, aprovado no estágio 1, avançado até o estágio 6 e rejeitado, então cada ação gera um evento com `runId`, estágio, tipo e horário, e nenhum evento contém nenhum dos marcadores.
- CA-12: Dado um agente do estágio 5 que devolve `viradaProducao = sim`, quando o estágio é avançado, então nenhum artefato é gravado, o run vai para `recusado_seguranca` e a recusa fica na trilha.
- CA-13: Dado um agente que não passa em nenhuma de 3 execuções no mesmo estágio, quando a 3ª termina, então o run vai para `aguardando_humano` com o risco "tentativas esgotadas", e um novo avançar é recusado sem executar o agente pela 4ª vez.
- CA-14: Dado um run com tentativas esgotadas, quando é aprovado, então vai para o próximo estágio, e a trilha mostra a espera com motivo "tentativas esgotadas" seguida da aprovação com o `aprovadorId`.
- CA-15: Dado um run no estágio 6, quando é aprovado com `codigoManual = não`, então o run fica `concluido` com esse valor gravado.
- CA-16: Dados 5 runs encerrados (3 concluídos sem código manual, 1 concluído com código manual e 1 rejeitado) e 1 run em andamento, quando a taxa é calculada, então o resultado é 0,6.

## Fora do escopo
- Agentes reais (Discovery, Integration, Solution, Deployment, Ops), chamadas a LLM, RAG e memória vetorial ou em grafo.
- Estágio 4 (Meta-Agent designer).
- Persistência em Supabase, migrations, políticas RLS, autenticação Clerk e interface web.
- Anexos no ticket e integração com sistemas de chamados (Zendesk, Jira etc.).
- Reabrir tentativas, fechar riscos e editar o enunciado depois do estágio 1.
- Encadear estágios automaticamente e ações simultâneas sobre o mesmo run.
- Deploy, CI/CD e virada para produção.
- Ligação com o `triage-service/`: o Mestre é independente dele.

## Casos de erro
- CE-1: Ticket com `texto` vazio ou só com espaços, `origem` fora da lista ou `criadoPor` vazio → erro `ticket_invalido`; nenhum run é criado.
- CE-2: Resultado inválido do agente (`confianca` ausente, `NaN` ou fora de [0,1]; `checagens` ausente ou vazia; `artefato` ausente) → `falha_agente`; conta tentativa e registra risco e evento; nenhum artefato é gravado.
- CE-3: Agente lança exceção → mesmo tratamento do CE-2. O risco registra só "exceção do agente", e a mensagem de erro não vai para a trilha.
- CE-4: Aprovar sem `aprovadorId`, aprovar o estágio 1 sem enunciado, aprovar o estágio 6 sem `codigoManual`, ou rejeitar sem `aprovadorId` ou sem `motivo` → erro `aprovacao_invalida`; o run não muda.
- CE-5: Aprovar ou rejeitar um run que não está em `aguardando_humano` → erro `nao_aguardando_aprovacao`; o run não muda.
- CE-6: Qualquer ação com `runId` inexistente → erro `run_nao_encontrado`.
- CE-7: Qualquer ação sobre run terminal (`concluido`, `rejeitado` ou `recusado_seguranca`) → erro `run_encerrado`; o run não muda.
- CE-8: Configuração com limiar fora de [0,1] ou `NaN`, limiar para estágio não automatizado, trava fora das fronteiras 2→3 e 3→5, ou estágio automatizado sem agente → erro `configuracao_invalida`; o orquestrador não é criado.
- CE-9: Taxa calculada sem nenhum run encerrado → `null`, nunca 0 nem divisão por zero.
