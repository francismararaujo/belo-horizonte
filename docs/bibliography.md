# BELO HORIZONTE: Bibliografia Inicial

Versão 0.2, 29 de novembro de 2026

Todas as referências abaixo foram conferidas por busca na web em 29/11/2026 (autores, ano, título, veículo e identificador). "Verificado" significa que a referência existe e os dados bibliográficos estão corretos. **Não** significa que o conteúdo foi lido e validado pelo laboratório: cada uma ainda precisa de uma nota de leitura em `knowledge/`.

Legenda de relevância: **[E1]** essencial para o Experimento 001; **[F]** fundamentos conceituais; **[M]** método; **[F2]** Fase 2; **[F3]** Fase 3.

## 1. O que é inteligência e como medi-la

1. **[F]** Chollet, F. (2019). *On the Measure of Intelligence*. arXiv:1911.01547.
   Por que ler: propõe medir inteligência como eficiência de aquisição de habilidades, não como desempenho em tarefas. Base para a pergunta "como medir evolução de capacidade".
2. **[F]** Legg, S., & Hutter, M. (2007). Universal Intelligence: A Definition of Machine Intelligence. *Minds and Machines*, 17(4), 391-444. DOI 10.1007/s11023-007-9079-x.
   Por que ler: definição formal de inteligência independente de substrato. Útil e também limitada (não computável na prática).

## 2. Mente, substrato e consciência

3. **[F]** Putnam, H. (1967). Psychological Predicates. In W. H. Capitan & D. D. Merrill (Eds.), *Art, Mind, and Religion* (pp. 37-48). University of Pittsburgh Press. Reimpresso como "The Nature of Mental States" em *Mind, Language and Reality* (Cambridge UP, 1975), DOI 10.1017/CBO9780511625251.023.
   Por que ler: origem do argumento da realizabilidade múltipla, núcleo filosófico da tese orientadora.
4. **[F]** Chalmers, D. J. (1995). Facing Up to the Problem of Consciousness. *Journal of Consciousness Studies*, 2(3), 200-219. https://consc.net/papers/facing.html
   Por que ler: distingue problemas "fáceis" (funcionais) do problema "difícil" (experiência). Justifica separar inteligência de consciência.
5. **[F]** Block, N. (1995). On a confusion about a function of consciousness. *Behavioral and Brain Sciences*, 18(2), 227-247. DOI 10.1017/S0140525X00038188.
   Por que ler: distinção entre consciência de acesso e consciência fenomenal.
6. **[F]** Butlin, P., et al. (2023). *Consciousness in Artificial Intelligence: Insights from the Science of Consciousness*. arXiv:2308.08708.
   Por que ler: avaliação sistemática de sistemas de IA contra indicadores derivados de teorias científicas da consciência. Referência principal para o princípio "não afirmar consciência".

## 3. Memória em sistemas de linguagem

7. **[E1]** Lewis, P., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *NeurIPS 2020*. arXiv:2005.11401.
   Por que ler: base da recuperação de informação externa acoplada a modelos.
8. **[E1]** Packer, C., et al. (2023). *MemGPT: Towards LLMs as Operating Systems*. arXiv:2310.08560. (Preprint, sem revisão por pares.)
   Por que ler: arquitetura de memória hierárquica gerenciada pelo próprio modelo; comparação direta com a Camada 4.
9. **[E1]** Park, J. S., et al. (2023). Generative Agents: Interactive Simulacra of Human Behavior. *UIST '23*. DOI 10.1145/3586183.3606763.
   Por que ler: fluxo de memória com observação, reflexão e recuperação por relevância, recência e importância.
10. **[E1]** Liu, N. F., et al. (2024). Lost in the Middle: How Language Models Use Long Contexts. *TACL*, 12, 157-173. DOI 10.1162/tacl_a_00638.
    Por que ler: modelos usam pior a informação no meio de contextos longos. Explicação alternativa central para o Grupo C (transcrição bruta).
11. **[E1]** Maharana, A., et al. (2024). Evaluating Very Long-Term Conversational Memory of LLM Agents. *ACL 2024*, 13851-13870. DOI 10.18653/v1/2024.acl-long.747.
    Por que ler: benchmark LoCoMo; métodos de avaliação de memória de longo prazo.
12. **[E1]** Wu, D., et al. (2025). LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory. *ICLR 2025*. arXiv:2410.10813.
    Por que ler: categorias de habilidade de memória (extração, raciocínio temporal, atualização de conhecimento, abstenção) que inspiram as métricas do Experimento 001.
13. **[F]** Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. *PNAS*, 114(13), 3521-3526. DOI 10.1073/pnas.1611835114.
    Por que ler: aprendizagem contínua nos pesos. Contraste com a memória externa usada aqui.

