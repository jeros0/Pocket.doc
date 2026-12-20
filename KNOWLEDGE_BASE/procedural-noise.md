# Módulo 2 — Ruído procedural, fBm, Domain Warping e Voronoi

**Status:** base teórica organizada; benchmarks e protótipos ainda não executados.  
**Escopo:** fundamentos reutilizáveis em terrenos, materiais, biomas, cidades e simulações.

## 1. Por que usar ruído procedural?

Números aleatórios independentes (*white noise*) não possuem coerência espacial. Se cada vértice de um terreno receber uma altura sorteada isoladamente, pontos vizinhos podem variar abruptamente. Um campo procedural coerente permite avaliar uma função determinística em coordenadas: `n = N(p, seed)`. O valor é reproduzível quando algoritmo, seed, parâmetros e convenções numéricas permanecem iguais.

Nem todo ruído é contínuo ou diferenciável. Perlin e Simplex são exemplos de ruído de gradiente com continuidade adequada para muitas aplicações gráficas; hashes aleatórios, value noise e cellular noise têm propriedades diferentes. Escolha conforme o uso: deslocamento geométrico, máscara, textura, derivadas, animação ou classificação espacial.

**DOCUMENTED:** a literatura de computação gráfica descreve ruído como sinal pseudoaleatório espacialmente coerente e com banda de frequências controlada, útil para evitar o comportamento de alta frequência do ruído branco. [S1]

## 2. Value Noise e Gradient Noise

### Value Noise
1. Divida o espaço em células regulares.
2. Gere um valor pseudoaleatório determinístico nos vértices.
3. Interpole os valores próximos com uma curva de suavização.
4. Avalie a função em qualquer posição.

### Gradient Noise
1. Associe um gradiente pseudoaleatório a cada vértice.
2. Calcule o vetor deslocamento até os cantos relevantes.
3. Faça o produto escalar entre gradiente e deslocamento.
4. Interpole as contribuições com uma função de suavização.

**DOCUMENTED:** Stefan Gustavson explica a construção do Perlin clássico e do Simplex, incluindo gradientes pseudoaleatórios, interpolação e diferenças estruturais. [S2]

Value Noise costuma ser mais simples; Gradient Noise oferece características úteis para deslocamento e shading. O custo depende da implementação e dimensão.

## 3. Simplex Noise

### Problema e funcionamento
O Perlin clássico usa uma grade cartesiana e, em dimensões maiores, considera muitos cantos da célula. Simplex Noise foi projetado para reduzir limitações do ruído clássico usando uma tesselação em simplices (triângulos em 2D, tetraedros em 3D e equivalentes em dimensões superiores).

1. Transforme a coordenada para a grade simplex.
2. Determine em qual simplex a amostra está.
3. Encontre os vértices que contribuem.
4. Calcule a contribuição dos gradientes dentro de seu raio de influência.
5. Some e normalize as contribuições.

**DOCUMENTED:** Gustavson explica que a estrutura simplex pode reduzir o número de contribuições e escalar melhor para dimensões superiores do que o Perlin clássico. O texto também alerta que código didático não é necessariamente otimizado. [S2]

### Cuidado com “eficiente até 5D”
A análise de Gustavson aponta que uma estratégia baseada em tabela para ordenar coordenadas é prática até cinco dimensões, mas se torna inconveniente em seis ou mais. Isso não significa que Simplex seja sempre rápido até 5D, nem inutilizável acima disso. Implementação, ordenação, hash, compilador, CPU/GPU e número de amostras alteram o resultado.

**Limitações:** pode ter características visuais diferentes do Perlin; não é substituto pixel a pixel. Compare artefatos, derivadas, custo e licença da implementação escolhida.

## 4. fBm — Fractional Brownian Motion

### Problema
Uma única escala de ruído pode parecer simples demais. Terrenos e materiais apresentam estruturas em múltiplas escalas: grandes massas, colinas, irregularidades médias e detalhes finos.

### Funcionamento
fBm soma cópias do mesmo campo em frequências crescentes e amplitudes decrescentes:

`fBm(p) = Σ aᵢ N(fᵢ p)`

`fᵢ = f₀ × lacunarityⁱ`  
`aᵢ = a₀ × gainⁱ`

- **N:** número de oitavas.
- **Lacunarity (λ):** multiplicador de frequência.
- **Gain/persistence (g):** multiplicador de amplitude.
- **f₀/a₀:** frequência e amplitude iniciais.

```
fbm(p, octaves, lacunarity, gain):
    value = 0
    amplitude = 1
    frequency = 1
    for i in 0 .. octaves-1:
        value += amplitude * noise(p * frequency)
        frequency *= lacunarity
        amplitude *= gain
    return value
```

**DOCUMENTED:** GPU Gems 3 descreve a composição de oitavas em geração de terrenos volumétricos, variando frequência e amplitude e discutindo repetição, precisão e custo de amostragem. [S3]

