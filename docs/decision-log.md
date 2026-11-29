# PDI 2027 — Registro de decisões


Objetivo: preparar a transição para AI Engineering em 2027.2, usando o projeto prático como laboratório, sem abandonar a formação em engenharia de software.


## DEC-001 — Orientação da formação
Data: 2026-11-28
Status: Aceita
Decisão: formação híbrida com predominância em engenharia aplicada. Distribuição inicial: 75% engenharia aplicada, 15% fundamentos de IA e 10% matemática aplicada, ajustável conforme a evolução.
Contexto: o objetivo é construir e operar sistemas de IA, não pesquisar ou treinar modelos do zero. Há necessidade de construir bases matemáticas, especialmente nos temas novos, antes de aplicações que dependam delas.
Consequências: estudar fundamentos de álgebra linear, probabilidade, estatística, cálculo, grafos e otimização na profundidade necessária; combinar explicações introdutórias, exercícios e experimentos em Python. Aproveitar conhecimentos anteriores de probabilidade e estatística. A profundidade e a sequência exatas serão ajustadas durante a trilha.


## DEC-002 — System Design
Data: 2026-11-28
Status: Aceita
Decisão: opção B — formação complementar. O produto será o laboratório principal, mas haverá estudo de problemas arquiteturais que não necessariamente aparecem nele.
Contexto: preservar a evolução como engenheiro generalista, a preparação para posições mais competitivas e a capacidade de discutir trade-offs.
Consequências: System Design será transversal à trilha. Incluir estudos complementares sobre pagamentos, consistência distribuída, particionamento, mensageria e processamento de eventos em escala. A distribuição semanal ainda será definida.


## DEC-003 — Rotina estruturada com flexibilidade
Data: 2026-11-28 | Status: Aceita
Contexto: conciliar disciplina, investigações técnicas e vida pessoal.
Decisão: dedicação de referência de 10 horas semanais, 2 horas de segunda a sexta. Segunda: fundamentos; terça: experimentação; quarta e quinta: produto; sexta: System Design e desenvolvimento. Sábado: mentoria e dedicação adicional conforme disponibilidade; domingo: descanso. Os objetivos semanais prevalecem sobre os dias temáticos.
Consequências: dezembro terá calendário especial. Ajustar a rotina conforme a fase do projeto.


## DEC-004 — Metodologia de ensino e curadoria
Data: 2026-11-28 | Status: Aceita
Contexto: maximizar o tempo de aprendizagem e evitar dependência intelectual da IA ou busca excessiva de materiais.
Decisão: aprendizagem orientada ao produto, com curadoria semanal pelo mentor, priorizando documentação oficial, artigos, papers e cursos gratuitos. Aproveitar os livros Fundamentos de Arquitetura de Software e Arquitetura de Software: As Partes Difíceis. Não exigir aquisição de cursos.
Consequências: cada roteiro semanal indicará objetivos, leituras obrigatórias e opcionais, exercícios, aplicação, critérios de aprendizagem e tempo estimado. Distinguir dominar, compreender e conhecer. Ciclo: problema real, estudo, experimento manual, implementação assistida, validação e reflexão. Delegar tarefas já dominadas; praticar fundamentos novos sem depender da geração de código.


## DEC-005 — Mentoria e avaliação do aprendizado
Data: 2026-11-28 | Status: Aceita
Contexto: medir autonomia técnica e julgamento, não apenas atividades concluídas ou código gerado pela IA.
Decisão: realizar encontros semanais aos sábados, com retrospectiva, avaliação oral sem consulta, design review, feedback e planejamento da próxima semana. Avaliação mensal dos seis pilares: Python e engenharia de software; fundamentos de IA e LLMs; retrieval; agentes; avaliação, segurança e confiabilidade; System Design e infraestrutura.
Consequências: avaliar capacidade de explicar, prever comportamento adverso, diagnosticar problemas, defender alternativas e escrever versões simplificadas do zero. Revisitar mensalmente o mapa de intensidade e ajustar a trilha. Horário dos encontros ainda não definido.


