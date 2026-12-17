# BELO HORIZONTE: Plano de Execução

Versão 0.3, 29 de novembro de 2026

## 1. Premissas

- Projeto pessoal, uma pessoa (o fundador) com Claude como parceiro técnico.
- **Tempo semanal ainda não definido.** As estimativas abaixo estão em **horas de trabalho do fundador**. Com 8 horas por semana, a Fase 1 leva cerca de 6 a 8 semanas, não 30 dias. Com 15 horas por semana, cerca de 4 semanas.
- **Orçamento de API ainda não definido.** Estimativa para a Fase 1: entre 30 e 100 dólares, incluindo piloto e execução principal. Limite rígido configurado no código.
- Contas, chaves e repositório **pessoais**, separados da empresa.

## 2. Marcos de duas semanas

Num projeto solo, sem prazo externo, o maior risco é perder o fôlego. Por isso a Fase 1 é dividida em marcos curtos, e **cada marco termina com algo que funciona**.

| Marco | Duração alvo | Etapas | Termina com |
|---|---|---|---|
| M1: Base | 2 semanas | 1.1, 1.2 (início), 1.3 | Documentos 1.0 aprovados; repositório criado |
| M2: Pipeline | 2 semanas | 1.4, 1.5, 1.7 (versão mínima), Experimento 000 | Pipeline rodando de ponta a ponta num benchmark público; custo real medido |
| M3: Corpus | 2 semanas | 1.6, 1.2 (fim) | Corpus fictício e gabarito congelados |
| M4: Piloto e congelamento | 1 a 2 semanas | 1.8, 1.9 | Piloto feito; protocolo 1.0 com tag no Git |
| M5: Execução e relatório | 2 semanas | 1.10, 1.11, 1.12 | Relatório do Experimento 001 |
| Trilha lateral | quando houver fôlego, a partir de M2 | Experimento 006 (esboço, depois protocolo) | Curva de degradação por inversão de bits |

As durações supõem cerca de 8 horas por semana. Se um marco atrasar, o próximo espera; o que não se faz é pular para o seguinte com o anterior pela metade.

## 3. Fase 1: Fundação científica

| Etapa | Atividades | Depende de | Entregável | Critério objetivo de conclusão | Horas (fundador) |
|---|---|---|---|---|---|
| 1.1 Revisão dos documentos | Ler e aprovar ou contestar documento fundador, hipóteses, arquitetura e protocolo | nada | Versão 1.0 dos documentos | Fundador aprovou por escrito; divergências registradas em `docs/decisions/` | 3 a 5 |
| 1.2 Leitura de base | Ler as 5 primeiras referências da lista de leitura; escrever nota curta de cada | nada (paralela a 1.1) | 5 notas em `knowledge/` | 5 arquivos com resumo, relevância e críticas | 8 a 12 |
| 1.3 Repositório e ambiente | Criar repositório Git privado pessoal, `uv`, estrutura de pastas, `.env`, `ethics-and-safety.md` | 1.1 | Repositório inicial | `uv run pytest` executa (mesmo com zero testes); primeiro commit | 1 a 2 |
| 1.4 Infraestrutura mínima | Interface de modelos, 2 adaptadores, log, cache, orçamento | 1.3 | `bh.models`, `bh.runtime` | Testes passam; chamada real registrada em `calls.jsonl`; segunda chamada idêntica sai do cache; orçamento interrompe a execução quando excedido | 2 a 4 (Claude implementa, fundador revisa) |
| 1.4b Experimento 000 | Rodar o pipeline sobre 20 a 30 itens de um benchmark público (ver `experiments/000-pipeline-validation/`) | 1.4, 1.5, 1.7 mínimo | `results/000/report.md` | Todos os critérios do protocolo 000 marcados | 2 a 3 |
| 1.5 Memória v1 | Esquema SQLite, escrita, revisão, recuperação por texto | 1.4 | `bh.memory` | Testes: nada é apagado; revisão gera registro; recuperação retorna itens esperados num caso de teste | 2 a 3 |
| 1.6 Corpus e gabarito | Criar domínio fictício, 11 documentos, gabarito, perguntas Q1 a Q3, rubrica | 1.1 | `corpus/`, `answer_key/` | 70 perguntas com resposta; teste de contaminação feito; fundador revisou todos os documentos | 8 a 12 |
| 1.7 Runner e avaliação | Execução das condições A, B, C; correção automática; juiz cego; métricas; bootstrap | 1.4, 1.5, 1.6 | `bh.experiments.exp001`, `bh.eval` | Execução de teste com modelo barato roda de ponta a ponta e gera `scores.csv` | 2 a 4 |
| 1.8 Piloto | 1 repetição por condição com o modelo definitivo | 1.7 | Relatório do piloto | Custo real medido; erros corrigidos; N final decidido | 2 |
| 1.9 Congelamento | Protocolo 1.0, commit marcado | 1.8 | Tag `exp001-protocol-v1.0` | Tag existe no Git; mudanças posteriores só via registro de desvios | 0,5 |
| 1.10 Execução principal | 10 repetições por condição | 1.9 | Dados brutos em `results/001/` | 30 execuções completas, sem falhas de infraestrutura pendentes | 1 (acompanhamento) |
| 1.11 Calibração e análise | Correção humana de 20% das respostas abertas; análise pré-registrada | 1.10 | Métricas finais | Kappa calculado; análise primária feita exatamente como no protocolo | 4 a 6 |
| 1.12 Relatório | Resultados, limitações, desvios, próximos passos | 1.11 | `results/001/report.md` | Relatório com todas as seções do protocolo; dados reanalisáveis por terceiros | 3 a 5 |

