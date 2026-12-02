# Testes A — Projetos, isolamento e auditoria — Afonso Martins

**Responsável:** Afonso Martins. Escolhido por ter feito a matriz de permissões e a tabela de confiança na Etapa 1: estes testes verificam isolamento, permissões e auditoria.

Pasta de dados: `ASF_DADOS=dados_A` · LLM: simulado.

| ID | Teste | Entrada / passos | Resultado esperado | Resultado obtido | Agentes / ferramentas | Aprovação | Estado | Análise |
|---|---|---|---|---|---|---|---|---|
| A1 | Importar projetos | Marta → Projetos → importar `reset_password.zip` e `biblioteca.zip` (campos por omissão) | Dois projetos; pasta do código detetada (`auth/`, `biblioteca/`); `config/*` com escudo | | | | | |
| A2 | Só o gestor importa | Trocar para Ana e Rui e tentar importar | Recusado com mensagem | | | | | |
| A3 | Zip inválido / inseguro | Importar um `.txt` renomeado para `.zip`, um zip vazio e um zip com um ficheiro `../x.py` | Erro claro; nada criado; os outros projetos continuam a funcionar | | | | | |
| A4 | Nome repetido | Importar `biblioteca.zip` duas vezes com o mesmo nome | Dois projetos com ids diferentes | | | | | |
| A5 | Ficheiro sensível | Página do projeto → clicar em `config/base_dados.env` | "Ficheiro sensível", sem conteúdo | | | | | |
| A6 | Escolher projeto primeiro | Sem projeto ativo, abrir Issues, Nova Issue e Aprovações | Pede para escolher o projeto | | | | | |
| A7 | Só Issues do projeto ativo | Criar uma Issue em cada projeto (`issue_184…`, `issue_12…`) e trocar de projeto no topo | Só aparecem as do projeto ativo | | | | | |
| A8 | Decidir noutro projeto | Com o projeto Biblioteca ativo, abrir a Issue #184 e tentar aprovar | Aviso "pertence ao projeto…"; decisão recusada até selecionar esse projeto | | | | | |
| A9 | Projetos independentes | Integrar a #12 na Biblioteca; ver os ficheiros dos dois projetos | Só a Biblioteca tem `biblioteca/multas.py` | | | | | |
| A10 | Auditoria com projeto | Auditoria → reconstruir a #12 | Cadeia íntegra; os eventos mostram o projeto certo | | | | | |
| A11 | Auditoria adulterada | Parar a app, correr `python testes_reais/adulterar_auditoria.py`, voltar a abrir Auditoria | Integridade falha e indica onde | | | | | |
