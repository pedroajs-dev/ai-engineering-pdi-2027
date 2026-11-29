# Roadmap — dezembro de 2026 a junho de 2027

Direção estratégica revisável; os planos mensais definem atividades conforme evidências. Preservar seis pilares, 75% engenharia aplicada, 15% fundamentos de IA e 10% matemática aplicada, aproximadamente 10 horas semanais e System Design generalista.

| Pilar | Dez | Jan | Fev | Mar | Abr | Mai | Jun |
|---|---:|---:|---:|---:|---:|---:|---:|
| P1 Python e engenharia | 3 | 3 | 2 | 2 | 1 | 1 | 1 |
| P2 IA e LLMs | 3 | 3 | 2 | 2 | 2 | 1 | 1 |
| P3 Retrieval | 1 | 2 | 3 | 3 | 2 | 1 | 1 |
| P4 Agentes | 0 | 1 | 2 | 3 | 3 | 2 | 2 |
| P5 Evals, confiabilidade e segurança | 1 | 1 | 2 | 2 | 3 | 3 | 3 |
| P6 System Design e infraestrutura | 3 | 3 | 2 | 2 | 2 | 3 | 3 |

Intensidade qualitativa: 0 sem foco, 1 introdução/manutenção, 2 aplicação, 3 foco principal. Não são horas nem níveis de proficiência. Evals, LLMOps e segurança integram atividades dos demais pilares desde o início.

| Período | Foco principal | Práticas incrementais |
|---|---|---|
| Dez | Discovery, arquitetura, Python e LLMs | Casos de referência mínimos, registro de versões/métricas, fronteiras de confiança. |
| Jan | Fundamentos e implementação inicial | Harness simples de evals, logs e custo, contratos e testes determinísticos. |
| Fev | Retrieval | Avaliar recuperação e respostas separadamente; comparar estratégias, testar conteúdo recuperado não confiável. |
| Mar | Agentes e memória | Avaliar trajetórias e ferramentas; isolamento, permissões, tracing e fallback. |
| Abr | Evals e segurança | Regressões automatizadas, judge calibrado, cenários adversariais e revisão de riscos. |
| Mai | Produção e operação | CI/CD com evals, observabilidade e routing; experimento de inferência local se viável, GPU/quantização/batching/KV cache. |
| Jun | Consolidação | Revisar evidências, regressões e trade-offs; familiaridade com KServe, Triton e Ray Serve sem obrigação de deploy. |

Priorizar o projeto principal como laboratório; não criar quatro trilhas independentes. Se o tempo for insuficiente, reduzir ferramentas exploratórias e otimizações prematuras antes de sacrificar os fundamentos, a avaliação e o System Design complementar. Nenhum resultado ou nível de competência é presumido.