## 4. Agentes, crítica e multiagentes

14. **[F2]** Wang, L., et al. (2024). A Survey on Large Language Model based Autonomous Agents. *Frontiers of Computer Science*, 18(6), 186345. DOI 10.1007/s11704-024-40231-1.
15. **[F2]** Shinn, N., et al. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning. *NeurIPS 2023*. arXiv:2303.11366.
    Por que ler: "aprendizagem" por memória verbal de erros, sem alterar pesos. Muito próximo do que o laboratório faz.
16. **[F2]** Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. (2024). Improving Factuality and Reasoning in Language Models through Multiagent Debate. *ICML 2024*, PMLR 235. arXiv:2305.14325.
17. **[F2]** Wang, X., et al. (2023). Self-Consistency Improves Chain of Thought Reasoning in Language Models. *ICLR 2023*. arXiv:2203.11171.
    Por que ler: amostragem múltipla com votação. É o **controle obrigatório** de H2 (mesmo orçamento sem especialização).
18. **[F2]** Cemri, M., et al. (2025). Why Do Multi-Agent LLM Systems Fail? *NeurIPS 2025, Datasets and Benchmarks*. arXiv:2503.13657 (citar a v3, taxonomia MAST).
    Por que ler: catálogo de modos de falha de sistemas multiagentes; leitura obrigatória antes de construir a Camada 3.
19. **[F2]** Lu, C., Lu, C., Lange, R. T., Foerster, J., Clune, J., & Ha, D. (2024). *The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery*. arXiv:2408.06292.
    Por que ler: estado da arte e limitações de "descoberta automatizada" (H4).

## 5. Método e avaliação

20. **[M]** Zheng, L., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. *NeurIPS 2023, Datasets and Benchmarks*. arXiv:2306.05685.
    Por que ler: vieses de modelos usados como avaliadores (posição, extensão, autopreferência). Fundamenta as regras do juiz no Experimento 001.
21. **[M]** Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018). The preregistration revolution. *PNAS*, 115(11), 2600-2606. DOI 10.1073/pnas.1708274114.
22. **[M]** Ioannidis, J. P. A. (2005). Why Most Published Research Findings Are False. *PLoS Medicine*, 2(8), e124. DOI 10.1371/journal.pmed.0020124.
    Por que ler: por que amostras pequenas, muitas análises e flexibilidade de desenho produzem falsos positivos.

## 6. Autonomia e computação no espaço

23. **[F3]** Francis, R., et al. (2017). AEGIS autonomous targeting for ChemCam on Mars Science Laboratory: Deployment and results of initial science team use. *Science Robotics*, 2(7), eaan4582. DOI 10.1126/scirobotics.aan4582.
    Por que ler: autonomia científica real em Marte; mostra que H5 na forma original já foi demonstrada.
24. **[F3]** Baumann, R. C. (2005). Radiation-induced soft errors in advanced semiconductor technologies. *IEEE Transactions on Device and Materials Reliability*, 5(3), 305-316. DOI 10.1109/TDMR.2005.853449.
    Por que ler: base física dos erros por radiação em semicondutores.
25. **[F3]** LaBel, K. A. (2004). *Space Radiation Effects on Electronics: Simple Concepts and New Challenges*. NASA/GSFC. NTRS 20050139699. https://ntrs.nasa.gov/citations/20050139699
    Por que ler: introdução acessível aos efeitos de radiação espacial em eletrônica.
26. **[F3]** NASA Spinoff (2025). *Cutting-Edge Computing Goes Spaceborne*. https://spinoff.nasa.gov/node/11565 (fonte institucional, sem revisão por pares).
    Por que ler: computador comercial (HPE Spaceborne Computer) operando na ISS com proteção contra radiação feita em software. Relevante para H5 reformulada.

## 7. Pendências de verificação

- Versão revisada do AI Scientist possivelmente publicada na *Nature* em 2026: **não confirmada**. Manter o arXiv até conferir.
- Versão posterior do relatório de Butlin et al. com outro título: **não confirmada**. Manter o arXiv:2308.08708.
- Não foi encontrado artigo revisado por pares sobre os resultados do HPE Spaceborne Computer.

## 8. Leituras sugeridas para começar (ordem)

1. Liu et al. 2024 (Lost in the Middle)
2. Park et al. 2023 (Generative Agents), seção de memória
3. Wu et al. 2025 (LongMemEval)
4. Zheng et al. 2023 (LLM-as-a-Judge)
5. Nosek et al. 2018 (pré-registro)
6. Chollet 2019, seções 1 a 3
7. Chalmers 1995

Os cinco primeiros dão o embasamento direto do Experimento 001.
