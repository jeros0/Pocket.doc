# Estudo de caso — Rua japonesa realista após a chuva

**Tipo:** análise técnica baseada em descrição extraída de um Gizmo/jogo observado pelo usuário  
**Projeto de referência:** cena explorável em primeira pessoa, rua residencial japonesa ao entardecer/depois da chuva  
**Status da evidência:** REPORTED — descrição recebida do usuário; código-fonte e medições originais não foram auditados nesta etapa  
**Uso pretendido:** referência técnica para experimentos futuros no Pocket, especialmente THE HUMAN FREQUENCY  
**Regra:** não assumir que todos os recursos descritos são suportados em todos os dispositivos ou versões do Pocket. Reproduzir e medir antes de promover qualquer item a VERIFIED.

---

## 1. Por que este caso merece ser estudado

O usuário observou um jogo visualmente muito realista, com grande densidade de detalhes e efeitos gráficos. A experiência aparentemente rodava sem travamentos visíveis, mas exigia bastante do aparelho e parecia operar próximo do limite térmico/de desempenho do celular.

O valor deste caso não está em copiar a cena japonesa, mas em estudar a combinação de técnicas que produz realismo com recursos procedurais e estratégias de otimização. É uma referência de teto visual: interessante para descobrir até onde o Pocket pode chegar, mas não deve ser tomada como orçamento padrão para todos os jogos.

**Questão central:** quais técnicas entregam o maior ganho perceptível de realismo por unidade de custo de GPU, CPU, memória, bateria e temperatura?

## 2. Resumo da arquitetura relatada

- React + Three.js r170 em um componente principal.
- Cena 3D renderizada em WebGL2.
- Nenhum modelo 3D, textura ou imagem externa: geometria e materiais gerados proceduralmente no dispositivo.
- Mundo construído em escala aproximada de metros.
- Rua curva definida por uma função matemática `center(s)`, com lotes distribuídos dos dois lados.
- Gerador pseudoaleatório determinístico (LCG) com semente fixa, mantendo a cena reproduzível.
- Construção dividida em etapas, com tela de carregamento imediata.
- Qualidade/resolução adaptativa conforme desempenho.
- Fallback de rasterização por software em JavaScript caso WebGL2 não esteja disponível, segundo a descrição recebida.
- Controles de primeira pessoa para toque e desktop.
- Áudio ambiente iniciado em paralelo à construção visual.

**Atenção:** a combinação exata de React, Three.js, WebGL2, shaders próprios, texturas 3D, buffers de alta precisão e fallback completo em CPU precisa ser confirmada no ambiente Pocket que utilizaremos. Este documento registra a arquitetura alegada, não uma validação independente.

## 3. Geração procedural determinística

A cena é dividida em construtores especializados:

- bairro e fundo;
- lotes e quintais;
- casas;
- muros e portões;
- jardins e vegetação;
- postes, cabos e utilidades urbanas;
- carro kei;
- placas e detalhes decorativos.

As casas variam por sorteio controlado: reboco ou madeira, diferentes telhados, janelas, varandas, entradas genkan, calhas, antenas, aparelhos de ar-condicionado, medidores, bicicletas, lanternas, caixas de correio e placas com kanji.

### Técnicas que vale investigar

1. **Semente fixa:** a mesma semente reproduz a mesma rua, facilitando depuração e comparação de desempenho.
2. **Variação por lote:** pequenas variações controladas evitam repetição visual sem exigir autoria manual de cada objeto.
3. **Construtores modulares:** cada grupo de objetos pode ser ligado, desligado ou medido isoladamente.
4. **Escala coerente:** construir em unidades de mundo consistentes simplifica câmera, colisão, iluminação e distribuição.
5. **Detalhe seletivo:** concentrar geometria fina perto da câmera; simplificar elementos distantes.

## 4. Texturas procedurais em Canvas

A descrição menciona texturas desenhadas por código em Canvas para:

- veios, nós e pregos na madeira;
- reboco manchado e blocos de concreto;
- telhas;
- vidro aceso/apagado, cortinas e persianas;
- ferrugem, escorrimentos e umidade;
- casca de árvore;
- folhas e atlas de plantas;
- placas de endereço e sinalização;
- grades de ventiladores, placa do carro e gotas no vidro.

Ruído em várias escalas (value noise/fBm) simula desgaste, sujeira e umidade. As mesmas texturas podem alimentar mapas de relevo/bump quando suportados.

### Aplicação prática

- Criar poucos atlas reutilizáveis em vez de uma textura exclusiva por objeto.
- Variar UV, escala, rotação e cor para reduzir repetição.
- Preferir detalhes em textura quando a silhueta do objeto não muda.
- Reservar geometria real para contornos, telhados, cabos e elementos que alteram a silhueta.
- Medir custo de geração e tamanho de cada textura; não criar atlas enormes sem necessidade.

