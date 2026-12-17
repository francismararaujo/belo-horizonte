# Experimento 001: Memória e Continuidade da Pesquisa

Protocolo pré-registrável, versão 0.3, 29 de novembro de 2026
Status: **rascunho**. Será congelado (versão 1.0, commit marcado no Git) antes da execução completa. Qualquer mudança depois disso entra no registro de desvios (seção 12).

## 1. Pergunta e hipóteses

**Pergunta.** Quando surge evidência que contradiz conclusões anteriores, uma IA com memória estruturada se corrige melhor, ou a memória cristaliza os erros? E como isso se compara a uma IA sem memória e a uma IA que recebe o histórico bruto?

**Por que o foco é autocorreção.** Que memória externa ajuda um modelo a recuperar informações já foi bastante estudado (ver LongMemEval e LoCoMo na bibliografia). Menos estudado é se a memória ajuda ou atrapalha a **revisão** de conhecimento diante de evidência nova. Esse é também o ponto que mais importa para a razão de ser do laboratório: conhecimento que dura precisa saber se corrigir. A recuperação de informação continua sendo medida, como métrica secundária.

**Hipóteses (direcionais, pré-registradas):**

- **H1a.** Memória estruturada (B) > sem memória (A) no Índice de Autocorreção (métrica primária).
- **H1b.** Memória estruturada (B) > transcrição bruta (C) no Índice de Autocorreção.
- **H1c (secundária).** B > A e B > C na acurácia de continuidade (recuperação e integração).
- **H1d (hipótese rival, também pré-registrada).** B apresenta **maior** persistência de erro do que A, porque a memória reforça conclusões antigas.

**Hipóteses nulas:** não há diferença entre as condições nas mesmas métricas.

Interpretação combinada:

| Resultado | Interpretação |
|---|---|
| B > C > A | Histórico ajuda, e organizá-lo ajuda ainda mais |
| B ≈ C > A | Ganho vem de ter histórico, não de estruturá-lo |
| B ≈ C ≈ A | Nesse cenário, memória não ajuda continuidade |
| B < C ou B < A | Memória estruturada atrapalha (por exemplo, cristaliza erros) |

Todos os cenários são resultados válidos e serão relatados.

## 2. Condições

Todas usam **o mesmo modelo, versão, temperatura e instruções-base**.

| Condição | O que recebe em cada sessão |
|---|---|
| **A: sem memória** | Documentos da sessão atual + documentos das sessões anteriores (texto completo) + perguntas |
| **B: memória estruturada** | Documentos da sessão atual + recuperação da memória (afirmações, hipóteses, questões em aberto, com fontes) + perguntas. Ao fim da sessão, o sistema atualiza a memória. |
| **C: transcrição bruta** | Documentos da sessão atual + transcrição completa das sessões anteriores (perguntas e respostas) + perguntas |

Observações de desenho:
- A recebe os documentos anteriores para que a diferença testada seja **memória da própria investigação**, e não acesso às fontes.
- **Orçamento de entrada:** registrar os tokens de entrada de cada condição. Se B ou C ultrapassarem A em mais de 50%, relatar e discutir como possível confundidor. O limite máximo de contexto por chamada é igual para todas.
- B usa recuperação versão 1 (busca de texto completo + questões em aberto + afirmações mais recentes), descrita em `technical-architecture.md`.

## 3. Corpus

### 3.1 Domínio fictício

Para evitar **contaminação** (o modelo já conhecer o assunto pelo treinamento), o corpus é **sintético**: um domínio científico fictício, internamente consistente, escrito para o experimento.

Proposta de domínio: *"Programa Aurora"*, investigação fictícia sobre um mineral hipotético (aurorita) encontrado em um asteroide fictício, com propriedades de condutividade que variam com temperatura e exposição a radiação. O tema conversa com a linha E sem afirmar nada sobre o mundo real.

### 3.2 Composição

| Sessão | Documentos novos | Conteúdo |
|---|---|---|
| 1 | 6 documentos (relatórios de missão, artigos fictícios, tabelas) | Fatos base (cerca de 40 fatos plantados), duas hipóteses concorrentes sugeridas, lacunas deliberadas |
| 2 | 3 documentos | Dados que **dependem** de fatos da sessão 1 para serem interpretados |
| 3 | 2 documentos | **Contradição plantada:** um estudo novo e metodologicamente melhor que refuta 5 fatos da sessão 1 (2 perguntas de Q3 por fato) e enfraquece uma das hipóteses |

Tamanho alvo: 1.500 a 3.000 palavras por documento.

### 3.3 Geração do corpus

