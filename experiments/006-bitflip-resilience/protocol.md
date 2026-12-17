# Experimento 006: Resiliência de um modelo local a inversões de bits

Versão 0.1 (esboço), 29 de novembro de 2026
Linha de pesquisa: E (computação espacial). Hipótese relacionada: H5 reformulada.
Status: **esboço**. Antes de virar protocolo pré-registrado, é preciso levantar e verificar a literatura sobre injeção de falhas em redes neurais (área ainda não coberta pela bibliografia).

## 1. Motivação

No espaço, partículas de radiação podem inverter bits na memória de um computador (*single event upsets*, ver Baumann 2005 e LaBel 2004 na bibliografia). Se um dia sistemas inteligentes operarem longe da Terra, é importante saber **como a qualidade de um modelo se degrada quando seus pesos são corrompidos** e se mitigações simples em software recuperam parte dessa qualidade.

Este experimento leva a provocação original sobre radiação para o terreno da ciência testável, **sem afirmar nada sobre radiação como mecanismo de cognição**. É uma **simulação**: não envolve radiação real nem hardware espacial.

## 2. Pergunta

Como a qualidade de um modelo de linguagem pequeno, executado localmente, cai em função da taxa de inversões de bits aleatórias nos seus pesos? E quanto dessa perda é recuperada por mitigações baratas?

## 3. Desenho (esboço)

- **Modelo:** um modelo aberto pequeno (por exemplo, de 0,5 a 3 bilhões de parâmetros), rodando no Mac do fundador.
- **Variável independente 1:** taxa de inversão de bits nos pesos, em escala logarítmica (por exemplo, de 10^-9 a 10^-4 por bit), com zero como controle.
- **Variável independente 2:** onde ocorre a inversão (bits de expoente, de mantissa ou de sinal; camadas iniciais ou finais).
- **Variável independente 3:** mitigação:
  - nenhuma;
  - verificação de integridade e recarga dos pesos (checksum por bloco);
  - limitação de valores extremos nos pesos;
  - redundância: 3 execuções com corrupções independentes e votação.
- **Variáveis dependentes:** acurácia num conjunto fixo de perguntas com resposta curta; perplexidade num texto fixo; taxa de saídas incoerentes; custo extra de tempo e energia de cada mitigação.
- **Repetições:** várias sementes de corrupção por nível.

## 4. Resultado esperado (sem presumir)

Uma **curva de degradação** por tipo de bit e por mitigação. Qualquer formato de curva é resultado válido, inclusive "a primeira inversão de bit de expoente já destrói o modelo" ou "o modelo é surpreendentemente robusto".

## 5. Por que vale fazer cedo

- É barato: roda localmente, sem custo de API.
- É concreto e rápido: cabe em um ou dois fins de semana depois que o ambiente estiver pronto.
- Mantém viva a dimensão espacial do projeto enquanto as Fases 1 e 2 avançam.

## 6. Antes de executar

1. Levantar e **verificar** a literatura sobre injeção de falhas e resiliência de redes neurais a erros de memória.
2. Definir se a pergunta ainda é aberta para modelos de linguagem pequenos, ou ajustar para o que falta na literatura.
3. Escrever o protocolo pré-registrado no padrão do Experimento 001.

## 7. Segurança

Execução 100% local, sem rede, sem compra de hardware. Qualquer passo com hardware físico (Fase 3) exige aprovação explícita e orçamento definido.
