# PDI 2027 — Matriz de competências
Baseline inicial | 28/11/2026 | Alvo: junho de 2027
Finalidade: avaliar prontidão técnica para entrevistas de AI Engineering, sem confundir estudo, entrega assistida e autonomia. Níveis iniciais abaixo são hipóteses qualitativas baseadas na trajetória relatada; nenhum nível foi certificado. Confirmar nas mentorias. As metas são propostas revisáveis, não requisitos garantidos de uma vaga.
## Escala de proficiência
NE — Não avaliado: evidência insuficiente. L0 — Sem familiaridade demonstrada. L1 — Conhecer: explicar o conceito e reconhecer exemplos. L2 — Compreender e aplicar com apoio: executar um exercício, explicar decisões e limitações. L3 — Autonomia: implementar e diagnosticar uma solução, defender trade-offs, reproduzir versão mínima sem IA. L4 — Domínio em produção: demonstrar resultados operacionais, medir riscos e orientar decisões em cenários complexos. L4 não é exigência geral para junho.
## P1 — Software Engineering & Python
Baseline: experiência em backend Java/Kotlin, testes e microsserviços; Python ainda a avaliar. Meta: L3 em Python, tipagem, dependências, testes, FastAPI, async/await e concorrência; L2 em runtime e particularidades de memória. Go exploratório, C++ fora do escopo inicial.
Evidências: programa escrito manualmente, testes, API funcional, exercício de timeout/cancelamento e investigação de concorrência. Comparar comportamentos com Java sem depender de geração de código.
## P2 — Fundamentos de IA e LLMs
Baseline: integração e fundamentos a avaliar; matemática nova em vários tópicos, contato anterior com probabilidade e estatística. Meta: L3 em APIs, structured outputs e tool calling; L2 em tokenização, embeddings, sampling, contexto, transformers e inferência; L1–L2 em treinamento e matemática aplicada.
Evidências: experimentos reproduzíveis, cálculo de similaridade, comparação de parâmetros, explicação de limites do modelo e tratamento de respostas inválidas.
## P3 — Retrieval & Knowledge Systems
Baseline: bancos relacionais conhecidos; retrieval vetorial e RAG a avaliar. Meta: L3 em RAG, chunking, embeddings, busca vetorial e avaliação de recuperação; L2 em busca híbrida e reranking; GraphRAG exploratório.
Evidências: corpus autorizado, conjunto de consultas com referência, comparação de configurações e métricas de retrieval (por exemplo Recall@k), análise de falhas e custo.
## P4 — Agentic Systems
Baseline: orquestração com LangGraph e memória agêntica a avaliar. Meta: L3 em workflows, estado, ferramentas, memória e tratamento de falhas; L2 em multiagentes e human-in-the-loop. Justificar quando fluxo determinístico é preferível a agentes.
Evidências: workflow funcional, contratos de ferramentas, persistência, testes de transições, limites de execução e cenários de recuperação.
## P5 — AI Evaluation, Reliability & Security
Baseline: experiência transferível em resiliência e observabilidade backend; avaliação de IA e segurança específica a avaliar. Meta: L3 em datasets de referência, avaliação de qualidade, tracing, métricas de custo/latência, guardrails e testes de prompt injection; L2 em red-teaming, explicabilidade e estatística de experimentos.
Evidências: suite de avaliações versionada, relatório de regressões, testes de vazamento e isolamento, métricas de falhas e comparação de modelos. Distinguir qualidade do texto e evidência de aprendizagem.
## P6 — AI System Design & Infrastructure
Baseline: experiência transferível em sistemas distribuídos, Kafka, observabilidade e containers; cloud, Kubernetes e serving de ML a avaliar. Meta: L3 em arquitetura de aplicações, caching, model routing, deploy, operação e trade-offs; L2 em Azure, Kubernetes, IaC e fundamentos de GPU/serving; KServe, Triton, Ray Serve e otimização avançada exploratórios.
Evidências: ADRs, aplicação com acesso controlado, CI/CD, observabilidade, testes de carga e resiliência, orçamento e discussão de alternativas. System Design complementar: pagamentos, consistência, particionamento, mensageria e processamento de eventos.
## Profundidade e critérios transversais
Os níveis abaixo refinam as metas existentes, sem novos pilares. L3 é autonomia demonstrável no laboratório; L4 continua fora da exigência geral. L2 é compreensão aplicada com apoio; L1 é familiaridade.

| Competência | Meta | Evidência mínima |
|---|---|---|
| Evals (P3/P5) | L3 | Dataset pequeno e versionado com casos normais, limites e adversariais; testes determinísticos e avaliações probabilísticas com repetições quando viáveis; comparar duas configurações sobre os mesmos casos, reportar regressões, custo e limitações. |
| LLM-as-a-Judge (P5) | L2 | Comparar julgamento automático com amostra revisada por humano; explicar vieses de posição, verbosidade e dependência do modelo, sem tratar o juiz como verdade absoluta. |
| LLMOps (P2/P5/P6) | L3 | Versionar prompt, modelo e parâmetros; correlacionar traces, tokens, latência, erros e qualidade; demonstrar routing/fallback com limites; integrar uma avaliação de regressão ao CI e definir sinal de monitoramento pós-deploy. |
| Segurança (P4/P5/P6) | L3 | Threat model enxuto; testes de injection direta e indireta, isolamento de contexto/memória e permissões de ferramentas; demonstrar proteção de dados e menor privilégio, com limites dos guardrails explicitados. |
| Red teaming (P5) | L2 | Exercitar cenários adversariais controlados e registrar falhas residuais; não confundir ausência de falhas na amostra com segurança comprovada. |
| Inferência e serving (P2/P6) | L2 | Explicar GPU, quantização, batching e KV cache; executar um modelo pequeno localmente se houver recursos e comparar latência, throughput e memória, indicando hardware e limitações. Sem GPU disponível, usar medições em CPU e explicar as diferenças esperadas, sem inventar benchmarks. |
| KServe, Triton, Ray Serve (P6) | L1 | Explicar finalidade, diferenças e condições de adoção; nenhuma implantação dos três é obrigatória. |

Reutilizar os experimentos e o projeto principal para produzir evidências. Para RAG, separar recuperação (por exemplo Recall@k) de qualidade/fidelidade da resposta; para agentes, avaliar também trajetória, contratos e efeitos das ferramentas. Definir critérios antes da comparação, preservar casos de regressão e reservar casos não usados no ajuste quando viável. Não exigir plataforma de evals, observabilidade distribuída ou serving dedicado antes que a complexidade justifique.

## Histórico mensal
Novembro de 2026: baseline qualitativo, ainda sem avaliação formal. Dezembro de 2026 a junho de 2027: preencher ao final de cada mês com competência, nível observado, evidência verificável, lacuna e próximo passo. Registrar NE quando não houver evidência. Não elevar nível apenas por conclusão de curso.
## Prontidão em junho/julho
Revisar evidências contra vagas reais: demonstrar autonomia nas competências essenciais, defender decisões arquiteturais, explicar fundamentos e limites, investigar falhas e apresentar resultados. Lacunas em infraestrutura de ML/GPU e linguagens de desempenho devem ser explicitadas. 