## 5. Vegetação e animação leve

Árvores, pinheiros, arbustos, hortênsias, vasos e grama são montados em geometria agrupada, com cores por vértice. Folhas usam quads com textura alphaTest. Um vertex shader desloca suavemente as pontas das folhas para simular brisa.

### Lições

- Instancing/batching reduz chamadas de desenho quando a implementação permite.
- AlphaTest pode ser mais previsível que transparência completa para folhas, embora ainda tenha custo de overdraw.
- Uma animação de vértice compartilhada pode ser mais barata que animar cada objeto separadamente.
- O movimento deve ser sutil: a vegetação não precisa simular física completa.

## 6. Iluminação e aparência cinematográfica

A descrição relata:

- renderização HDR em HalfFloat quando disponível;
- céu de entardecer com nuvens volumétricas por raymarching;
- ruído 3D em Data3DTexture e SDF para nuvens;
- pré-renderização do céu em atlas, reutilizado como cúpula e ambiente;
- PMREM para iluminação/reflexos em materiais PBR (MeshStandardMaterial);
- névoa exponencial;
- luz hemisférica e sol baixo;
- um único shadow map estático de 2048, renderizado uma vez;
- volume de irradiância 3D pré-calculado na CPU, com propagação aproximada da luz e oclusão;
- shader customizado que amostra o volume para simular iluminação indireta e AO.

O volume de irradiância descrito tem dimensões 64 × 32 × 324. Ele seria usado para aproximar a contribuição de céu e lâmpadas e produzir rebatimento colorido sem GI dinâmica completa.

### Interpretação técnica

O ponto mais interessante é a troca de custo contínuo por custo de pré-processamento: calcular uma representação aproximada da iluminação uma vez e reutilizá-la durante os frames. Isso pode ser útil em ambientes relativamente estáticos.

### Riscos e perguntas para validação

- Qual é o custo de CPU, memória e upload de uma textura 3D?
- O formato HalfFloat e Data3DTexture estão disponíveis no runtime real?
- O shader customizado compila em todos os aparelhos-alvo?
- A iluminação pré-calculada ocupa quanto de memória?
- Como tratar objetos dinâmicos, como carro, jogador e fontes móveis?
- O shadow map estático permanece correto se a cena ou o horário mudarem?

Não implementar esse pipeline completo antes de medir uma versão mínima.

## 7. Asfalto molhado — shader próprio

A descrição do efeito inclui:

- mapas procedurais de bacias/poças, pedriscos e rachaduras;
- água acumulada e umidade com rugosidade variável;
- Fresnel para variar o reflexo conforme o ângulo;
- reflexo planar real: cena renderizada espelhada em meia resolução e projetada no chão;
- distorção por normais e desfoque conforme a rugosidade;
- especular GGX com até 32 luzes próximas;
- reflexos alongados dos faróis;
- ondulações de gotas nas poças;
- névoa.

### O que aprender com isso

O realismo do chão molhado provavelmente vem da combinação de várias pistas visuais, não de um único efeito: contraste de rugosidade, reflexos alongados, poças localizadas, Fresnel, pequenas ondulações e iluminação colorida.

### Alternativa de menor custo para nossos projetos

Começar com:
1. material escuro com rugosidade variável;
2. manchas/poças em textura procedural;
3. Fresnel ou brilho especular aproximado;
4. reflexos falsos por textura/ambiente;
5. pequenas ondulações apenas em áreas selecionadas.

Só testar reflexo planar em meia resolução depois de medir a cena-base. Reflexo planar pode exigir uma segunda renderização da cena e elevar bastante o custo.

## 8. Pós-processamento relatado

A descrição lista:

- bloom em três escalas;
- glow aditivo em postes e faróis;
- exposição automática medida na GPU e adaptada temporalmente;
- tonemapping fílmico tipo ACES com preservação de matiz;
- vinheta;
- distorção de lente;
- aberração cromática nas bordas;
- SSAO simplificado por profundidade;
- grão animado;
- elevação dos pretos.

### Diretriz

Não empilhar todos os efeitos por padrão. Cada efeito deve ser testado isoladamente e comparado em tela de celular. Priorizar:
- exposição/tonemapping coerentes;
- bloom discreto em fontes emissivas;
- fog e contraste atmosférico;
- vinheta e grão muito leves, se realmente melhorarem a imagem.

SSAO, múltiplos passes de bloom, aberração cromática e distorção de lente devem ser opcionais e sujeitos a orçamento de desempenho.

