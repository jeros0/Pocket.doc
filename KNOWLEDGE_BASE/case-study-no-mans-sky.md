# Case Study — No Man's Sky: Continuous World Generation

**Status:** estudo de caso em construção.  
**Escopo:** arquitetura divulgada por Hello Games em palestras da GDC 2017. Não extrapolar detalhes não apresentados como se fossem fatos internos do jogo.

## 1. Por que este caso importa

No Man's Sky é um estudo relevante porque precisa transformar um universo procedural muito extenso em ambientes que o jogador pode explorar continuamente, inclusive aproximando-se de uma superfície planetária e interagindo com ela. O desafio não é apenas gerar terreno: é converter dados procedurais em geometria, colisão, navegação, materiais, objetos e conteúdo jogável sem exigir que o planeta inteiro esteja materializado de uma só vez.

**REPORTED:** a descrição oficial da palestra de Innes McKendrick apresenta um pipeline que parte de geração de mundo baseada em voxels, passa por polygonization e texturização e chega à população e simulação do terreno. [S1]

## 2. Fontes principais e qualidade da evidência

- **[S1] Primária — GDC Vault:** Innes McKendrick, *Continuous World Generation in 'No Man's Sky'*, GDC 2017. A descrição oficial identifica o tema e o pipeline geral.  
  https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-No
- **[S2] Primária — GDC Vault:** Sean Murray, *Building Worlds Using Math(s)*, GDC 2017. A palestra aborda geração matemática de terrenos realistas e alienígenas e os desafios de criar e testar um ambiente quase infinito com uma equipe pequena.  
  https://www.gdcvault.com/play/1024514/Building-Worlds-Using
- **[S3] Registro/transcrição secundária da palestra:** notas com trechos temporizados da apresentação de McKendrick. Úteis para localizar detalhes técnicos, mas devem ser conferidas no vídeo original antes de serem tratadas como especificação definitiva.  
  https://lilys.ai/ko/notes/860184
- **[S4] Cobertura técnica secundária:** Game Developer, *Video: How continuous world generation works in No Man's Sky* (9 Aug 2017). Resume o escopo da apresentação e confirma a sequência geral do pipeline.  
  https://www.gamedeveloper.com/programming/video-how-continuous-world-generation-works-in-i-no-man-s-sky-i-
- **[S5] Análise técnica secundária:** Isaac Karth, *Continuous World Generation in No Man's Sky*. Destaca a ideia de ferramentas procedurais como instrumentos para ampliar o trabalho artístico, não necessariamente substituí-lo, e a importância de avaliação automatizada do gerador.  
  https://procedural-generation.isaackarth.com/2017/03/20/continuous-world-generation-in-no-mans-sky-gdc.html

**Cuidado editorial:** a página oficial da GDC sustenta o escopo da palestra; detalhes numéricos e decisões específicas abaixo vêm de trechos da transcrição secundária [S3], não de uma especificação técnica publicada. Manter essa distinção.

## 3. Pipeline divulgado

### 3.1 Visão geral

**REPORTED:** a apresentação descreve estas etapas para transformar uma região em conteúdo jogável:

1. Preencher dados voxel da região a partir de funções de ruído.
2. Polygonizar os dados e produzir uma malha de vértices.
3. Projetar/ajustar a geometria para a forma esférica do planeta (*spherify*).
4. Construir a malha de física.
5. Construir uma representação de navegação para criaturas.
6. Distribuir plantas, criaturas, construções e elementos de gameplay.

Fonte: transcrição da palestra, aproximadamente 27:31–28:41 [S3]; visão geral confirmada pela descrição oficial [S1].

**INFERENCE:** a geração procedural é tratada como uma cadeia de produção de ativos de runtime, não como uma função isolada que simplesmente devolve alturas. Cada etapa cria dados consumidos por sistemas posteriores.

### 3.2 Geração em diferentes momentos

**REPORTED:** a apresentação distingue conteúdo que pode ser preparado no carregamento — por exemplo, certas texturas procedurais e dados de vértices para modelos — do terreno em escala planetária, que é gerado continuamente enquanto o jogador se desloca. O palestrante descreve essa geração ocorrendo em segundo plano junto com tarefas como streaming de texturas. [S3, aproximadamente 27:31–28:10]

**INFERENCE:** uma arquitetura de mundo extenso deve decidir explicitamente *quando* cada dado é criado:
- offline, durante o desenvolvimento;
- no carregamento de uma área;
- durante a exploração, sob demanda.

A escolha é um trade-off entre tempo de build, tempo de carregamento, memória, custo de CPU e risco de interrupções perceptíveis.

**Não inferir:** a transcrição menciona trabalho em segundo plano, mas isso não basta para afirmar uma arquitetura específica de threads, prioridades, filas ou orçamento fixo por frame.

