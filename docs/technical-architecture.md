# BELO HORIZONTE: Arquitetura Técnica

Versão 0.2, 29 de novembro de 2026

## 1. Princípios de projeto

1. **Simples primeiro.** Cada componente começa na menor versão que permite rodar o Experimento 001. Nada é construído antes de um experimento precisar.
2. **Independência de fornecedor.** Nenhum código de pesquisa chama diretamente a biblioteca de um fornecedor; tudo passa por uma interface própria.
3. **Reprodutibilidade por padrão.** Toda chamada a modelo é registrada (entrada, saída, modelo, versão, parâmetros, custo, horário) e pode ser reexecutada ou reaproveitada de cache.
4. **Econômico.** Cache de respostas, orçamento máximo por experimento, modelos baratos para tarefas simples.
5. **Seguro por construção.** Sem acesso à rede além da API de modelos, sem execução de código gerado pelo modelo fora de ambiente isolado, sem ações externas sem aprovação.
6. **Arquivos legíveis.** Tudo que importa (memória, resultados, decisões) fica em formatos abertos (JSON, JSONL, Markdown, SQLite) e versionado no Git.

## 2. Visão geral

```
                    +------------------------------+
                    |  CLI / scripts de experimento |   (humano inicia e aprova)
                    +--------------+---------------+
                                   |
                    +--------------v---------------+
                    |  Camada 1: Orquestração       |   fluxo de sessões, tarefas,
                    |  (runner de experimentos)     |   orçamento, interrupção
                    +---+----------+-----------+----+
                        |          |           |
          +-------------v--+  +----v-------+  +v------------------+
          | Camada 3:      |  | Camada 4:  |  | Camada 6:         |
          | Papéis/agentes |  | Memória    |  | Experimentação e  |
          | (prompts +     |  | persistente|  | avaliação         |
          |  ferramentas)  |  | (SQLite)   |  | (métricas, juiz)  |
          +-------+--------+  +----+-------+  +---------+---------+
                  |                |                    |
          +-------v----------------v--------------------v---------+
          | Camada 2: Interface de modelos (adaptadores)          |
          | Anthropic | OpenAI | Google | local (Ollama/llama.cpp)|
          +-------------------------+-----------------------------+
                                    |
          +-------------------------v-----------------------------+
          | Camada 7: Registro, auditoria, cache e limites        |
          | (log JSONL de toda chamada, orçamento, kill switch)   |
          +-------------------------------------------------------+
          Camada 5: Base de conhecimento científico (fontes + manifest)
```

## 3. Camadas

### Camada 2: Interface de modelos (`src/bh/models/`)

Uma interface mínima:

```python
class ModelClient(Protocol):
    def complete(self, messages: list[Message], *, model: str,
                 temperature: float, max_tokens: int,
                 seed: int | None = None) -> Completion: ...
```

- `Completion` inclui texto, tokens de entrada e saída, custo estimado, latência, identificador exato do modelo retornado pela API.
- Adaptadores finos por fornecedor. Começar com **um** fornecedor para o modelo testado e **outro** para o avaliador (para reduzir autopreferência).
- Alternativa pronta: a biblioteca LiteLLM já unifica dezenas de fornecedores. Recomendação: usar a interface própria acima e, por baixo, LiteLLM ou os SDKs oficiais. Assim o código de pesquisa não depende de nenhuma biblioteca externa específica.
- Modelos locais (Fase 3): adaptador para servidor Ollama ou llama.cpp, mesma interface.

### Camada 7: Registro, cache e limites (`src/bh/runtime/`)

Implementada junto com a Camada 2, porque tudo passa por ela.

- **Log de chamadas:** `results/<exp>/<run>/calls.jsonl`, uma linha por chamada.
- **Cache:** chave = hash(modelo, mensagens, parâmetros). Reexecutar um experimento já feito custa zero.
- **Orçamento:** limite em dólares e em tokens por execução; ao atingir, a execução para e grava o estado.
- **Interrupção:** Ctrl+C grava checkpoint; a execução pode ser retomada.
- **Sem rede além da API de modelos** nesta fase. Busca na web, se usada, só no modo de pesquisa assistida, com aprovação humana.