**Total aproximado da Fase 1:** 39 a 60 horas do fundador.

**Caminho crítico:** 1.1, depois 1.3, 1.4, 1.5 e 1.7 (código), validados pelo Experimento 000 (1.4b); só então 1.6 (corpus); depois 1.8 a 1.12 em sequência. Fazer o 000 antes do corpus evita investir de 8 a 12 horas num corpus para um pipeline que ainda não funciona.

**Critério de conclusão da Fase 1:** relatório do Experimento 001 escrito, com análise pré-registrada executada, **qualquer que seja o resultado**.

## 4. Fase 2: Inteligência persistente e distribuída (resumo)

Só começa após o relatório do Experimento 001.

| Etapa | Entregável | Critério de conclusão |
|---|---|---|
| 2.1 Decidir próximos passos com base no Exp. 001 | Registro de decisão | Documento em `docs/decisions/` |
| 2.2 Experimento 001b (recuperação por embeddings) | Relatório | Mesmo padrão do 001 |
| 2.3 Papéis Critic, Hypothesis, Coordinator | Módulos com testes | Cada papel produz saída estruturada válida |
| 2.4 Experimento 002 (H2, orçamento igualado) | Protocolo pré-registrado e relatório | Comparação com controle de amostragem múltipla feita |
| 2.5 Avaliação longitudinal | Bateria de tarefas fixas reaplicável | Bateria versionada, executada ao menos duas vezes |

## 5. Fase 3: Ambientes extremos (resumo)

Depende dos resultados das Fases 1 e 2.

| Etapa | Entregável |
|---|---|
| 3.1 Modelos locais em hardware de baixo consumo (por exemplo, computador de placa única ou notebook) | Medições de energia por tarefa |
| 3.2 Simulador de restrições (latência, perda de mensagens, falhas de componentes) | Ferramenta + Experimento 003 |
| 3.3 Modelos locais sob restrição energética | Experimento 005 |
| 3.3b Inversões de bits nos pesos | Experimento 006, antecipado como trilha lateral da Fase 1 |
| 3.4 Avaliar protótipo físico com energia solar e rádio | Estudo de viabilidade, antes de qualquer compra |

Qualquer compra de hardware exige aprovação explícita do fundador e orçamento definido antes.

## 6. Rotina de trabalho sugerida

- **Sessão semanal de planejamento (30 min):** revisar o que foi feito, escolher as próximas etapas, registrar decisões.
- **Blocos de execução:** etapas de código podem ser feitas por Claude com revisão do fundador; etapas de leitura, revisão de corpus e calibração exigem o fundador.
- **Diário de laboratório:** `docs/lab-notebook.md`, uma entrada por sessão de trabalho (data, o que foi feito, problemas, decisões).

## 7. Riscos do plano

| Risco | Mitigação |
|---|---|
| Escopo cresce antes do primeiro resultado | Regra: nenhum componente novo sem experimento que o exija |
| Tempo do fundador menor que o previsto | Plano em horas, não em datas; etapas pequenas |
| Custo de API acima do previsto | Piloto obrigatório + limite rígido no código |
| Resultado negativo desanima | Critério de sucesso é o experimento bem feito, não a hipótese confirmada |
| Mistura com assuntos da empresa | Contas, repositório e máquina de trabalho do projeto separados |
