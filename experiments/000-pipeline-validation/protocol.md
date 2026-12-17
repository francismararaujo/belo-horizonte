# Experimento 000: Validação do pipeline com benchmark público

Versão 0.1, 29 de novembro de 2026
Natureza: **experimento de engenharia**, não de hipótese científica. Os resultados não entram em nenhuma conclusão científica do laboratório.

## 1. Objetivo

Antes de investir de 8 a 12 horas no corpus fictício do Experimento 001, validar de ponta a ponta, com dados prontos:

- interface de modelos, log, cache e limite de orçamento;
- memória v1 (escrita, revisão, recuperação);
- runner com as condições A, B e C;
- correção automática e cálculo de métricas;
- custo real por sessão.

## 2. Dados

Um subconjunto pequeno de um benchmark público de memória de longo prazo:

- **Opção preferida:** LongMemEval (Wu et al., 2025), porque inclui a categoria "atualização de conhecimento", próxima do foco de autocorreção do 001.
- **Alternativa:** LoCoMo (Maharana et al., 2024).

Antes de usar: conferir licença, formato e tamanho; registrar versão e hash em `data/sources/manifest.csv`.

Tamanho: 20 a 30 itens, com prioridade para os de atualização de conhecimento.

## 3. Procedimento

1. Adaptar os itens ao formato de sessões do runner.
2. Rodar as condições A, B e C, com **1 repetição**, usando um modelo barato.
3. Rodar novamente para conferir que o cache reproduz tudo a custo zero.
4. Forçar a interrupção no meio e conferir a retomada a partir do checkpoint.
5. Forçar o estouro do orçamento e conferir que a execução para.

## 4. Critérios de conclusão (todos obrigatórios)

- [ ] Execução completa das 3 condições, sem erro.
- [ ] `calls.jsonl` com todas as chamadas e custos.
- [ ] Reexecução vinda 100% do cache.
- [ ] Retomada após interrupção funcionando.
- [ ] Limite de orçamento interrompe a execução.
- [ ] `scores.csv` gerado, com métricas conferidas à mão em 5 itens.
- [ ] Custo por sessão medido e usado para recalcular o orçamento do 001.

## 5. Entregável

`results/000/report.md`: o que funcionou, o que quebrou, custo medido e ajustes feitos no código. Uma página basta.

## 6. Limite

Orçamento máximo de 10 dólares. Duração alvo: 1 a 2 semanas.
