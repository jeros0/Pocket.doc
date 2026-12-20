# Procedural Generation

**Status:** documento em construção; conteúdo inicial consolidado a partir das primeiras notas de estudo.  
**Escopo:** princípios independentes de engine. Implementações específicas devem ser documentadas separadamente.

## 1. Princípio fundamental: aleatoriedade controlada

Geração procedural robusta não é sorteio irrestrito. É a produção de conteúdo por algoritmos, parâmetros, regras e fontes de variação controladas.

### 1.1 Determinismo e seeds

- Uma seed permite reproduzir uma sequência de geração, desde que o algoritmo, sua versão, os parâmetros e a ordem de chamadas permaneçam compatíveis.
- Para mundos grandes, é preferível que a geração de uma região dependa de uma seed global e de coordenadas locais, em vez de depender de uma única sequência global de números aleatórios.
- Uma forma conceitual é: `resultado = f(seed, coordenadas, parâmetros)`.
- Use fluxos de números pseudoaleatórios próprios por sistema ou região quando necessário. Isso evita que uma mudança no consumo de números aleatórios de um sistema altere inadvertidamente outros sistemas.
- Registre também versão do algoritmo e parâmetros relevantes se a reprodução de saves antigos for importante.

**Importante:** dizer que “a mesma seed sempre gera o mesmo mundo” é uma simplificação. Isso só é garantido se algoritmo, versão, parâmetros, dependências e convenções de coordenadas forem estáveis.

### 1.2 Salvar o mundo

Em mundos determinísticos, pode ser mais econômico salvar a seed, a versão da geração e as alterações persistentes feitas pelo jogador, em vez de serializar cada elemento imutável do mundo. A estratégia depende do tipo de jogo e da necessidade de preservar estados dinâmicos.

## 2. Famílias de algoritmos e técnicas

### 2.1 Noise functions

- **Perlin Noise:** campo de ruído contínuo, útil para terrenos, variações de altura e máscaras.
- **Simplex Noise:** alternativa de ruído gradiente com propriedades geométricas diferentes; desempenho e qualidade dependem da dimensão e da implementação. Não assumir que é sempre mais rápido.
- **OpenSimplex:** família de algoritmos relacionada, usada como alternativa em contextos nos quais se deseja evitar restrições de patente históricas do Simplex original; verificar a variante e licença efetivamente utilizadas.
- **fBm (fractional Brownian motion):** combinação de camadas de ruído em frequências e amplitudes diferentes para criar variação em múltiplas escalas. Controlar lacunaridade, ganho e número de oitavas.
- **Worley / Cellular Noise:** ruído baseado em distâncias a pontos-semente; útil para padrões celulares, regiões, manchas e estruturas fragmentadas.

Ruído não cria sozinho um mundo coerente. É normalmente combinado com máscaras, regras, curvas, dados de altitude, umidade, temperatura e restrições de design.

### 2.2 Geração por regras e estruturas

- **Wave Function Collapse (WFC):** montagem de padrões a partir de regras de compatibilidade e propagação de restrições. Útil para mapas em tiles, interiores e estruturas modulares. Pode exigir backtracking ou estratégias de resolução quando ocorre contradição.
- **L-systems:** gramáticas de reescrita para estruturas ramificadas, como plantas e árvores; extensões podem representar outros sistemas.
- **Poisson disk sampling:** distribuição de pontos com distância mínima aproximada/controlada, evitando tanto grades regulares quanto aglomerações excessivas.
- **BSP (Binary Space Partitioning):** subdivisão recursiva de espaço, útil em layouts de salas e dungeons.
- **Random Walk:** caminhadas aleatórias para criar caminhos, cavernas ou redes orgânicas; requer limites e pós-processamento para garantir jogabilidade.
- **Cellular Automata:** regras locais iterativas para produzir padrões, frequentemente usadas em cavernas e mapas orgânicos.

Escolher a técnica pelo tipo de estrutura desejada. Não existe um algoritmo procedural universal.

## 3. Coerência de criaturas e objetos gerados

O desafio não é apenas produzir variedade, mas produzir variedade plausível e legível.

### 3.1 Atributos-mãe e dependências

Defina primeiro atributos de alto nível, por exemplo:
- habitat: terrestre, aquático, aéreo ou combinações;
- porte e massa;
- dieta;
- locomoção;
- ambiente/clima;
- papel ecológico ou função no jogo.

Derive características subordinadas a partir desses atributos. Exemplo: habitat aquático influencia formato corporal, membros, respiração e comportamento. O conjunto exato de regras depende da direção artística e do grau de realismo desejado.

### 3.2 Restrições e validação