## 9. Estratégias de performance relatadas

- Materiais e geometrias compartilhados.
- Pool de primitivas (por exemplo, cilindro compartilhado e cubo unitário escalado).
- Batching/fusão de milhares de meshes em poucos buffers por material e trecho da rua.
- Cores por vértice.
- Cabos elétricos fundidos em um buffer com catenária aproximada.
- Resolução adaptativa baseada em orçamento de pixels.
- Qualidade dinâmica a partir do tempo médio de frame.
- No modo software, renderização apenas quando necessário, com resolução menor durante movimento e maior quando parado.

### Princípios para nosso protocolo

1. Medir frame time sustentado, não apenas FPS momentâneo.
2. Observar aquecimento e consumo de bateria em sessões longas.
3. Reduzir resolução antes de destruir a qualidade dos materiais.
4. Definir níveis de qualidade com limites claros e transições suaves.
5. Fazer batching por material/compatibilidade, evitando buffers gigantes que prejudiquem atualizações.
6. Usar LOD e distância para geometria e vegetação.
7. Desativar efeitos caros em dispositivos mais fracos.
8. Manter um modo de qualidade estável; evitar oscilações constantes entre presets.

**Observação importante:** “não travou” não significa “rodou confortavelmente”. Um jogo pode manter a execução enquanto o aparelho opera com temperatura, consumo e latência elevados. O nosso critério deve incluir conforto térmico e estabilidade prolongada.

## 10. Carregamento em etapas

A tela inicial 雨上がり (“Depois da chuva”) aparece imediatamente usando HTML/CSS. A cena é construída em etapas sequenciais com intervalos curtos, relatadamente via `setTimeout(30ms)`:

1. bairro;
2. quintais;
3. casas;
4. muros;
5. jardins;
6. utilidades;
7. pipeline HDR;
8. volume de luz;
9. batching;
10. sombras.

A barra de progresso avança e a tela de carregamento só desaparece após o primeiro frame pronto (`onReady`). O áudio ambiente começa em paralelo.

### Lições

- Mostrar feedback imediato evita a sensação de tela congelada.
- Dividir tarefas longas em lotes dá oportunidade para a interface atualizar.
- A barra deve refletir etapas reais, não apenas uma animação fictícia.
- O primeiro frame utilizável deve ser o critério de conclusão.
- A estratégia precisa respeitar o ciclo de vida e as limitações do runtime; não assumir que timers ou tarefas assíncronas se comportam igual em todos os contextos.

## 11. Fallback sem WebGL2

A descrição afirma existir um rasterizador 3D em CPU/JavaScript, com projeção, clipping, z-buffer, texturas com mipmaps, interpolação bilinear, iluminação por vértice, reflexo do asfalto, fios, bloom, exposição e acabamento fílmico.

No modo software, a resolução seria reduzida durante movimento e aumentada quando parado.

**Classificação:** REPORTED, não verificado. É uma implementação complexa e potencialmente cara em CPU. Não assumir que precisamos reproduzir esse fallback. Primeiro medir quais APIs gráficas o Pocket oferece no dispositivo-alvo e decidir se um fallback 2D simplificado é suficiente.

## 12. Câmera, controles e movimento

Configuração relatada:
- primeira pessoa com altura de câmera de 1,56 m;
- metade esquerda da tela como joystick virtual;
- metade direita para olhar/rotacionar câmera;
- toque duplo ativa passeio automático seguindo a curva e desviando do carro;
- toque simples interrompe;
- desktop: WASD/setas, arrastar para olhar, Espaço para passeio e R para reiniciar;
- amortecimento exponencial;
- balanço sutil de passos e respiração da câmera;
- colisão simples com carro e limites da rua.

### Aplicação

Separar velocidade, aceleração, amortecimento, sensibilidade horizontal/vertical, FOV e altura da câmera em parâmetros independentes. Evitar movimento automático como comportamento obrigatório; oferecer controle claro e responsivo.

## 13. Áudio

Trilha ambiente em loop por player nativo do Pocket, em volume baixo, iniciada em paralelo à cena e descartada ao sair.

Para nossos jogos, testar:
- início após gesto/interação quando exigido pelo sistema;
- volume e fade-in/fade-out;
- pausa ao sair/trocar de sala;
- ausência de áudio duplicado após reiniciar;
- sincronização com eventos visuais sem bloquear o carregamento.

## 14. Plano de experimentos para THE HUMAN FREQUENCY

Usar uma sala de benchmark isolada, não as seis salas finais. O benchmark deve permitir ativar/desativar grupos de efeitos no Developer Panel.

