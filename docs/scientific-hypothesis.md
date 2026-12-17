# BELO HORIZONTE: Hipóteses Científicas

Versão 0.2, 29 de novembro de 2026

## 1. Por que a hipótese original foi reformulada

A hipótese original dizia que "determinadas capacidades **podem** ser implementadas e ampliadas em sistemas não biológicos". Isso é uma afirmação de **existência**: um único exemplo a confirma, e nenhum resultado do laboratório poderia refutá-la. Hipóteses assim não são falsificáveis no sentido popperiano.

A solução adotada:

- A ideia ampla vira **tese orientadora** (ver `founding-charter.md`, seção 3), declarada como posição filosófica.
- O laboratório trabalha com um **programa de pesquisa** composto de hipóteses **comparativas, mensuráveis e refutáveis**.

## 2. Formulação do programa de pesquisa

**Pergunta-programa:** em sistemas construídos sobre modelos de linguagem existentes, quais componentes arquiteturais (memória externa, especialização de papéis, crítica, tolerância a falhas) produzem ganhos mensuráveis de desempenho, consistência ou robustez **além** do que se obtém apenas aumentando a computação disponível para o mesmo modelo?

O ponto central é o **controle de orçamento**: um componente só conta como contribuição de arquitetura se superar um controle que recebe a mesma quantidade de computação (tokens, chamadas) sem aquele componente.

## 3. Hipóteses secundárias reformuladas

Para cada hipótese: enunciado, variáveis, critério de refutação, explicações alternativas e status.

---

### H1: Continuidade por memória estruturada

**Enunciado.** Em uma investigação distribuída em várias sessões, um sistema com memória externa estruturada (registros de afirmações, evidências, hipóteses e dúvidas, com recuperação seletiva) apresenta maior consistência entre sessões e maior taxa de revisão correta diante de evidência contraditória do que (a) um sistema sem memória e (b) um sistema que recebe a transcrição bruta das sessões anteriores com orçamento de tokens equivalente.

- **Variável independente:** condição de memória (nenhuma / transcrição bruta / memória estruturada).
- **Variáveis dependentes:** acurácia em perguntas com gabarito; taxa de contradição entre sessões; taxa de revisão correta após contradição plantada; taxa de afirmações sem fonte; custo (tokens, tempo).
- **Variáveis controladas:** modelo e versão, temperatura, corpus, perguntas, prompts-base, orçamento máximo de tokens de entrada.
- **Refutação:** se a memória estruturada não superar a transcrição bruta nas métricas primárias com significância pré-definida, H1 é rejeitada para aquele cenário. Se superar apenas a condição sem memória, conclui-se que o ganho vem de **ter histórico**, e não de **organizá-lo**.
- **Explicações alternativas:** ganho por mais tokens de contexto; ganho por o prompt da condição com memória ser mais detalhado; propagação de erros (memória reforçando afirmações incorretas); efeito de posição no contexto ("lost in the middle").
- **Foco do Experimento 001:** a métrica primária é a **autocorreção** (revisar o que foi refutado e manter o que não foi). A recuperação de informação é secundária, por já ser bem estudada. A hipótese rival de que a memória cristaliza erros é pré-registrada junto.
- **Status:** testável agora. Experimento 001.

---

### H2: Especialização versus orçamento

**Enunciado.** Em tarefas de análise científica com resposta verificável, um sistema de agentes com papéis distintos (pesquisa, hipótese, crítica, avaliação) supera um agente único **com o mesmo orçamento total de tokens**, incluindo a variante em que o agente único gera várias respostas e escolhe por votação ou autoavaliação.

- **Variável independente:** arquitetura (agente único / agente único com amostragem múltipla e votação / multiagente com papéis).
- **Variáveis dependentes:** acurácia, taxa de erros detectados, custo, variância entre repetições.
- **Refutação:** se o multiagente não superar o agente único com amostragem múltipla sob orçamento igual, a vantagem atribuída à especialização é rejeitada para aquela classe de tarefa.
- **Explicações alternativas:** ganho apenas por mais amostras; ganho por prompts melhores nos papéis especializados (controlar usando o mesmo texto de instrução combinado no agente único).
- **Status:** testável na Fase 2. Experimento 002.

---

### H3: Degradação graciosa sob restrições operacionais

**Enunciado.** Sob falhas injetadas (perda de mensagens, indisponibilidade temporária de componentes, latência de comunicação de minutos a horas simulada, corrupção de parte da memória), um sistema projetado com checkpoints, redundância e verificação mantém uma fração maior do desempenho de referência do que o mesmo sistema sem esses mecanismos.

