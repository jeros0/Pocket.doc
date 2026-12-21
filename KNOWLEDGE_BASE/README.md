# Knowledge Base — Game Development

Biblioteca independente de engine e plataforma para técnicas, princípios, algoritmos e estudos reutilizáveis no desenvolvimento de jogos.

## Objetivo

Transformar pesquisas, experiências e conversas em conhecimento operacional que uma IA ou desenvolvedor consiga consultar e aplicar na prática — não apenas em resumos superficiais.

## Organização

- `procedural-generation.md` — fundamentos de geração procedural, coerência de conteúdo e escalabilidade.
- `procedural-noise.md` — Value/Gradient Noise, Simplex, fBm, Domain Warping e Voronoi/Worley.
- `performance-optimization.md` — princípios gerais de otimização e diagnóstico.
- `case-study-no-mans-sky.md` — estudo de caso sobre geração contínua, voxels, regiões, LOD e pipeline de mundo.
- `chunks-world-streaming-and-crowds.md` — chunks, streaming de mundo, persistência, emendas, LOD de simulação, flow fields e hordas.
- `flow-fields-and-chunk-boundaries.md` — flow fields em profundidade, cost/integration/direction fields, segurança de navegação, bordas de chunks, determinismo, rios e validação procedural.\n- `gerstner-ocean-and-boat-flotation.md` — ondas de Gerstner, shader oceânico, Fresnel/GGX, espuma, esteira e flutuação de barco sincronizada com a superfície.\n- `external-skills-libraries-and-repositories.md` — catálogo de Skills para agentes de IA, bibliotecas, implementações e projetos externos para consulta antes de desenvolver do zero.

## Padrão de documentação

Cada técnica deve registrar, quando aplicável:

1. **O que é** — definição precisa.
2. **Problema que resolve** — quando usar.
3. **Como funciona** — mecanismo e etapas.
4. **Implementação** — pseudocódigo ou exemplo.
5. **Parâmetros e trade-offs** — custo, qualidade e limitações.
6. **Combinações** — técnicas que funcionam bem em conjunto.
7. **Armadilhas** — erros comuns e falsas simplificações.
8. **Aplicabilidade** — engine/plataforma e requisitos.
9. **Estado da evidência** — validado, princípio consolidado, hipótese ou pendente de teste.

## Regra editorial

Não tratar toda afirmação encontrada em conversa, vídeo ou pesquisa como verdade estabelecida. Separar conhecimento consolidado, heurísticas, afirmações dependentes de implementação e pontos que exigem teste. Preservar o conhecimento geral mesmo quando uma plataforma específica não oferece suporte direto.

## Relação com Pocket

A documentação geral fica aqui. Adaptações, compatibilidade, limitações e experimentos específicos do Pocket ficam em `POCKET_KNOWLEDGE/`, sem misturar as duas camadas.