## DEC-006 — Artigos e posicionamento profissional
Data: 2026-11-28 | Status: Aceita
Contexto: transformar aprendizados técnicos em visibilidade profissional sem competir com o desenvolvimento do produto.
Decisão: publicar organicamente artigos técnicos no LinkedIn, tendo uma publicação mensal como referência, não como obrigação. Priorizar qualidade e profundidade.
Consequências: os artigos devem nascer de desafios reais de engenharia, apresentando problema, alternativas, decisões, trade-offs, resultados e aprendizados. Evitar tutoriais superficiais e não publicar apenas para cumprir uma meta.


## DEC-007 — Estratégia tecnológica
Data: 2026-11-28 | Status: Aceita
Contexto: alinhar a formação às competências demandadas pelo mercado de AI Engineering, sem transformar a familiaridade com Java/Spring em critério dominante.
Decisão: priorizar fundamentos antes de frameworks. Python e APIs de LLMs são essenciais; LangGraph, LangChain, PostgreSQL/pgvector, FastAPI, Docker, Linux, Azure AI Foundry, Kubernetes e OpenTelemetry têm prioridade alta; Terraform e Redis, média; KServe, Triton, Ray Serve, Neo4j/GraphRAG e Go, exploratória. C++ fica fora do escopo inicial. Azure é a referência inicial de cloud, não uma escolha definitiva de arquitetura ou exclusão de AWS/GCP.
Consequências: estudar conceitos transferíveis entre provedores, mapear serviços equivalentes quando pertinente, validar a demanda do mercado ao longo da trilha e decidir a stack do produto mediante requisitos, custos e trade-offs. Não presumir que Spring AI seja inexistente no mercado, mas não o priorizar nesta formação.


## DEC-008 — Escopo de dezembro e planejamento incremental
Data: 2026-11-28 | Status: Aceita
Contexto: iniciar em dezembro de 2026 com clareza arquitetural antes da implementação definitiva.
Decisão: priorizar Architecture Discovery (45%), Python e engenharia de software (35%) e fundamentos de IA e LLMs (20%), como referências ajustáveis. Migração para Linux é atividade preparatória. Dezembro será dedicado à arquitetura e experimentos isolados, incluindo provas de conceito, sem obrigação de implementar definitivamente o MVP.
Consequências: buscar ambiente configurado, fundamentos de Python, experimentos com LLMs, escopo do MVP, arquitetura inicial, backlog de janeiro e avaliação mensal. Planejar janeiro ao final de dezembro e repetir o ciclo mensalmente, com direção estratégica até junho e detalhamento semanal adaptável.


## DEC-009 — Orçamento e eficiência econômica
Data: 2026-11-28 | Status: Aceita
Contexto: o produto é inicialmente um laboratório de aprendizagem, sem usuários externos ou necessidade de infraestrutura comercial.
Decisão: orçamento inicial de R$ 0; priorizar execução local e cotas gratuitas antes e após a implantação, enquanto forem suficientes. Gastos pontuais exigem avaliação de necessidade. A assinatura do ChatGPT é separada dos custos operacionais do produto.
Consequências: manter custo zero enquanto execução local e cotas gratuitas forem suficientes. Quando houver necessidade justificada, avaliar um orçamento limitado. Monitorar custos, limites e eficiência; confirmar disponibilidade de planos gratuitos antes de adotá-los.


## Refinamento da trilha — 29/11/2026

- Evals desde os primeiros experimentos com LLMs: exemplos de referência, critérios explícitos, regressões e análise de falhas.
- LLMOps como disciplina transversal: versionamento de prompts e modelos, tracing, tokens, custo, latência e qualidade.
- Segurança desde o design: prompt injection, isolamento de contexto, permissões mínimas de ferramentas e proteção de dados.
- Inferência e serving: fundamentos de GPU, quantização, modelos locais e comparação exploratória de KServe, Triton e Ray Serve, sem tornar essas ferramentas pré-requisitos do MVP.

Manter os seis pilares, a distribuição 75/15/10 e a referência de 10 horas semanais; incorporar as práticas conforme os experimentos exigirem. Evals, LLMOps e segurança são critérios incrementais de qualidade, não trilhas paralelas. Priorizar autonomia em avaliação, operação e segurança de aplicações; compreensão de inferência e familiaridade com frameworks de serving. Repriorizar atividades menos relevantes se houver conflito de tempo; preservar System Design generalista, fundamentos antes de frameworks e execução local/recursos gratuitos. A matriz detalha evidências e o roadmap orienta a progressão; nenhum nível é presumido.