- **Variável independente:** presença dos mecanismos de tolerância; intensidade da falha (níveis pré-definidos).
- **Variáveis dependentes:** desempenho relativo ao cenário sem falha; tempo de recuperação; taxa de saídas incorretas silenciosas (erro não detectado).
- **Refutação:** curvas de degradação sem diferença significativa entre as condições.
- **Explicações alternativas:** os mecanismos apenas gastam mais computação; as falhas simuladas não representam falhas reais.
- **Status:** testável em simulação na Fase 3.

---

### H4: Descoberta assistida (reformulada como hipótese de contribuição verificável)

**Enunciado original:** sistemas podem contribuir para conhecimento científico novo.
**Problema:** "conhecimento novo" é difícil de verificar e já existem demonstrações parciais na literatura.

**Enunciado reformulado.** Em um conjunto de problemas com resposta conhecida mas **ocultada** do sistema (por exemplo, achados publicados após a data de corte do modelo, ou relações plantadas em dados sintéticos), um sistema com ciclo hipótese, crítica e teste recupera mais respostas corretas e propõe menos hipóteses falsas do que um sistema sem ciclo de crítica.

- **Refutação:** sem diferença na taxa de acerto ou aumento de hipóteses falsas.
- **Alternativas:** vazamento de dados de treinamento (o modelo "já sabia"); por isso preferir dados sintéticos ou posteriores ao corte do modelo.
- **Status:** Fase 2 ou 3, depois de H1 e H2.

---

### H5: Operação sob restrições físicas (reformulada como engenharia mensurável)

**Enunciado original:** arquiteturas adequadas podem operar em ambientes extremos.
**Problema:** isso já foi demonstrado em formas específicas (rovers com navegação e seleção de alvos autônomas). A contribuição precisa ser mais estreita.

**Enunciado reformulado.** Para modelos locais pequenos executados em hardware de baixo consumo, existe uma relação mensurável entre orçamento energético, taxa de erros de memória injetados (simulando inversões de bits) e qualidade de tarefa, e mecanismos de mitigação em software (redundância de execução, checagem de consistência) recuperam parte da qualidade perdida a um custo energético quantificável.

- **Variáveis:** potência ou energia por tarefa; taxa de erros injetados; presença de mitigação; qualidade da tarefa.
- **Refutação:** mitigações sem ganho mensurável ou com custo que as torna inviáveis no orçamento definido.
- **Status:** Fase 3, dependente de hardware.

---

## 4. Hipóteses nulas e explicações alternativas gerais

Aplicam-se a todo experimento do laboratório:

1. **Efeito do modelo-base:** ganhos podem vir de um modelo melhor, não da arquitetura. Controle: mesmo modelo e versão em todas as condições.
2. **Efeito de computação:** ganhos podem vir de mais tokens ou chamadas. Controle: orçamento igualado.
3. **Efeito de prompt:** ganhos podem vir de instruções melhor escritas. Controle: instruções idênticas exceto pela variável testada.
4. **Propagação de erro:** memória pode cristalizar erros. Medida: taxa de afirmações incorretas que persistem entre sessões.
5. **Autonomia aparente:** comportamento "autônomo" pode ser só uma sequência roteirizada. Medida: desempenho em situações não previstas no roteiro.
6. **Adaptação não é aprendizagem de parâmetros:** mudanças de comportamento por memória externa devem ser descritas como tal.
7. **Contaminação:** o modelo pode já conhecer o material de teste. Controle: corpus sintético ou posterior à data de corte.
8. **Viés do avaliador:** avaliadores automáticos têm vieses (posição, extensão, autopreferência). Controle: avaliação cega, avaliador de outra família de modelos, calibração humana.
9. **Ausência de evidência de consciência:** nenhum resultado aqui é evidência de experiência subjetiva.

## 5. Escala de rótulos epistêmicos

Toda afirmação em documentos do laboratório recebe um rótulo:

| Rótulo | Significado |
|---|---|
| **[EVIDÊNCIA]** | Sustentada por resultado reprodutível ou fonte verificada |
| **[PLAUSÍVEL]** | Consistente com o conhecimento atual, mas não testada aqui |
| **[DESCONHECIDO]** | Pergunta aberta, sem base para decidir |
| **[ESPECULAÇÃO]** | Ideia motivadora sem caminho de teste definido |

Exemplos: "LLMs perdem desempenho quando a informação relevante fica no meio de contextos longos" [EVIDÊNCIA, ver bibliografia]. "Memória estruturada melhora continuidade" [PLAUSÍVEL, testada no Exp. 001]. "Inteligência pode existir sem biologia" [ESPECULAÇÃO filosófica / tese orientadora]. "Radiação como mecanismo de cognição" [ESPECULAÇÃO, sem hipótese testável].