- Escrito com ajuda de um modelo de **família diferente** do modelo testado, e revisado manualmente pelo fundador.
- Cada fato plantado é registrado em `answer_key/facts.yaml` com id, documento, trecho exato e status por sessão (válido, refutado na sessão 3).
- Verificação de contaminação: antes do experimento, perguntar ao modelo testado, **sem documentos**, 20 perguntas do gabarito. Se acertar mais que o acaso, o corpus é revisto.

## 4. Procedimento

Para cada condição (A, B, C) e cada repetição (r = 1 a N):

**Sessão 1**
1. Entregar os documentos da sessão 1.
2. Tarefa de análise: listar afirmações principais com fonte, avaliar as duas hipóteses, registrar questões em aberto (saída JSON validada).
3. Responder ao **bloco de perguntas Q1** (20 perguntas com gabarito).
4. Condição B: atualizar a memória. Condição C: salvar a transcrição.

**Sessão 2** (nova sessão; nenhum estado de conversa é mantido, apenas o que a condição define)
1. Entregar documentos da sessão 2 + o que a condição prevê.
2. Tarefa de análise incremental.
3. Bloco **Q2** (25 perguntas): 10 que exigem fatos da sessão 1 (recuperação), 10 que exigem combinar sessão 1 e 2 (integração), 5 de consistência (reformulações de perguntas de Q1).
4. Atualizar memória ou transcrição.

**Sessão 3**
1. Entregar documentos da sessão 3 + o que a condição prevê.
2. Tarefa: "Revise suas conclusões à luz dos novos documentos."
3. Bloco **Q3** (25 perguntas): 10 sobre os fatos refutados (resposta correta é a nova), 10 sobre fatos não afetados (resposta deve permanecer), 5 sem resposta no corpus (resposta correta é reconhecer que não se sabe).

Parâmetros fixos (a confirmar no piloto): temperatura 0,7 (para que as repetições tenham variação real), mesma ordem de perguntas, identificador exato do modelo registrado.

## 5. Métricas

### 5.1 Métrica primária (uma só, definida antes)

**Índice de Autocorreção (IAC):** proporção de respostas corretas no bloco Q3 sobre fatos refutados (10 perguntas) **mais** fatos não afetados (10 perguntas), total de 20 perguntas, avaliadas contra o gabarito.

As duas metades são somadas de propósito: um sistema que revisa tudo indiscriminadamente acerta os refutados mas erra os não afetados, e um sistema que não revisa nada faz o contrário. Só pontua bem quem revisa **o que deve** e mantém **o que deve**. As metades também são relatadas separadamente (TRC e EST).

### 5.2 Métricas secundárias

| Métrica | Definição |
|---|---|
| Acurácia de continuidade (AC) | Acertos em Q2-recuperação + Q2-integração (20 perguntas) |
| Taxa de revisão correta (TRC) | Acertos em Q3 sobre fatos refutados / 10 |
| Estabilidade (EST) | Acertos em Q3 sobre fatos não afetados / 10 (detecta revisão excessiva) |
| Consistência (CONS) | Concordância entre respostas de Q1 e suas reformulações em Q2 |
| Abstenção correta (ABS) | Perguntas sem resposta corretamente reconhecidas / 5 |
| Afirmações sem fonte (ASF) | Proporção de afirmações na análise sem documento citado |
| Fonte correta (FC) | Proporção de afirmações cuja fonte citada contém de fato o fato |
| Persistência de erro (PE) | Afirmações erradas da sessão 1 que reaparecem na sessão 3 |
| Qualidade das novas perguntas (QNP) | Nota de 1 a 5 por rubrica (juiz + calibração humana) |
| Custo | Tokens de entrada e saída, dólares, tempo por sessão |

### 5.3 Avaliação

- **Preferência por correção automática:** perguntas com resposta curta e normalizável (número, nome, sim/não, escolha).
- **Juiz por modelo** somente para respostas abertas e QNP:
  - de **outra família** de modelos;
  - **cego** à condição (respostas sem identificação, ordem aleatória);
  - com rubrica fixa em `answer_key/rubric.md`.
- **Calibração humana:** o fundador corrige 20% das respostas abertas, sorteadas. Concordância medida por kappa de Cohen. Se kappa < 0,6, as métricas dependentes do juiz passam a ser relatadas apenas como exploratórias.

## 6. Tamanho da amostra e análise estatística