### Camada 4: Memória persistente (`src/bh/memory/`)

Componente central do Experimento 001. Modelo de dados em **SQLite** (um arquivo, sem servidor, versionável por exportação para JSONL):

| Tabela | Campos principais |
|---|---|
| `sources` | id, título, autores, ano, tipo, caminho/URL, hash do arquivo, data de consulta |
| `claims` | id, texto, fonte(s), trecho de apoio, rótulo epistêmico, confiança (0 a 1), sessão de origem, status (ativa, revisada, retratada) |
| `hypotheses` | id, enunciado, afirmações a favor, afirmações contra, status, histórico de revisões |
| `questions` | id, pergunta em aberto, sessão de origem, status |
| `decisions` | id, decisão, justificativa, sessão |
| `revisions` | id, objeto alterado, valor anterior, valor novo, motivo, sessão |

Regras:
- **Nada é apagado.** Revisões criam novas versões; o histórico fica em `revisions`. Isso torna a memória rastreável e corrigível.
- **Toda afirmação aponta para fonte e trecho.** Afirmação sem fonte recebe rótulo `[PLAUSÍVEL]` ou `[ESPECULAÇÃO]`, nunca `[EVIDÊNCIA]`.
- **Recuperação, versão 1:** filtro por palavras-chave (busca de texto completo do SQLite, FTS5) mais as N afirmações mais recentes e todas as questões em aberto. Simples e transparente.
- **Recuperação, versão 2 (só se o experimento justificar):** busca por embeddings (por exemplo, extensão `sqlite-vec`), comparada com a versão 1 em experimento próprio.
- Memória externa **não altera pesos do modelo**. Os documentos sempre descrevem isso como memória externa.

### Camada 3: Papéis (agentes) (`src/bh/roles/`)

Um "agente" aqui é: **prompt de sistema + ferramentas permitidas + formato de saída estruturado (JSON validado)**. Todos podem usar o mesmo modelo.

| Papel | Fase | Saída estruturada |
|---|---|---|
| Analyst (pesquisador da sessão) | 1 | afirmações, hipóteses, perguntas |
| Memory writer | 1 | operações sobre a memória (inserir, revisar, retratar) |
| Critic | 2 | falhas, contradições, afirmações sem apoio |
| Hypothesis | 2 | hipóteses com previsões testáveis |
| Experiment designer | 2 | protocolo estruturado |
| Evaluator | 1 (como juiz) | notas por rubrica, com justificativa |
| Coordinator | 2 | plano de tarefas e ordem de execução |

Na Fase 1, só existem **Analyst**, **Memory writer** e **Evaluator**. Os demais entram quando o Experimento 002 (H2) precisar deles, porque sem esse experimento não teríamos como saber se ajudam.

Implementação: funções Python simples. Sem framework de agentes nesta fase. Frameworks (LangGraph, AutoGen e similares) podem ser avaliados depois; adotá-los cedo esconde o que exatamente está sendo testado.

### Camada 1: Orquestração (`src/bh/orchestration/`)

- Na Fase 1, é um **runner de experimentos**: lê um arquivo de configuração (YAML), executa condições, sessões e repetições, aplica orçamento e grava tudo.
- Execução determinística na medida do possível: ordem fixa, sementes registradas, temperatura definida no protocolo.
- Na Fase 2, ganha filas de tarefas para os papéis.

### Camada 5: Base de conhecimento científico (`data/sources/`, `knowledge/`)

- `data/sources/manifest.csv`: id, título, autores, ano, tipo, URL ou DOI, licença, hash, data de inclusão, verificado (sim/não).
- Arquivos originais em `data/sources/raw/` (apenas os de licença permissiva; os demais, só referência).
- `knowledge/`: notas de leitura humanas, em Markdown, uma por fonte.
- Diferença em relação à Camada 4: a Camada 5 é a **biblioteca do laboratório**, mantida pelo humano. A Camada 4 é a **memória do sistema** em teste.