### Custo e parâmetros
Se uma avaliação do ruído-base custa C e cada oitava executa uma avaliação, `C_fBm ≈ N × C`. É uma estimativa de operações, não previsão de milissegundos. Cache, vetorização, shader, dimensão e memória alteram o custo.

- Mais oitavas: mais frequências e detalhe, com custo maior.
- Lacunarity maior: frequências se afastam mais rapidamente.
- Gain maior: oitavas altas mantêm mais influência.
- Gain menor: detalhes finos perdem amplitude mais rapidamente.

`lacunarity ≈ 2` e `gain ≈ 0.5` são escolhas comuns, não leis naturais. A soma bruta não tem necessariamente intervalo fixo [-1, 1]. Se a aplicação exigir escala previsível, normalize pela soma das amplitudes e considere a distribuição do ruído-base.

### Variantes
- **Ridged:** transformação como `1 - abs(noise)`, enfatiza cristas.
- **Billow:** usa valor absoluto para criar formas arredondadas.
- **Turbulence:** combina valores absolutos de ruído em múltiplas escalas.

Essas transformações são famílias de design, não modelos físicos de erosão.

## 5. Frequência, resolução e aliasing

O detalhe procedural precisa ser compatível com a resolução em que será amostrado. Malha, textura ou tela não representam arbitrariamente altas frequências sem aliasing.

**DOCUMENTED:** materiais de computação gráfica explicam que frequências acima do limite de amostragem podem aparecer como padrões falsos. GPU Gems discute escolha de oitavas, reutilização de texturas e precisão em escalas extremas. [S1][S3]

Aplicação:
- Não inclua automaticamente todas as oitavas em todos os níveis de LOD.
- Relacione frequência espacial ao espaçamento entre vértices ou texels.
- Considere filtragem, mipmaps, derivadas e projeção na tela.
- Em terreno distante, remova ou filtre detalhes não representáveis de modo estável.

**INFERENCE:** parar quando a frequência exceder Nyquist é boa orientação, mas a implementação precisa considerar a taxa de amostragem efetiva no domínio e na projeção; não basta olhar a contagem de vértices.

## 6. Domain Warping

### Problema
Mesmo com muitas oitavas, ruído isotrópico pode produzir formas uniformes ou repetitivas. Domain warping altera as coordenadas antes de avaliar o campo principal.

`W(p) = N(p + k × G(p))`

- `p`: coordenada original;
- `G(p)`: campo de deslocamento, frequentemente vetorial;
- `k`: intensidade do deslocamento;
- `N`: campo avaliado na coordenada deformada.

```
warp = vec3(
    noise(p + offsetA),
    noise(p + offsetB),
    noise(p + offsetC)
)
warpedPosition = p + warp * warpStrength
result = fbm(warpedPosition)
```

Pode produzir formas orgânicas, veios, dobras, cavernas e padrões menos regulares. Não é erosão física. Warp excessivo comprime, estica ou dobra estruturas. Campos vetoriais e camadas encadeadas aumentam o custo.

**DOCUMENTED:** GPU Gems 3 mostra o deslocamento das coordenadas do terreno por ruído antes das avaliações em múltiplas oitavas, produzindo formas mais orgânicas. [S3]

Se cada campo de warp usa M avaliações e o campo final usa N oitavas, custo aproximado: `(M + N) × C_noise`. Para warps encadeados, some todas as avaliações. Três fBm de cinco oitavas podem significar quinze avaliações-base se cada fBm for escalar e não houver compartilhamento. Vetores com canais independentes podem custar mais.

## 7. Voronoi e Worley / Cellular Noise

### Relação
Um diagrama de Voronoi particiona o espaço em regiões associadas ao ponto-semente mais próximo. Worley Noise usa distâncias a pontos característicos (*feature points*) para produzir uma função celular útil em texturização. Os conceitos se relacionam, mas não são sinônimos perfeitos em toda implementação.

### Funcionamento típico
1. Divida o espaço em células de busca.
2. Gere pontos-semente deterministicamente em cada célula.
3. Para uma posição, encontre pontos candidatos nas células relevantes.
4. Calcule distâncias e ordene os vizinhos.

- **F1:** distância ao ponto mais próximo.
- **F2:** distância ao segundo ponto mais próximo.
- **F2 − F1:** frequentemente realça fronteiras.
- Combinações de F1, F2, F3 etc. criam padrões distintos.

**DOCUMENTED:** Steven Worley apresentou a função celular como base complementar ao ruído de Perlin, capaz de produzir texturas de pedra, pele orgânica, gelo, rocha e crateras sem pré-calcular ou armazenar uma tabela de textura. [S4]

### Custo e vizinhança
Em 2D, uma implementação comum examina a célula atual e vizinhas (por exemplo, janela 3×3) quando a distribuição dos pontos e as condições geométricas permitem limitar a busca dessa forma. Uma janela fixa tem número constante de candidatos.

**Correção importante:** 3×3 não causa necessariamente artefatos nas bordas. Uma busca insuficiente pode perder o ponto mais próximo e criar descontinuidades, mas a vizinhança necessária depende da distribuição, jitter, métrica e garantia geométrica. Em 3D, uma janela correspondente pode ser 3×3×3, mas também precisa ser justificada.