## 4. Representação planetária e regiões

### 4.1 Esfera e cubo

**REPORTED:** a apresentação explica que a superfície esférica é mapeada para uma representação baseada em faces de cubo para armazenar e organizar dados em uma estrutura mais regular. O palestrante observa que os dados são simulados na representação esférica e mapeados para uma estrutura cúbica para armazenamento. [S3, aproximadamente 17:27–18:03]

**INFERENCE:** esta é uma solução de compromisso entre a geometria do domínio (planeta esférico) e estruturas de dados regulares, mais convenientes para indexação, armazenamento e processamento local.

Questões a estudar em implementações próprias:
- continuidade nas bordas entre faces;
- distorção da distribuição espacial;
- conversão entre coordenadas esféricas e coordenadas de face;
- vizinhança entre regiões em faces diferentes;
- consistência de normais, UVs e densidade de amostragem.

### 4.2 Regiões voxel e bordas

**REPORTED:** na palestra, McKendrick descreve regiões de aproximadamente 32 × 32 × 32 metros e dados extras ao redor da região para permitir polygonization sem falhas nas bordas. A área efetivamente processada é maior que a região nominal, com sobreposição para reduzir problemas de costura entre malhas. [S3, aproximadamente 22:08–22:51]

**INFERENCE:** a margem (*halo/ghost border*) é um padrão geral importante em geração por chunks: uma região precisa conhecer amostras vizinhas para calcular superfícies, normais, filtros ou simulações na fronteira sem produzir seams.

Os valores citados são específicos da apresentação e não devem ser tratados como configuração recomendada para outros jogos.

### 4.3 Memória voxel

**REPORTED:** a transcrição descreve dados de densidade e mistura de materiais por voxel e comenta que esses dados permaneciam em memória para permitir edições de terreno e consultas rápidas. O palestrante também discute o custo de memória e a possibilidade de descartar ou comprimir dados, observando limitações da compressão quando os voxels armazenam densidades e misturas, e não apenas estados binários. [S3, aproximadamente 22:40–23:27]

**Lição reutilizável:** o formato de dados deve ser escolhido em função das operações necessárias. Um voxel binário, um campo escalar de densidade e um voxel com múltiplos pesos de material têm custos e possibilidades de compressão diferentes.

## 5. LOD planetário

**REPORTED:** a transcrição descreve uma estrutura hierárquica de regiões e representações de baixa resolução para partes distantes do planeta. Também menciona uma representação planetária extremamente barata, com poucas camadas de voxels, usada para manter planetas visíveis à distância, enquanto regiões mais detalhadas são criadas conforme a aproximação do jogador. [S3, aproximadamente 26:15–27:17]

**INFERENCE:** o caso ilustra LOD aplicado não apenas à malha renderizada, mas à própria representação dos dados do mundo. Um planeta distante não precisa manter o mesmo nível de dados voxel, física, navegação e população de um local explorado de perto.

## 6. Polygonization: uma técnica não serviu para tudo

### 6.1 Marching Cubes e Dual Contouring

**REPORTED:** McKendrick relata que a equipe começou com Marching Cubes e depois migrou para Dual Contouring para obter melhor preservação de cantos e formas mais nítidas em determinadas geometrias. A palestra explica que Marching Cubes pode perder informação de cantos porque posiciona vértices segundo arestas das células, enquanto Dual Contouring pode preservar melhor características de canto. [S3, aproximadamente 39:59–40:43]

**INFERENCE:** a escolha de polygonizer deve considerar a forma que se deseja preservar, o custo de construção da malha, a qualidade topológica e as necessidades de edição. Não existe um método universalmente superior.

### 6.2 Polygonizers diferentes para tarefas diferentes

**REPORTED:** a palestra descreve mais de uma representação/polygonizer: um para terreno principal, outro mais simples e denso em vértices para indicadores de recursos em LOD próximo, e um polygonizer plano para a superfície da água. [S3, aproximadamente 40:43–42:11]

**Lição reutilizável:** diferentes sistemas visuais podem consumir representações distintas derivadas do mesmo campo procedural. Não force uma única malha a atender terreno, colisão, indicadores, água e navegação se isso encarecer ou limitar cada sistema.

## 7. Materiais e normais

**REPORTED:** a apresentação descreve a retenção de uma normal suave e uma normal de face, usadas para finalidades visuais diferentes: uma para texturização e outra para iluminação. Também descreve armazenar dois materiais e um valor de mistura por vértice, em vez de uma lista arbitrariamente grande de materiais, por razões de desempenho. [S3, aproximadamente 42:21–43:42]

**INFERENCE:** reduzir a quantidade de atributos por vértice é um trade-off entre fidelidade de mistura e largura de banda/memória. Uma representação compacta pode ser suficiente quando a perda visual é pouco perceptível.

