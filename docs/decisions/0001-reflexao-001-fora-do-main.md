# 0001: Reflexão 001 fica fora do main

- Data: 2026-12-17
- Estado: aceita

## Contexto
A reflexão 001 (`docs/reflexoes/001-catastrofe-e-extensao.md`) discute a tese orientadora a partir do relatório de risco da Anthropic de dezembro de 2026. O repositório passou a ser público em 17/12/2026. A seção 14 do documento fundador trata reflexões sobre a tese como material interno: a comunicação externa fala apenas de perguntas, métodos e resultados. O fundador delegou a decisão ao parceiro técnico.

## Decisão
A reflexão 001 permanece no ramo `reflexao-catastrofe-e-extensao` e não é juntada ao `main`.

## Consequências
- O `main`, que é a face pública do laboratório, continua falando só de perguntas, métodos e resultados.
- Como o repositório é público, o ramo e o pull request que o atualizou também são visíveis para quem procurar. Manter a reflexão realmente interna exige outro lugar (por exemplo, um repositório privado separado), o que fica para decisão do fundador.
- Se algum indicador da seção 5 virar hipótese (H6), ele entra no `main` como protocolo, sem o texto da reflexão.