- Use tabelas de compatibilidade e intervalos de proporção.
- Evite sortear cada parte do corpo de forma independente.
- Valide relações entre partes, escala, centro de massa, locomoção e ambiente.
- Quando uma combinação for inválida, rejeite, corrija ou regenere com limite de tentativas.
- Mantenha espaço para exceções deliberadas: coerência não significa uniformidade biológica.

**Regra de design:** aleatoriedade dentro de um sistema de regras; não aleatoriedade sem estrutura.

## 4. Escala e geração por regiões

### 4.1 Chunks

Divida o mundo em regiões (chunks) e gere/carregue prioritariamente as regiões próximas do jogador. A dimensão ideal depende da densidade do mundo, do custo de geração, da memória e da frequência de deslocamento.

### 4.2 Geração incremental

Quando a geração for cara:
- execute em tarefas assíncronas ou threads, se a engine permitir e se os dados envolvidos forem seguros para isso;
- ou divida o trabalho em etapas pequenas distribuídas por vários frames;
- estabeleça orçamento de tempo por frame e meça no dispositivo-alvo.

Um orçamento como 2 ms por frame é apenas exemplo de projeto, não recomendação universal.

### 4.3 LOD procedural

Gere níveis diferentes de detalhe conforme distância e importância:
- longe: representação simplificada;
- média distância: estrutura intermediária;
- perto: geometria, animação e detalhes completos.

O LOD pode reduzir tanto custo de renderização quanto custo de geração e memória.

### 4.4 Cache, pooling e instancing

- Cacheie resultados reutilizáveis quando o custo de recomputação superar o custo de armazenamento.
- Reutilize objetos quando criação/destruição frequente for cara.
- Use instancing ou batching quando muitos elementos compartilham geometria/material e a plataforma suportar a técnica.
- Mantenha dados compactos em estruturas adequadas e crie objetos de cena apenas quando forem necessários.

## 5. Grandes populações de NPCs

A simulação de muitos agentes não exige que todos recebam o mesmo nível de detalhe.

### 5.1 LOD de simulação

- **Próximo:** IA, percepção, animação e colisão completas.
- **Intermediário:** decisões menos frequentes e modelos simplificados de movimento.
- **Distante:** estado agregado, população estatística ou atualização de baixa frequência, conforme as necessidades do jogo.

Não desligue a simulação de forma que produza teletransporte, inconsistência ou resultados visíveis ao jogador.

### 5.2 Movimento coletivo

- **Flocking:** regras locais compartilhadas para produzir movimento coletivo.
- **Flow fields:** campo de direção compartilhado para muitos agentes que se deslocam para destinos semelhantes, reduzindo a necessidade de calcular um caminho completo individual para cada um.
- **Atualização escalonada:** distribuir atualizações entre frames, mantendo frequência maior para agentes relevantes.

### 5.3 Representação distante

Animação, física e navegação podem ser simplificadas à distância. A escolha entre animação por textura, vértices, sprites ou outros métodos depende do pipeline gráfico e da plataforma.

## 6. Princípios de arquitetura

1. Separar a lógica de geração da apresentação/renderização.
2. Usar funções determinísticas por coordenadas quando a geração espacial independente for necessária.
3. Isolar seeds/streams por subsistema.
4. Versionar algoritmos e parâmetros para preservar compatibilidade de saves.
5. Validar conteúdo gerado antes de disponibilizá-lo ao jogo.
6. Medir custo de geração, memória e renderização separadamente.
7. Projetar geração e persistência juntas: o que é regenerável, o que muda e o que precisa ser salvo?

## 7. Pontos que exigem estudo ou experimento

- Comparação real de Perlin, Simplex e OpenSimplex nas dimensões e implementações escolhidas.
- Estratégias de streaming e persistência para mundos extensos.
- WFC em mapas grandes, tratamento de contradições e desempenho.
- Modelos ecológicos e sistemas de dependência para criaturas.
- Comparação entre flow fields, navegação individual e simulação agregada em populações grandes.

## 8. Checklist de projeto

- [ ] A seed e os parâmetros permitem reproduzir o resultado?
- [ ] A geração é independente por região quando isso é desejado?
- [ ] Mudanças do jogador são persistidas sem salvar dados regeneráveis desnecessários?
- [ ] Existem regras de coerência e validação?
- [ ] Há limites para tentativas e tratamento de falhas?
- [ ] Chunks, streaming e LOD foram planejados?
- [ ] A geração cara é incremental ou assíncrona quando apropriado?
- [ ] O custo foi medido no hardware-alvo?
- [ ] Algoritmos e formatos de save são versionados?

---
Este documento é uma base viva. Novas pesquisas devem ampliar, corrigir ou qualificar as técnicas aqui descritas, sem transformar hipóteses em fatos.
