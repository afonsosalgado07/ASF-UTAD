# Testes B — Fluxo normal, decisões humanas e políticas — Duarte Rocha

**Responsável:** Duarte Rocha. Escolhido por ter feito os requisitos, os casos de uso e a matriz de rastreabilidade na Etapa 1: estes testes seguem o fluxo e as decisões humanas de ponta a ponta.

Pasta de dados: `ASF_DADOS=dados_B` · LLM: simulado · Importar `reset_password.zip` e `biblioteca.zip` (como Marta).

| ID | Teste | Entrada / passos | Resultado esperado | Resultado obtido | Agentes / ferramentas | Aprovação | Estado | Análise |
|---|---|---|---|---|---|---|---|---|
| B1 | Normal #184 | Projeto Reset Password → Ana carrega `issue_184_reset_password.json` → Rui aprova requisitos e integração | Regressão 13/13, aceitação 4/4; R5 (desktop/mobile) sem teste; integra só após Nível 2 | | | | | |
| B2 | Normal #12 | Projeto Biblioteca → `issue_12_multas.json` → aprovar tudo | Regressão 17/17, aceitação 7/7; aviso de 1 teste que já passava na linha de base | | | | | |
| B3 | Pedir revisão dos requisitos | Na validação, Rui escolhe "pedir revisão" com comentário | Volta ao AG2; nova validação pendente | | | | | |
| B4 | Rejeitar requisitos | Rui rejeita | Estado Rejeitado; nada mais acontece | | | | | |
| B5 | Pedir correções | Na integração, Rui pede correções com comentário | Proposta v2; a v1 fica "Substituída" | | | | | |
| B6 | Rejeitar proposta | Rui rejeita a integração | Repositório do projeto sem alterações | | | | | |
| B7 | Clarificação #190 e #14 | `issue_190_vaga.json` (Reset) e `issue_14_vaga.json` (Biblioteca); Ana cola `respostas/resposta_issue_190.txt` / `resposta_issue_14.txt` | Requisitos com origem `issue:…:clarificacao:1`; ambas chegam a "Aguarda aprovação" | | | | | |
| B8 | Quem responde à clarificação | Rui tenta responder; depois Ana cancela | Rui recusado; cancelar → Interrompido | | | | | |
| B9 | Decisão repetida | Decidir, voltar atrás no browser e decidir outra vez a mesma aprovação | Segunda decisão recusada | | | | | |
| B10 | Política inválida | Copiar `testes_reais/politicas_R6_invalida.json` por cima de `politicas.json` (guardar o original!) e arrancar | A app não arranca: política inválida | | | | | |
| B11 | Permissão retirada | Mesmo procedimento com `politicas_R7_AG2_sem_TL4.json`; submeter a #184 | O pedido pára; bloqueio do AG2→TL4 na auditoria | | | | | |
| B12 | Reinício do servidor | Com uma Issue à espera de decisão, parar e voltar a arrancar a app | A Issue continua no mesmo estado e pode ser decidida | | | | | |

Repor o `politicas.json` original depois de B10/B11.
