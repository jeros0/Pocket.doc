# Performance Optimization for Games

**Status:** primeira versão em construção; princípios gerais e heurísticas iniciais.  
**Escopo:** conceitos independentes de engine. Recursos específicos devem ser confirmados na documentação e no profiler da plataforma-alvo.

## 1. Mentalidade: medir antes de otimizar

- Use o profiler da engine e ferramentas do dispositivo.
- Identifique se o gargalo é CPU, GPU, memória, I/O, rede, sincronização ou compilação/carregamento de recursos.
- 60 FPS corresponde a aproximadamente 16,67 ms por frame; 30 FPS, aproximadamente 33,33 ms. O orçamento real inclui todos os sistemas e pode variar conforme o alvo.
- Reduzir resolução pode ajudar a identificar gargalos de GPU, mas é apenas um teste heurístico: mudanças de resolução também podem afetar outros custos e não substituem profiling.
- Teste no hardware mais fraco que o jogo pretende suportar.
- Avalie estabilidade, frame pacing, aquecimento e duração prolongada, não apenas FPS máximo.

## 2. CPU, memória e alocações

- Evite alocações temporárias frequentes em loops executados a cada frame quando isso causar pressão de garbage collection.
- Reutilize estruturas e objetos quando apropriado.
- Object pooling pode ajudar com objetos transitórios criados e destruídos frequentemente; não é automaticamente melhor para todo objeto.
- Evite buscas repetidas por nome ou hierarquia em cada frame; mantenha referências válidas e gerencie seu ciclo de vida.
- Atualize sistemas por evento ou em frequências adequadas, em vez de recalcular tudo continuamente.
- Distribua atualizações em rodízio quando nem todos os objetos precisam ser atualizados no mesmo frame.
- Observe a complexidade dos algoritmos. Operações O(n²) podem se tornar caras em populações grandes; use estruturas espaciais ou algoritmos mais adequados quando o perfil justificar.

## 3. Renderização

- Reduza draw calls por batching, atlases ou instancing quando apropriado e suportado.
- Controle transparência e overdraw, especialmente em cenas com muitas camadas.
- Limite luzes dinâmicas e sombras em tempo real; considere iluminação pré-calculada quando o pipeline e a natureza da cena permitirem.
- Use frustum culling e occlusion culling quando disponíveis e eficazes.
- Billboards, sprites e geometria simplificada podem representar objetos distantes.
- Reutilizar materiais e geometria pode reduzir custo e consumo de memória.
- Fog pode ocultar a distância de desenho como escolha artística, mas não substitui gerenciamento real de visibilidade e geometria.

## 4. Física e simulação

- Prefira colisores simples quando representarem adequadamente a forma e a interação.
- Desative ou coloque em sleep corpos físicos inativos quando a engine permitir.
- Use timestep fixo para simulação física quando exigido pelo modelo, separando-o da frequência de renderização.
- Simplifique simulações distantes e atualize agentes em frequências compatíveis com sua relevância.

## 5. Recursos e carregamento

- Comprima texturas e áudio com formatos adequados ao dispositivo e à qualidade desejada.
- ASTC é uma opção em alguns dispositivos móveis, mas suporte, compatibilidade e fallback precisam ser verificados.
- Carregue recursos de forma assíncrona quando suportado e necessário.
- Faça streaming e descarregue recursos fora de uso para controlar memória.
- Divida operações longas em etapas para evitar travamentos.
- Loading screens devem refletir progresso real sempre que possível.
- Shader/pipeline warmup pode reduzir travamentos de compilação inicial em engines e pipelines que oferecem esse mecanismo; verificar suporte e custo.

## 6. Dispositivos móveis

- Considere aquecimento e thermal throttling em sessões longas.
- Defina uma meta de FPS adequada ao dispositivo e à experiência.
- Resolução dinâmica e scaling podem ajudar, mas dependem da engine, renderer e hardware.
- Controle número de materiais, luzes, sombras, partículas e transparências.
- Monitore RAM e comportamento após vários minutos de jogo.
- Teste instalação, inicialização, carregamento, suspensão/retomada e sessões prolongadas.

## 7. Estruturas de dados e arquitetura

- Spatial grids, spatial hashes, quadtrees e outras estruturas podem acelerar consultas locais; escolha conforme distribuição e tipo de consulta.
- Arrays contíguos e arquitetura data-oriented/ECS podem melhorar localidade de memória e throughput em determinados workloads.
- Multithreading/jobs são úteis para tarefas paralelizáveis, mas exigem respeito às regras de thread safety e ao modelo da engine.
- Lookup tables podem substituir cálculos caros em casos específicos, com trade-offs de memória, precisão e atualização.
- Fixed timestep pode estabilizar simulação, mas requer estratégia para acumulação de tempo e renderização.

## 8. Heurísticas e armadilhas

- “Se o jogador não vê, não processe” é uma boa provocação, não uma regra absoluta: áudio, simulação, consequências persistentes e coerência do mundo podem exigir atualização fora da tela.
- Pooling indiscriminado pode aumentar memória e complexidade.
- Batching pode prejudicar culling granular ou aumentar trabalho em outros pontos.
- Reduzir qualidade visual sem medir pode não resolver o gargalo real.
- Otimizações devem ser verificadas por benchmark/profiling antes e depois.

## 9. Checklist pré-lançamento

- [ ] Testado no dispositivo mais fraco suportado.
- [ ] Sessões longas testadas para aquecimento e throttling.
- [ ] Picos de frame time identificados e tratados.
- [ ] Alocações e garbage collection avaliados.
- [ ] Draw calls, overdraw e sombras avaliados.
- [ ] Texturas e áudio usam formatos adequados.
- [ ] Carregamento e descarregamento de recursos testados.
- [ ] Física e IA usam frequências adequadas.
- [ ] Memória monitorada durante sessões prolongadas.
- [ ] FPS e frame pacing estáveis.
- [ ] Limpeza de listeners, recursos e referências verificada.

## 10. Próxima etapa

Para cada engine/plataforma, criar uma matriz de suporte com os campos: recurso, disponibilidade, versão, restrições, alternativa, evidência e teste reproduzível. Não presumir que recursos comuns em Unity/Unreal existem em outro ambiente.
