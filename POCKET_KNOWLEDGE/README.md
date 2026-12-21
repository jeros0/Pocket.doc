# Pocket Knowledge — Implementação específica

Esta área registra como aplicar (ou adaptar) conhecimentos gerais ao ambiente Pocket.

## Documentos principais

- [WORLD_MASTER_PLAN.md](WORLD_MASTER_PLAN.md) — planejamento mestre do mundo procedural: regiões, camadas transversais, prioridades, checklist global e protocolo de desenvolvimento.
- [POCKET_ENGINEERING_AND_CREATION_GUIDE.md](POCKET_ENGINEERING_AND_CREATION_GUIDE.md) — guia/skill de estudo e criação: referências oficiais e independentes, classificação de evidências, workflow, compatibilidade, performance mobile, prompts reutilizáveis e recomendações para THE HUMAN FREQUENCY.
- [POCKET_REALISM_CASE_STUDY_JAPANESE_STREET.md](POCKET_REALISM_CASE_STUDY_JAPANESE_STREET.md) — estudo de caso de uma rua japonesa procedural muito realista: texturas Canvas, iluminação aproximada, asfalto molhado, pós-processamento, batching, carregamento em etapas e hipóteses de performance. Evidências ainda não verificadas.
- [POCKET_COMPATIBILITY_AND_PERFORMANCE_MATRIX.md](POCKET_COMPATIBILITY_AND_PERFORMANCE_MATRIX.md) — matriz operacional para testar runtime, 2D/3D, WebGL/Three.js, materiais, shaders, áudio, input, armazenamento e desempenho sustentado; inclui prioridades P0–P2 e fichas de experimento. Todos os itens aguardam validação própria.

## Regra de separação

- A teoria e as técnicas independentes ficam em `KNOWLEDGE_BASE/`.
- Aqui ficam compatibilidade, arquitetura, APIs, limitações observadas, testes reproduzíveis e soluções específicas do Pocket.
- Uma técnica não deve ser marcada como suportada apenas porque existe em Unity, Unreal, Three.js ou outra engine.

## Modelo de evidência

Cada recurso deve receber um estado explícito:

- **VERIFIED** — observado/testado diretamente no Pocket, com contexto suficiente.
- **REPORTED** — relatado em documentação ou experiência, ainda sem reprodução independente.
- **UNKNOWN** — suporte ou comportamento não confirmado.
- **UNSUPPORTED** — confirmado como indisponível no ambiente documentado.
- **WORKAROUND** — alternativa prática para uma limitação.

Registre versão, arquivo/área afetada, teste, resultado e limitações. Diferencie observação de hipótese sobre a causa.

## Temas iniciais

- Procedural generation on Pocket
- Pocket performance and mobile constraints
- Graphics/rendering compatibility
- Runtime and project architecture
- Implementation experiments

O documento principal `Pocket, Explained..md` permanece separado; esta pasta deve conter guias operacionais especializados e atualizáveis.