### Aplicações
- Texturas de pedra, gelo, células e rachaduras.
- Máscaras de regiões e biomas.
- Distritos e áreas de influência em cidades.
- Distribuição de pontos de interesse.
- Padrões de fragmentação.

**HYPOTHESIS — Procedural City Engine:** usar sementes Voronoi para sugerir distritos e áreas de influência. A malha viária ainda precisa de regras próprias de conectividade, hierarquia e acessibilidade; Voronoi isolado não cria uma cidade funcional.

## 8. Comparação rápida

| Técnica | Melhor papel | Limitação principal |
|---|---|---|
| Value Noise | Variação contínua simples | Pode parecer suave ou regular |
| Perlin / Gradient Noise | Terreno, deslocamento e máscaras | Estrutura de grade e custo por dimensão |
| Simplex | Ruído gradiente em várias dimensões | Implementação e custo variam |
| fBm | Detalhe em múltiplas escalas | Custo cresce com oitavas |
| Domain Warping | Deformar padrões e quebrar regularidade | Avaliações extras; pode distorcer demais |
| Voronoi / Worley | Células, regiões e distâncias | Busca de vizinhos e aparência celular |

Ruído fornece variação; regras, máscaras, dados ambientais e validação determinam o que é permitido.

## 9. Experimentos propostos (ainda não executados)

### A — Value Noise versus Gradient Noise
Gere mapas 2D com mesma seed e resolução. Compare continuidade, aparência, derivadas e custo. Visualize gradientes para identificar mudanças bruscas.

### B — Perlin versus Simplex
Compare 2D, 3D e 4D na mesma linguagem, compilador, otimizações e hardware. Registre tempo por milhão de amostras, variância, qualidade visual e memória. Não conclua a partir de uma única implementação.

### C — fBm
Varie oitavas de 1 a 8, gain e lacunarity em faixas controladas. Registre tempo, distribuição dos valores, espectro visual e qualidade do terreno. Compare soma bruta e normalizada.

### D — Filtragem de oitavas
Renderize o mesmo terreno em diferentes distâncias e resoluções. Compare todas as oitavas com remoção/filtragem das frequências não representáveis. Meça aliasing, popping e custo.

### E — Domain Warping
Compare warp desligado, um campo e dois campos encadeados. Varie frequência e amplitude independentemente. Registre custo e legibilidade das formas.

### F — Voronoi para distritos
Gere pontos por hash determinístico. Calcule F1 e F2−F1. Compare busca 3×3 com uma busca de referência mais ampla. Procure erros nas fronteiras. Converta regiões em distritos e valide conectividade viária separadamente.

### G — Determinismo entre dispositivos
Gere a mesma região em duas arquiteturas. Compare primeiro inteiros de hash e seleção de células; depois valores em ponto flutuante com tolerância definida. Igualdade bit a bit exige investigar aritmética, ordem de operações e diferenças de compilador/GPU.

## 10. Relações com os próximos módulos

- **Terrenos e voxels:** ruído 3D, campos escalares, domain warping e polygonization.
- **Biomas/ecossistemas:** campos de temperatura, umidade, altitude e máscaras.
- **Cidades:** Voronoi para regiões candidatas, combinado com grafos viários e restrições urbanísticas.
- **Performance:** filtragem de oitavas, cache, amostragem em GPU e LOD procedural.
- **Coerência:** ruído fornece variação; regras e validação determinam o que é permitido.

## 11. Referências

[S1] GPU Gems 3, Chapter 1, *Generating Complex Procedural Terrains Using the GPU*. Ruído coerente, oitavas, domain warping, precisão e amostragem. https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu

[S2] Stefan Gustavson, *Simplex Noise Demystified* (2005). Perlin clássico e Simplex, dimensões e implementação. https://www.itn.liu.se/~stegu/simplexnoise/simplexnoise.pdf

[S3] GPU Gems 3, Chapter 1, *Generating Complex Procedural Terrains Using the GPU*. https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu

[S4] Steven Worley, *A Cellular Texture Basis Function*, SIGGRAPH 1996, DOI: 10.1145/237170.237267. https://doi.org/10.1145/237170.237267

[S5] Stefan Gustavson e Ian McEwan, *Tiling Simplex Noise and Flow Noise in Two and Three Dimensions*, Journal of Computer Graphics Techniques. https://www.jcgt.org/published/0011/01/02/

[S6] Inigo Quilez, *fBm*. Referência prática de síntese procedural. https://iquilezles.org/articles/fbm/

[S7] XVII SBGames (2018), *Real-Time Massive Terrain Generation using Procedural Erosion on the GPU*. https://www.sbgames.org/sbgames2018/files/papers/ComputacaoShort/188264.pdf

---
**Estado:** teoria organizada e fontes iniciais adicionadas. Nenhum benchmark ou protótipo foi executado; resultados devem ser registrados somente após medição.