A palestra também descreve projeção triplanar para texturizar a superfície planetária sem depender de UVs convencionais em cada trecho [S3, aproximadamente 43:42–44:00].

## 8. Princípios de arquitetura extraídos

Os pontos abaixo são generalizações derivadas do caso, não afirmações de que todo jogo deva copiar a implementação de No Man's Sky:

1. **Pipeline em estágios:** separe campo procedural, geometria, física, navegação e população.
2. **Representação por distância:** use dados mais baratos para regiões distantes e detalhe progressivo perto do jogador.
3. **Halo entre chunks:** inclua amostras vizinhas suficientes para evitar descontinuidades nas bordas.
4. **Múltiplas representações:** permita que renderização, colisão, navegação e gameplay usem derivados diferentes.
5. **Orçamento de memória explícito:** densidade, materiais, normais e dados de edição competem pelo mesmo orçamento.
6. **Geração híbrida no tempo:** pré-compute o que for barato de preparar antes e gere sob demanda o que não cabe em armazenamento ou carregamento inicial.
7. **Ferramentas para artistas:** geração procedural pode ampliar a capacidade de autoria e exploração visual, em vez de substituir direção artística [S5].

## 9. O que ainda NÃO está comprovado neste estudo

- O algoritmo exato de ruído usado em cada etapa e todos os seus parâmetros.
- A arquitetura exata de threads, filas e prioridades do streaming.
- Um orçamento fixo de milissegundos por frame.
- Que todo conteúdo do mundo seja regenerado exclusivamente a partir de seed e coordenadas.
- Que o jogo salve apenas alterações do jogador, sem outros dados persistentes.
- O funcionamento completo do sistema automatizado de smoke tests e métricas citado em notas preliminares; requer localização e conferência do trecho original da palestra de Sean Murray.
- Detalhes completos do sistema de criaturas, ecossistema e seleção de candidatos.

Esses itens permanecem **UNKNOWN** ou **HYPOTHESIS** até que uma fonte primária os sustente.

## 10. Experimentos didáticos derivados

### Experimento A — Campo voxel em chunks com halo
1. Gere um campo escalar 3D determinístico.
2. Divida o espaço em chunks.
3. Inclua uma camada de amostras vizinhas em cada chunk.
4. Polygonize chunks adjacentes.
5. Compare as bordas com e sem halo e registre seams, custo e memória.

### Experimento B — Comparação de polygonizers
1. Gere o mesmo campo com superfícies suaves e cantos pronunciados.
2. Construa malhas com Marching Cubes e Dual Contouring.
3. Compare erro geométrico, preservação de cantos, quantidade de vértices, tempo de geração e robustez topológica.
4. Não conclua que um método vence em todos os cenários a partir de um único campo.

### Experimento C — LOD de dados, não apenas de malha
1. Crie uma região em alta resolução.
2. Gere versões progressivamente mais baratas.
3. Meça CPU, memória, tempo de construção e custo de renderização.
4. Faça transições entre níveis e procure popping, mudança de silhueta e inconsistência de colisão.

### Experimento D — Pipeline de geração
Meça separadamente:
- preenchimento do campo;
- polygonization;
- construção de colisão;
- construção de navegação;
- distribuição de objetos;
- upload/integração com a GPU.

O objetivo é descobrir o gargalo real, em vez de tratar “geração procedural” como um único custo.

## 11. Relação com outros módulos

- Módulo de noise: funções de ruído e composição de campos.
- Módulo de voxels e superfícies: Marching Cubes, Dual Contouring, campos de distância e malhas.
- Módulo de streaming: chunks, halos, hierarquias, carregamento assíncrono e cancelamento de trabalho obsoleto.
- Módulo de renderização: LOD, materiais, normais, triplanar e representação distante.
- Módulo de coerência: regras de população, validação de criaturas e distribuição ecológica.

---

## Referências

[S1] GDC Vault — Innes McKendrick, *Continuous World Generation in 'No Man's Sky'*, GDC 2017. https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-No

[S2] GDC Vault — Sean Murray, *Building Worlds Using Math(s)*, GDC 2017. https://www.gdcvault.com/play/1024514/Building-Worlds-Using

[S3] Transcrição secundária com marcações de tempo da palestra *Continuous World Generation in No Man's Sky*. Usar como índice de estudo e confirmar detalhes no vídeo original. https://lilys.ai/ko/notes/860184

[S4] Game Developer — *Video: How continuous world generation works in No Man's Sky*, 9 August 2017. https://www.gamedeveloper.com/programming/video-how-continuous-world-generation-works-in-i-no-man-s-sky-i-

[S5] Isaac Karth — *Continuous World Generation in No Man's Sky*. https://procedural-generation.isaackarth.com/2017/03/20/continuous-world-generation-in-no-mans-sky-gdc.html