### Camada 6: Experimentação e avaliação (`src/bh/eval/`, `experiments/`)

- Cada experimento é uma pasta com `protocol.md`, `config.yaml`, corpus, gabarito e `analysis.ipynb` ou script de análise.
- **Avaliação em três níveis:**
  1. **Automática exata:** perguntas com resposta curta conferida por código (preferida sempre que possível).
  2. **Juiz por modelo:** rubrica fixa, cego à condição, de outra família de modelos, ordem aleatória.
  3. **Calibração humana:** o fundador corrige uma amostra aleatória (por exemplo 20%) e mede-se a concordância com o juiz (kappa de Cohen). Se a concordância for baixa, o juiz não é usado como métrica primária.
- Estatística: comparação pareada por pergunta e repetição; teste e limiar definidos no protocolo antes da execução.

## 4. Pilha tecnológica

| Item | Escolha | Motivo |
|---|---|---|
| Linguagem | Python 3.12+ | ecossistema científico |
| Gerenciador | `uv` | rápido, reprodutível (`uv.lock`) |
| Banco | SQLite (+ FTS5) | zero infraestrutura, arquivo único |
| Validação | Pydantic | saídas estruturadas dos modelos |
| Configuração | YAML | experimentos declarativos |
| Testes | pytest | testes da memória e do runner |
| Análise | pandas, scipy, matplotlib | estatística e gráficos |
| Versionamento | Git (repositório **público** no GitHub) | rastreabilidade |
| Segredos | arquivo `.env` fora do Git | chaves de API pessoais |

## 5. Estrutura do repositório (revisada)

```
BELO-HORIZONTE/
  README.md
  docs/
    founding-charter.md
    scientific-hypothesis.md
    research-agenda.md
    bibliography.md
    technical-architecture.md
    execution-plan.md
    ethics-and-safety.md        (Fase 1, semana 1)
    decisions/                  (registro de decisões, ADRs)
    reflexoes/                  (reflexões internas; não são protocolos nem resultados)
  src/bh/
    models/        (Camada 2)
    runtime/       (Camada 7: log, cache, orçamento)
    memory/        (Camada 4)
    roles/         (Camada 3)
    orchestration/ (Camada 1)
    eval/          (Camada 6)
  experiments/
    000-pipeline-validation/    (validação do pipeline, sem hipótese)
      protocol.md
    001-memory-continuity/
      protocol.md
      config.yaml
      corpus/
      answer_key/
    006-bitflip-resilience/     (trilha lateral, esboço)
      protocol.md
  data/sources/manifest.csv
  knowledge/
  tests/
  results/        (saídas brutas; grandes arquivos fora do Git)
```

## 6. Estimativa de custo do Experimento 001

Ordem de grandeza, a ser recalculada com preços vigentes antes da execução:

- 3 condições x 3 sessões x 10 repetições = 90 sessões.
- Cerca de 5 a 15 chamadas por sessão, entre análise, escrita de memória e respostas. Total aproximado: 500 a 1.500 chamadas ao modelo testado, mais as chamadas do juiz.
- Com um modelo de custo médio e contextos de 10 a 30 mil tokens, a ordem de grandeza fica em **dezenas de dólares**, não centenas. Uma execução piloto (1 repetição) mede o custo real antes da execução completa.

O protocolo exige um **piloto** antes da execução completa, justamente para medir custo e corrigir problemas sem desperdiçar orçamento.

## 7. Segurança (resumo; detalhe em `ethics-and-safety.md`)

- O sistema da Fase 1 **não executa código gerado** e **não acessa a rede**, exceto chamadas à API de modelos.
- Orçamento máximo por execução configurado e obrigatório.
- Chaves de API em `.env` pessoal, nunca no Git.
- Logs completos de toda chamada.
