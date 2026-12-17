# Registro de decisões

Esta pasta guarda os registros de decisão do laboratório (ADRs): uma decisão por arquivo, numerada em ordem.

Use quando mudar algo já pré-registrado (protocolo, métrica, corpus, orçamento) ou tomar uma decisão de arquitetura que outra pessoa precisaria entender depois.

## Formato

Nome do arquivo: `NNNN-titulo-curto.md`, por exemplo `0001-uv-como-gerenciador.md`.

```
# NNNN: Título

- Data: AAAA-MM-DD
- Estado: proposta | aceita | substituída por NNNN

## Contexto
O que motivou a decisão.

## Decisão
O que foi decidido.

## Consequências
O que muda, o que fica mais difícil, o que precisa ser revisto.
```
