# Catálogo de Skills, Bibliotecas e Repositórios Externos

> Catálogo de fontes externas para consulta e estudo. Os projetos permanecem nos repositórios originais; este documento guarda referências, finalidade e notas de compatibilidade. Não é uma cópia nem um espelho dos códigos.

**Última revisão dos links:** 19/12/2026

## Como usar este catálogo

Quando uma tarefa surgir, consultar primeiro os repositórios relacionados antes de implementar do zero.

Podemos pedir a um agente de IA para:
1. Abrir e examinar o repositório público indicado.
2. Localizar os diretórios, arquivos e algoritmos relevantes.
3. Explicar a arquitetura e resumir como a implementação funciona.
4. Comparar a abordagem com nossas necessidades.
5. Recomendar o que reutilizar, adaptar ou apenas estudar.

**Não é necessário clonar para uma primeira inspeção** quando o agente dispõe de acesso ao GitHub ou à web. Para executar, testar, compilar, modificar ou integrar o projeto, normalmente será necessário obter os arquivos no ambiente de desenvolvimento. Acesso de leitura ao repositório não significa que o agente consiga executar o código remotamente.

## 1. Skills para agentes de IA

Skills são instruções e fluxos de trabalho que ajudam um agente a desenvolver uma tarefa. Não são, por si só, bibliotecas de runtime.

| Repositório | Escopo | Observações |
|---|---|---|
| [worldgen-skills](https://github.com/mulosbron/worldgen-skills) | Arquitetura de geração de mundos 2D, 2.5D e 3D: ruído, terrenos, biomas, cavernas, distribuição, cidades, dungeons e autotiling. | Orientações agnósticas de engine, com exemplos em Godot/GDScript e pseudocódigo portátil. |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Coleção ampla de Skills de desenvolvimento de jogos, incluindo procedural-gen, IA, performance, shaders, física e workflows. | Abrange várias engines, incluindo Three.js. Consultar a Skill específica e suas referências. |
| [godot-game-skills](https://github.com/TheMarco/godot-game-skills) | Skills de geração procedural, persistência, debugging, performance e desenvolvimento de jogos em Godot. | Mais específico de Godot 4/GDScript; útil como referência de processo, não como integração direta com Pocket. |
| [godot-ai-skills](https://github.com/hbilal9/godot-ai-skills) | Skills e scaffold para criação, QA e acabamento de jogos Godot. | Orientado a Godot 4.6; verificar requisitos e versão antes de aproveitar. |

## 2. Bibliotecas e implementações de algoritmos

| Repositório | O que oferece | Possível aplicação |
|---|---|---|
| [FastNoise Lite](https://github.com/Auburn/FastNoiseLite) | Implementações de ruído procedural: Perlin, OpenSimplex, Cellular e outros métodos/combinações, com versões em várias linguagens. | Terrenos, biomas, máscaras, distribuição e variação procedural. Verificar a linguagem/porta e a licença da versão escolhida. |
| [Wave Function Collapse — original](https://github.com/mxgmn/WaveFunctionCollapse) | Implementação de WFC para gerar bitmaps e tilemaps a partir de exemplos, com restrições de padrões locais. | Mapas, padrões de construção, layouts e composição modular. O repositório original é em C#; não presumir compatibilidade direta com JavaScript. |
| [Wave Function Collapse — JavaScript port](https://github.com/kchapelier/wavefunctioncollapse) | Port em JavaScript do algoritmo original. | Ponto de partida mais próximo do ecossistema web; avaliar manutenção, API e limitações antes de integrar. |
| [THREE.Terrain](https://github.com/IceCreamYou/THREE.Terrain) | Biblioteca de geração de terrenos para Three.js, com métodos de heightmap, composição de formas e ferramentas de terreno. | Referência próxima da stack gráfica do Pocket. Conferir versão de Three.js, API e desempenho no runtime atual. |
| [libtcod](https://github.com/libtcod/libtcod) | Toolkit para roguelikes, com ferramentas de mapas, pathfinding, FOV e geração procedural. | Estudar algoritmos de mapas, navegação e visibilidade. Não é uma biblioteca JavaScript/Three.js pronta para uso direto. |

## 3. Projetos completos, demos e laboratórios

| Repositório | Conteúdo | Por que estudar |
|---|---|---|
| [Godot 4 Procedural Generation — GDQuest demos](https://github.com/gdquest-demos/godot-4-procedural-generation) | Coleção didática de algoritmos e demonstrações de PCG, incluindo Random Walker e geração de níveis. | Ver algoritmos isolados funcionando em projetos pequenos. |
| [ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | Studio React + Vite + Three.js com terrenos finitos e infinitos, chunks, planetas, biomas, ruído em camadas, água, nuvens e exportação. | Referência especialmente relevante para estudar arquitetura de terreno e ferramentas na stack web/Three.js. O projeto tem escopo grande; não assumir que tudo é adequado ao Pocket. |
| [Wave Function Collapse — exemplos e tilesets](https://github.com/mxgmn/WaveFunctionCollapse) | Código original, amostras, tilesets e documentação do WFC. | Entender a implementação original e os limites do algoritmo. |

## 4. Ordem inicial de exploração

1. **worldgen-skills** — consultar quando estivermos projetando um sistema procedural completo.
2. **FastNoise Lite** — consultar quando precisarmos de ruído e funções-base já implementadas.
3. **THREE.Terrain** — estudar quando trabalharmos em terreno na stack Three.js.
4. **ProceduralTerrains** — investigar arquitetura de chunks, biomas, streaming e processamento na GPU.
5. **GDQuest demos** — estudar implementações didáticas e comparar algoritmos.
6. **Wave Function Collapse** — aprofundar geração baseada em restrições e padrões.
7. **awesome-gamedev-agent-skills** — consultar como índice amplo de Skills para outras disciplinas de jogos.

## 5. Regras antes de reutilizar código

- Ler README, licença, dependências, versão, atividade do projeto e limitações conhecidas.
- Respeitar licença, copyright, avisos e atribuição exigida. Não remover créditos.
- Distinguir algoritmo estudado, código adaptado e dependência incorporada.
- Não presumir que uma biblioteca para Unity, Godot, C#, C++ ou navegador comum funciona no Pocket.
- Para Pocket, verificar especialmente compatibilidade com React/Three.js r187, runtime, memória, desempenho mobile e forma de carregamento.
- Preferir primeiro uma inspeção remota e um pequeno teste de viabilidade; só depois considerar copiar ou integrar arquivos.
- Registrar no conhecimento específico do Pocket qualquer teste real, com versão, procedimento, resultado e limitações.

## 6. Modelo de pedido para investigar um repositório

> Investigue este repositório público: [URL]. Não copie nem implemente ainda. Examine a estrutura, README, licença, dependências e os arquivos relacionados a [sistema desejado]. Explique a arquitetura e o algoritmo, identifique o que pode ser reutilizado, o que exigiria adaptação e o que não é compatível com nosso ambiente React/Three.js r187 no Pocket. Separe fatos observados de inferências e proponha um teste mínimo de viabilidade.

## 7. Limite deste catálogo

Os links apontam para projetos externos mantidos por seus autores. A inclusão aqui significa **referência para investigação**, não aprovação integral, auditoria de segurança, validação de qualidade ou confirmação de compatibilidade. Revisar o estado do projeto e a licença novamente no momento do uso.
