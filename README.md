# BELO HORIZONTE

Laboratório independente e pessoal de pesquisa sobre a continuidade da inteligência em sistemas não biológicos.

> **In English.** BELO HORIZONTE is an independent, personal research lab on the continuity of intelligence in non-biological systems. The guiding thesis (philosophical, not tested directly) is that intelligence may not be exclusive to biology. The testable research program asks which architectural components (memory, specialization, critique, fault tolerance) produce measurable gains beyond what more compute alone provides. Protocols are pre-registered, negative results are published, and every comparison controls the compute budget. Documents are written in Portuguese.

**Tese orientadora (filosófica, não testada diretamente):** a inteligência pode não ser exclusiva da biologia.

**Programa de pesquisa (testável):** quais componentes arquiteturais (memória, especialização, crítica, tolerância a falhas) produzem ganhos mensuráveis além do que se obtém apenas com mais computação?

## Estado atual

Fase 1. Os documentos estão nas versões 0.2 e 0.3, aguardando revisão do fundador. Nenhum código escrito ainda.

## Documentos

| Entrega | Arquivo |
|---|---|
| 1. Documento fundador | [docs/founding-charter.md](docs/founding-charter.md) |
| 2. Hipóteses científicas | [docs/scientific-hypothesis.md](docs/scientific-hypothesis.md) |
| 3. Áreas e agenda de pesquisa | [docs/research-agenda.md](docs/research-agenda.md) |
| 3. Bibliografia verificada | [docs/bibliography.md](docs/bibliography.md) |
| 4. Arquitetura técnica | [docs/technical-architecture.md](docs/technical-architecture.md) |
| 5. Experimento 000 (validação do pipeline) | [experiments/000-pipeline-validation/protocol.md](experiments/000-pipeline-validation/protocol.md) |
| 5. Protocolo do Experimento 001 | [experiments/001-memory-continuity/protocol.md](experiments/001-memory-continuity/protocol.md) |
| Trilha lateral: Experimento 006 (inversões de bits) | [experiments/006-bitflip-resilience/protocol.md](experiments/006-bitflip-resilience/protocol.md) |
| 6. Plano de execução | [docs/execution-plan.md](docs/execution-plan.md) |
| Reflexão interna 001: a "catástrofe" e a tese da extensão | [docs/reflexoes/001-catastrofe-e-extensao.md](docs/reflexoes/001-catastrofe-e-extensao.md) |

## Estrutura do repositório

```
docs/                     documentos fundadores, hipóteses, agenda, bibliografia, arquitetura, plano
  decisions/              registro de decisões (ADRs)
  reflexoes/              reflexões internas (não são protocolos nem resultados)
experiments/
  000-pipeline-validation/  validação do pipeline com benchmark público
  001-memory-continuity/    memória e continuidade da pesquisa
  006-bitflip-resilience/   resiliência de um modelo local a inversões de bits
```

As pastas de código (`src/bh/`), testes e resultados entram a partir da Fase 1, conforme a [arquitetura técnica](docs/technical-architecture.md).

## Princípios

1. Evidência, plausível, desconhecido e especulação são rotulados separadamente.
2. Protocolos são pré-registrados antes da execução.
3. Resultados negativos são publicados.
4. Toda comparação controla o orçamento de computação.
5. Supervisão humana sobre toda ação externa; sem autorreplicação; interrupção sempre possível.
6. Nenhuma afirmação de consciência artificial.

## Como contribuir

Críticas aos protocolos, referências e replicações são bem-vindas. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Como citar

Use o arquivo [CITATION.cff](CITATION.cff), ou o botão "Cite this repository" do GitHub.

## Licença

- Documentos, protocolos e textos: [CC BY 4.0](LICENSE-docs.md).
- Código: [MIT](LICENSE).