### Fase A — base estável
- sala simples com arquitetura brutalista;
- materiais compartilhados;
- uma luz principal e iluminação ambiente;
- fog simples;
- câmera e movimentação;
- áudio ambiente;
- carregamento com progresso real.

### Fase B — realismo procedural
- textura procedural de concreto e metal;
- variação de roughness;
- emissivos controlados;
- vegetação/elementos modulares se fizer sentido;
- partículas leves;
- pequenas animações de vértice.

### Fase C — efeitos de custo elevado
Testar isoladamente e em conjunto:
- reflexo planar;
- sombras;
- bloom em múltiplas escalas;
- SSAO;
- shaders volumétricos;
- resolução dinâmica;
- efeitos de lente.

### Fase D — teste sustentado em aparelho real
Registrar:
- dispositivo e versão do sistema;
- versão/contexto do Pocket;
- resolução;
- FPS ou frame time, quando mensurável;
- aquecimento percebido/temperatura disponível;
- consumo de bateria;
- duração da sessão;
- quedas de desempenho;
- efeitos ligados no momento.

Não declarar sucesso apenas por uma execução curta. Testar também após vários minutos.

## 15. Hipóteses que queremos investigar

1. Texturas procedurais e materiais bem calibrados entregam grande parte do realismo com custo menor que geometria excessiva.
2. O reflexo planar é um dos maiores custos potenciais do exemplo, pois pode exigir renderização adicional.
3. A iluminação indireta pré-calculada pode ser uma alternativa interessante a muitas luzes dinâmicas, mas o volume 3D e o shader precisam ser medidos.
4. Batching e compartilhamento de materiais são essenciais em cenas com muitos objetos repetidos.
5. Resolução dinâmica pode preservar a fluidez, mas deve ter limites para evitar imagem excessivamente borrada.
6. Carregamento em etapas melhora a percepção de resposta, mas não reduz necessariamente o custo total de construção.
7. O aparelho pode não travar e ainda assim sofrer com calor, bateria e frame time irregular.

Essas hipóteses não são resultados medidos.

## 16. Checklist de reprodução

- [ ] Confirmar runtime e versão do Three.js.
- [ ] Confirmar WebGL e versão/contexto disponível.
- [ ] Renderizar geometria básica e medir estabilidade.
- [ ] Testar Canvas procedural e atlas.
- [ ] Testar materiais padrão e emissivos.
- [ ] Testar transparência/alphaTest.
- [ ] Testar fog.
- [ ] Testar shader customizado simples.
- [ ] Testar textura 3D/HalfFloat apenas se suportados.
- [ ] Medir custo de uma sombra estática.
- [ ] Medir reflexo planar em resolução reduzida.
- [ ] Medir batching/instancing.
- [ ] Testar resolução adaptativa.
- [ ] Testar carregamento em etapas.
- [ ] Fazer sessão prolongada em aparelho real.
- [ ] Registrar cada resultado na futura matriz de compatibilidade e performance.

## 17. Registro de evidência

| Item | Estado inicial | Observação |
|---|---|---|
| React + Three.js r170 | REPORTED | Consta na descrição extraída; não auditado. |
| WebGL2 | REPORTED | Consta na descrição extraída; precisa ser testado no Pocket atual. |
| Geração procedural sem assets externos | REPORTED | Descrição detalha geração local de geometria e texturas. |
| Texturas Canvas e ruído fBm | REPORTED | Técnica plausível; custo e APIs a validar. |
| Data3DTexture / HalfFloat / PMREM | UNKNOWN | Não assumir suporte universal. |
| Volume de irradiância 3D | REPORTED | Algoritmo e dimensões relatados; não reproduzidos. |
| Reflexo planar | REPORTED | Custo adicional provável; medir. |
| Pós-processamento múltiplo | REPORTED | Cada passe precisa de teste independente. |
| Batching e resolução adaptativa | REPORTED | Estratégias descritas; métricas não fornecidas. |
| Rasterizador CPU completo | REPORTED | Implementação alegada; não verificada. |
| Controles e áudio | REPORTED | Comportamento descrito pelo usuário; sem teste independente. |
| Desempenho sem travamentos | REPORTED | Observação visual do usuário; sem FPS, frame time, temperatura ou duração medidos. |

## 18. Princípio de decisão

Este caso deve ser tratado como **referência de exploração do limite**, não como padrão mínimo de qualidade.

Para THE HUMAN FREQUENCY, a meta é obter a maior percepção de profundidade, materialidade e atmosfera com custo controlado. Preferir uma cena menor, consistente e estável a um cenário gigantesco que mantenha o celular constantemente no limite.

**Regra operacional:** estudar a técnica, implementar uma versão mínima, medir no Pocket real, comparar custo/benefício e só então decidir se entra no projeto.
