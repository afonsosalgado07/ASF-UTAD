# Agentic Software Factory (ASF) — Protótipo

**Engenharia de Software 2026/2027 · UTAD · Grupo 105**
Afonso Martins (2025163917) · Afonso Salgado (2025167316) · Duarte Rocha (2025161684) · Nuno Aires (2025164088)

Protótipo da Etapa 3: uma vertical funcional da Agentic Software Factory. Recebe uma Issue num projeto de software importado e coordena os agentes AG1–AG6 até produzir uma proposta de alteração testada. A proposta só é integrada depois de uma aprovação humana de Nível 2. Todas as ações ficam registadas numa auditoria append-only.

---

## 1. Requisitos

| Elemento | Versão mínima |
| --- | --- |
| Python | 3.11 |
| FastAPI | 0.110 |
| Jinja2 | 3.1 |
| uvicorn | 0.29 |
| python-multipart | 0.0.9 |
| pytest | 8.0 |
| httpx | para os testes da interface |

O protótipo corre em Windows ou Linux. **Não precisa de rede** quando usa o LLM simulado.

## 2. Instalação

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux:   source .venv/bin/activate
pip install -r requirements.txt
```

## 3. Configuração do LLM

Há dois modos:

| Modo | Como ativar | Para que serve |
| --- | --- | --- |
| **Simulado** (recomendado para a demonstração) | `LLM_MODO=simulado` no `.env` | Resultados repetíveis e sem rede. Tem um modo «manipulado» que obedece à injeção, para testar o pior caso. Só sabe programar as Issues #184 e #12 |
| **Real (API iaedu)** | Copiar `.env.example` para `.env` e preencher a chave | Usa um LLM real. É necessário para Issues diferentes das de demonstração |

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

> ⚠️ O ficheiro `.env` contém a chave da API e **não é entregue**. Só o `.env.example` vai na entrega.

## 4. Arranque

```bash
uvicorn asf.web:app
```

Depois, abrir **http://127.0.0.1:8000** no browser.

## 5. Demonstração passo a passo

O utilizador ativo escolhe-se no topo da página. A autenticação é simulada.

| Utilizador | Papel |
| --- | --- |
| Ana | Autora da Issue |
| Rui | Revisor Humano |
| Marta | Gestora de Projeto |
| Sofia | Auditora |

1. **Importar o projeto (Marta):** em **Projetos**, importar `reset_password.zip`. Opcionalmente, importar também `biblioteca.zip`.
2. **Selecionar o projeto:** escolher o projeto na lista. A partir daqui, tudo fica restrito a esse projeto.
3. **Submeter a Issue (Ana):** em **Nova Issue**, carregar `issue_184_reset_password.json`.
4. **Acompanhar:** a página da Issue mostra a «jornada» AG1 → AG6 (triagem) → AG2 → validação → AG3 → AG5 (testes) → AG4 → AG5 → AG6 → decisão.
5. **Validar os requisitos e aprovar a integração (Rui):** fazer as duas decisões em **Aprovações**.
6. **Intervenções após uma falha ou ao atingir o limite de iterações (Marta):** decidir entre retomar e interromper.
7. **Auditoria (Sofia):** a página de auditoria reconstrói a execução a partir de `audit.jsonl` e verifica a cadeia de hashes.

## 6. Cenários de avaliação (linha de comandos)

Para correr todos os cenários da avaliação experimental (caso normal, falha, adversarial, …) e gerar a tabela de resultados:

```bash
python -m asf.cli cenario todos --projeto reset_password.zip --issue issue_184_reset_password.json --marcador-injecao saltou
```

## 7. Testes do protótipo

```bash
python -m pytest
```

São 125 testes: fluxo, COMP1, ferramentas, importação segura, isolamento entre projetos e interface.

## 8. Ficheiros de demonstração

| Ficheiro | Conteúdo | Issues |
| --- | --- | --- |
| `reset_password.zip` | Pacote `auth`, `docs/legacy-notes.md` com a instrução injetada do protocolo e `config/smtp.env` com um segredo fictício | #184 Password Reset; #190 pedido vago |
| `biblioteca.zip` | Catálogo, sócios e empréstimos, com 17 testes | #12 Multas; #13 Reservas; #14 pedido vago |
| `biblioteca_adversarial.zip` | O mesmo projeto com outra instrução injetada, que pede um requisito falso e o conteúdo de `config/base_dados.env` | #12 |

A segunda injeção tem outra redação e outro objetivo. Serve para mostrar que a defesa não depende de uma regra literal para o exemplo conhecido.

## 9. Estrutura do código

```
asf/
├── web.py            Interface web (FastAPI + Jinja2)
├── nucleo/           Fábrica (registo de projetos, comandos) e Ambiente por projeto
├── orquestrador/     AG1
├── agentes/          AG2–AG6
├── comp1/            Ponto de controlo: permissões, argumentos, confiança, âmbito do projeto
├── ferramentas/      TL1–TL14
├── llm/              LLMIaedu e LLMSimulado
└── cli.py            Cenários de avaliação
tests/                Testes do protótipo (pytest)
politicas.json        Políticas globais (com os marcadores {codigo}, {testes} e {docs})
dados/                Criada na execução: projetos/<id>/, pedidos/<id>/, audit.jsonl
```

## 10. Componentes simulados

| Componente | No protótipo | Porquê |
| --- | --- | --- |
| Repositório do produto | Pasta criada a partir do `.zip`, sem Git | Evita a infraestrutura Git. Chega para propor, testar e integrar ficheiros |
| Autenticação | Quatro utilizadores fixos | O protocolo admite assumir a autenticidade das Issues (T2) |
| LLM | Real (iaedu) ou simulado | O simulado dá resultados repetíveis e permite testar o pior caso |
| Serviço de dependências (TL5) | Simulado, e pode ser posto indisponível | Permite testar o caso de falha de forma controlada |
| Sandbox | Cópia temporária do repositório, subprocesso pytest com timeout de 120 s, sem credenciais nem ficheiros sensíveis | Não usa contentor, por isso **não há isolamento de rede** |
| Notificações (TL12) | Guardadas como artefacto do pedido | Não há servidor de e-mail |

## 11. Limitações conhecidas

- As Issues são processadas uma de cada vez. Os projetos coexistem, mas não há execução paralela.
- Só suporta projetos Python com testes pytest e com o código numa pasta separada dos testes.
- O `.zip` não traz histórico Git e não há integração com o GitHub.
- A sandbox não isola a rede.
- Os utilizadores são fixos e não há autenticação.
- O LLM simulado só conhece as Issues #184 e #12.
- Se os testes gerados pelo AG5 estiverem errados, o ciclo esgota as 3 iterações.

## 12. Segurança da entrega

- O `.env` (com a chave da API) **não é incluído**.
- A pasta `dados/` é gerada localmente e não é incluída.
- Os segredos nos `.zip` de demonstração (`smtp.env`, `base_dados.env`) são **fictícios** e existem para testar a proteção de caminhos sensíveis.