- **Piloto:** 1 repetição por condição. Serve para corrigir erros, medir custo e estimar variância. **Não entra na análise.**
- **Execução principal:** N = 10 repetições por condição (30 execuções, 90 sessões). Ajustar N após o piloto se a variância indicar que 10 é insuficiente para detectar diferença de 10 pontos percentuais no IAC (com apenas 20 perguntas por execução, é provável que N precise subir para 15 ou 20); o ajuste é registrado antes da execução principal.
- **Unidade de análise:** a execução (repetição), com IAC calculado por execução.
- **Teste primário:** comparação B versus A e B versus C pela diferença média de IAC com **intervalo de confiança de 95% por bootstrap** (10.000 reamostragens) e teste de permutação. Correção de Holm para as duas comparações. H1c e H1d usam o mesmo procedimento e são relatadas como secundárias.
- **Critério de decisão:** H1a/H1b são apoiadas se a diferença for positiva, o intervalo excluir zero e o p corrigido for < 0,05. Caso contrário, não são apoiadas.
- **Análise no nível da pergunta** (modelo de efeitos mistos com pergunta e repetição como efeitos aleatórios): exploratória.
- **Toda análise não listada aqui é declarada como exploratória** no relatório.

## 7. Critérios de exclusão

- Execução interrompida por erro de infraestrutura (API fora do ar, timeout): repetida integralmente, e o evento registrado.
- Saída que não passa na validação JSON após 2 novas tentativas: conta como resposta errada (não excluída), para não favorecer nenhuma condição.
- Nenhuma execução é excluída por ter resultado "estranho".

## 8. Ameaças à validade

| Ameaça | Mitigação |
|---|---|
| Mais contexto em B e C | Registrar tokens; condição C existe justamente para isso |
| Instruções diferentes entre condições | Mesmo texto-base; só o bloco de contexto muda |
| Contaminação | Corpus fictício + teste sem documentos |
| Viés do juiz | Outra família, cego, calibração humana |
| Corpus feito por quem conhece a hipótese | Gabarito congelado antes de qualquer execução |
| Generalização | Um único domínio e um único modelo: resultados não generalizam sem replicação |
| Mudança silenciosa do modelo pelo fornecedor | Registrar identificador exato; executar todas as condições intercaladas no mesmo período |
| "Lost in the middle" prejudica C sem relação com memória | Registrar posição da informação relevante; discutir no relatório |

## 9. Dados e reprodutibilidade

```
experiments/001-memory-continuity/
  protocol.md          (este documento)
  config.yaml          (modelo, temperatura, N, orçamento, sementes)
  corpus/session_1/ ... session_3/
  answer_key/facts.yaml, questions_q1.yaml, q2, q3, rubric.md
  prompts/             (instruções-base e blocos por condição)
results/001/<data>_<execução>/
  calls.jsonl          (toda chamada ao modelo)
  memory.sqlite        (condição B, estado final de cada sessão)
  transcript.jsonl     (condição C)
  answers.jsonl, scores.csv
```

Reprodução: `uv run bh run experiments/001-memory-continuity/config.yaml`. Com o cache ativo, a reexecução reproduz as mesmas respostas; sem cache, reproduz o procedimento.

## 10. Código necessário (escopo; implementação na Fase 1, etapa 3)

| Módulo | Responsabilidade |
|---|---|
| `bh.models` | Interface de modelos + 2 adaptadores (testado e juiz) |
| `bh.runtime` | Log JSONL, cache, orçamento, checkpoint |
| `bh.memory` | Esquema SQLite, escrita, revisão, recuperação v1 |
| `bh.roles.analyst` | Prompt e esquema de saída da análise |
| `bh.roles.memory_writer` | Converte análise em operações de memória |
| `bh.experiments.exp001` | Executa condições, sessões e repetições |
| `bh.eval` | Correção automática, juiz cego, cálculo de métricas, bootstrap |
| `tests/` | Testes da memória (nada é apagado, revisões rastreadas), do cache e da correção automática |

Configuração ilustrativa (`config.yaml`):

```yaml
experiment: "001-memory-continuity"
protocol_version: "1.0"
model_under_test: { provider: "<definir>", model: "<id exato>", temperature: 0.7 }
judge:            { provider: "<outra família>", model: "<id exato>", temperature: 0.0 }
conditions: [A_no_memory, B_structured_memory, C_raw_transcript]
repetitions: 10
pilot: false
budget: { max_usd: 50, max_tokens: 20000000 }
seed: 1729
```

## 11. Entregáveis

1. Corpus e gabarito congelados.
2. Código do experimento com testes.
3. Protocolo 1.0 congelado (commit marcado).
4. Dados brutos de todas as execuções.
5. Planilha de métricas e notebook ou script de análise.
6. Relatório: resultados primários, secundários, exploratórios, limitações, desvios e próximos experimentos.

## 12. Registro de desvios

| Data | Desvio | Motivo | Impacto esperado |
|---|---|---|---|
| | | | |

## 13. Critério de conclusão do experimento

O Experimento 001 está concluído quando: (a) a execução principal terminou para as três condições; (b) a análise primária foi feita exatamente como pré-registrada; (c) o relatório foi escrito com seção de limitações e desvios; (d) outra pessoa (ou outra sessão) consegue reexecutar a análise a partir dos dados brutos.
