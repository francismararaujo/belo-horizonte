# BELO HORIZONTE: Agenda de Pesquisa e Áreas Científicas

Versão 0.2, 29 de novembro de 2026

## 1. Áreas científicas relevantes

| Área | Contribuição para o projeto | Linhas |
|---|---|---|
| Filosofia da mente | Funcionalismo, realizabilidade múltipla, distinção inteligência e consciência | A, F |
| Ciência cognitiva | Modelos de memória (episódica, semântica), aprendizagem, metacognição | A, B |
| Aprendizado de máquina e PLN | Modelos de linguagem, recuperação aumentada, aprendizagem contínua | A, B |
| Sistemas multiagentes | Coordenação, debate, divisão de tarefas, modos de falha | C |
| Engenharia de sistemas tolerantes a falhas | Redundância, checkpoints, detecção de erros | D, E |
| Física de radiação em eletrônica | Inversões de bits, dose total, mitigação | E |
| Robótica e autonomia espacial | Operação com latência e sem supervisão contínua | D, E |
| Metodologia científica e estatística | Pré-registro, poder estatístico, reprodutibilidade | todas |
| Ciência da informação e preservação digital | Formatos duráveis, integridade, proveniência | G |

## 2. As dez perguntas fundamentais, classificadas

| # | Pergunta original | Classificação | Como o laboratório trata |
|---|---|---|---|
| 1 | A inteligência depende de substrato biológico? | Filosófica | Revisão bibliográfica; posição declarada como tese orientadora |
| 2 | Quais propriedades caracterizam um sistema inteligente? | Conceitual | Adotar definição operacional por linha de pesquisa (ver Chollet 2019) |
| 3 | Como diferenciar inteligência, consciência, memória e autonomia? | Conceitual | Glossário oficial no documento fundador, seção 7 |
| 4 | Uma arquitetura mantém continuidade funcional de conhecimento? | **Empírica** | H1, Experimento 001 |
| 5 | Como medir evolução de capacidade? | Metodológica | Métricas longitudinais com tarefas fixas reaplicadas ao longo do tempo |
| 6 | Sistemas distribuídos têm propriedades ausentes no agente isolado? | **Empírica** | H2, Experimento 002, com orçamento igualado |
| 7 | Limites físicos, energéticos e computacionais? | **Empírica** (engenharia) | H5, Fase 3 |
| 8 | IA capaz de operar fora da Terra? | Engenharia aplicada | Fase 3, em simulação; sem hardware de voo |
| 9 | Papel da radiação e energia? | Engenharia | Linha E: tolerância a erros; radiação como cognição permanece especulação |
| 10 | Preservar conhecimento diante de falhas e interrupções? | **Empírica** | H3 e linha G |

## 3. Sequência de experimentos prevista

| Exp. | Hipótese | Fase | Depende de |
|---|---|---|---|
| 000 | Validação do pipeline (engenharia, sem hipótese) | 1 | arquitetura mínima |
| 001 | H1, memória e autocorreção | 1 | 000 |
| 001b | Recuperação por palavras-chave versus por embeddings | 2 | 001 |
| 002 | H2, especialização versus orçamento | 2 | 001 (infraestrutura) |
| 003 | H3, degradação sob falhas simuladas | 2 a 3 | 001, 002 |
| 004 | H4, redescoberta de resultados ocultados | 3 | 002 |
| 005 | H5, modelos locais sob restrição energética | 3 | hardware disponível |
| 006 | H5, resiliência a inversões de bits nos pesos (simulação local) | trilha lateral desde a Fase 1 | ambiente local; revisão de literatura |

Regra: um experimento só começa quando o anterior do qual depende tem relatório escrito, mesmo que o resultado seja negativo.
