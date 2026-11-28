# Mestre — núcleo do orquestrador FDE (primeiro corte)

## Objetivo
Sergio Otavio (e quem ele designar) submete um ticket a um orquestrador "Mestre" que conduz o ticket por estágios (2, 3 e 5 automatizados; 1 e 6 sob supervisão humana), só avança quando confiança e checagens automáticas passam, registra tudo em trilha auditável e mede quantos tickets chegam a protótipo pronto sem código manual.

## Regras de negócio
- RN-1: Um **run** nasce de um ticket e carrega uma **fonte única de verdade** com: enunciado do problema, versões de artefatos por estágio e lista de riscos abertos.
- RN-2: A ordem fixa dos estágios é 1 → 2 → 3 → 5 → 6. O estágio 4 (agentes dentro da solução) está fora deste corte e é pulado.
- RN-3: Os estágios 2, 3 e 5 são executados por **agentes** que respeitam um contrato único: recebem a fonte de verdade e devolvem `{ artefato, confianca (0..1), checagens: [{nome, passou}] }`. Neste corte os agentes reais não existem; o núcleo é testado com agentes falsos injetados.
- RN-4: Um estágio só avança quando `confianca >= limiar do estágio` **e** todas as checagens passaram. O limiar padrão é 0,8 e é configurável por estágio.
- RN-5: Os estágios 1 e 6 sempre exigem aprovação humana. Qualquer outra fronteira pode receber uma trava humana por configuração.
- RN-6: Aprovação humana exige identificador de aprovador não vazio e fica registrada. Rejeição exige motivo não vazio.
- RN-7: Cada estágio automatizado tem no máximo 3 tentativas; esgotadas, o run vai para aprovação humana com o risco registrado.
- RN-8: O estágio 5 nunca realiza virada para produção. Resultado que sinalize virada para produção é recusado.
- RN-9: Artefatos são versionados por append: nunca sobrescrevem versão anterior.
- RN-10: A trilha de auditoria guarda IDs, estágio, decisão, confiança e horário. **Não guarda texto do ticket nem conteúdo de artefato** (o repositório já tem contrato de privacidade em `architecture.md`).
- RN-11: Métrica de sucesso, "taxa de protótipo pronto sem código manual" = runs concluídos com `codigoManual = false` ÷ runs concluídos. O run só é "concluído" ao fim do estágio 6 aprovado. `codigoManual` é informado por humano na aprovação do estágio 3 ou 5.
- RN-12: Escopo de implementação: TypeScript puro, sem chamada a LLM, sem rede e sem banco. A persistência entra por interface (`RunRepository`) com implementação em memória. [A CONFIRMAR: adaptador Supabase fica para o próximo corte, pois exige migration e aprovação.]

## Critérios de aceitação
- CA-1: Dado um ticket com texto não vazio, quando o run é criado, então ele fica no estágio 1 com status `aguardando_humano`, fonte de verdade com enunciado preenchido, nenhum artefato e nenhum risco.
- CA-2: Dado um run com o estágio 1 aprovado por humano, quando o orquestrador avança, então a sequência percorrida é 2, 3, 5, 6 e o estágio 4 nunca aparece.
- CA-3: Dado um agente que devolve confiança ≥ limiar e todas as checagens passando, quando o estágio executa, então o run avança para o próximo estágio.
- CA-4: Dado um agente com confiança abaixo do limiar, quando o estágio executa, então o run não avança, o status é `bloqueado_confianca` e um risco é registrado.
- CA-5: Dado um agente com confiança acima do limiar mas com uma checagem falhando, quando o estágio executa, então o run não avança, o status é `bloqueado_checagem` e o nome da checagem que falhou fica no risco.
- CA-6: Dado um run no estágio 1 ou 6, quando o orquestrador tenta avançar sem aprovação, então o run permanece em `aguardando_humano`; com aprovação válida, avança.
- CA-7: Dado uma configuração com trava humana na fronteira 3→5, quando o estágio 3 passa nas checagens, então o run fica em `aguardando_humano` e só segue após aprovação.
- CA-8: Dado limiares configurados por estágio (ex.: 0,9 no estágio 5), quando o agente devolve 0,85 nesse estágio, então o run é bloqueado, e no mesmo valor em um estágio com limiar 0,8 ele avança.
- CA-9: Dado um estágio re-executado após bloqueio, quando um novo artefato é produzido, então a fonte de verdade contém as duas versões (v1 e v2), nunca apenas a última.
- CA-10: Dado qualquer transição, aprovação, rejeição ou bloqueio, quando ocorre, então a trilha recebe um evento com `runId`, estágio, tipo, confiança (quando houver) e horário, e o evento não contém o texto do ticket.
- CA-11: Dado um agente do estágio 5 que sinaliza `viradaProducao = true`, quando o estágio executa, então o resultado é recusado, o run é marcado `falhou_estagio` e a recusa é registrada.
- CA-12: Dado 4 runs concluídos, 3 com `codigoManual = false`, quando a métrica é calculada, então o resultado é 75%.
- CA-13: Dado um agente que falha em 3 tentativas seguidas no mesmo estágio, quando a terceira falha ocorre, então o run vai para `aguardando_humano` com risco "tentativas esgotadas" e não executa uma quarta tentativa.

## Fora do escopo
- Agentes reais (Discovery, Integration, Solution, Deployment, Ops), chamadas a LLM, RAG, memória vetorial ou em grafo.
- Estágio 4 (Meta-Agent designer).
- Persistência em Supabase, migrations, políticas RLS, autenticação Clerk e interface web.
- Ligação com o `triage-service/` existente. [A CONFIRMAR]
- Deploy, CI/CD e virada para produção.

## Casos de erro
- CE-1: Ticket vazio ou só com espaços → recusa a criação com erro de validação; nenhum run é criado.
- CE-2: Confiança fora de [0,1], `NaN` ou ausente → tratada como falha do agente (conta tentativa) e registrada na trilha.
- CE-3: Agente lança exceção → o estágio conta uma tentativa falha; o run não avança e a trilha registra o evento sem a mensagem de erro bruta. [A CONFIRMAR: mensagem bruta pode conter dados do ticket.]
- CE-4: Aprovação com aprovador vazio, ou rejeição sem motivo → recusada; o estado do run não muda.
- CE-5: Rejeição humana válida → run em `rejeitado`, terminal; avançar depois é recusado.
- CE-6: Avançar um run inexistente → erro `run_nao_encontrado`.
- CE-7: Avançar ou aprovar um run em estado terminal (`concluido`, `rejeitado`) → recusado, sem alterar o run.
- CE-8: Limiar fora de [0,1] na configuração → erro na criação do orquestrador; nenhum run é aceito.
- CE-9: Métrica sem nenhum run concluído → retorna `null`, nunca 0% nem divisão por zero.
