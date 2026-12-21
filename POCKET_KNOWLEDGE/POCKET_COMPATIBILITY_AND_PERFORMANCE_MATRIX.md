# Pocket Compatibility & Performance Matrix

**Status:** DRAFT — matriz de testes a preencher  
**Escopo:** validar recursos gráficos, runtime, interação, áudio, armazenamento e desempenho no Pocket real.  
**Projeto-piloto:** THE HUMAN FREQUENCY — sala benchmark isolada.  
**Referência de estudo:** [Estudo de caso — Rua japonesa realista após a chuva](POCKET_REALISM_CASE_STUDY_JAPANESE_STREET.md).  
**Última revisão:** 2026-12-21

> **Regra fundamental:** nenhuma técnica descrita por outro criador, artigo ou resposta gerada será marcada como VERIFIED sem teste reproduzível no contexto Pocket que estamos usando. O objetivo desta matriz é separar capacidade real, custo, limitações e alternativas.

---

## 1. Estados de evidência

| Estado | Quando usar |
|---|---|
| **VERIFIED** | Testado diretamente e reproduzido no Pocket, com dispositivo/contexto e resultado registrados. |
| **REPORTED** | Consta em relato ou fonte externa, ainda sem reprodução nossa. |
| **DOCUMENTED** | Descrito em documentação de referência; não prova suporte no nosso runtime. |
| **HYPOTHESIS** | Possibilidade ou explicação que precisa de experimento. |
| **UNKNOWN** | Ainda não testado ou sem resultado suficiente. |
| **UNSUPPORTED** | Teste controlado confirmou indisponibilidade naquele contexto. |
| **WORKAROUND** | Alternativa testada que contorna uma limitação. |

Um teste falho não basta para declarar uma API universalmente UNSUPPORTED. Registrar exatamente o contexto: app ou viewer web, aparelho, versão, permissões, código mínimo e mensagem de erro.

## 2. Identificação obrigatória de cada rodada

Preencher antes de testar:

| Campo | Valor |
|---|---|
| Data/hora | PENDENTE |
| Dispositivo e modelo | PENDENTE |
| Sistema operacional/versão | PENDENTE |
| Pocket: app ou viewer web | PENDENTE |
| Versão/build do Pocket, se visível | PENDENTE |
| Gizmo e revisão testada | PENDENTE |
| Orientação e resolução observada | PENDENTE |
| Temperatura/estado inicial do aparelho | PENDENTE |
| Duração da sessão | PENDENTE |

Não comparar resultados de ambientes diferentes como se fossem equivalentes.

## 3. Matriz de compatibilidade

Todos os itens começam como **UNKNOWN**, salvo quando há apenas um relato externo explicitamente indicado. Nenhum item abaixo está confirmado por teste próprio nesta matriz.

### A. Runtime, estrutura e layout

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| React/runtime base | REPORTED | Executar tela mínima com estado e interação | Renderização e atualização estáveis |
| JavaScript moderno | UNKNOWN | Testar sintaxe/recursos necessários em componente isolado | Sem erro de parsing/runtime |
| Imports e dependências | UNKNOWN | Importar somente uma dependência pequena conhecida | Import funciona sem bloqueio/rebuild inesperado |
| DOM/CSS | REPORTED | Layout simples com flex/grid e tipografia | Sem overflow ou elementos fora da viewport |
| Canvas 2D | REPORTED | Desenhar formas, gradiente e textura pequena | Canvas renderiza e redimensiona corretamente |
| Resize/viewport | UNKNOWN | Alterar orientação e dimensão disponível | Canvas/HUD acompanha o espaço real |
| Safe areas | UNKNOWN | Verificar controles junto às bordas | Nenhum controle fica inacessível ou coberto |
| Timers e tarefas em etapas | REPORTED | Carregamento dividido em pequenas etapas | Interface continua respondendo e progresso reflete trabalho real |

### B. Renderização 3D e GPU

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| WebGL context | REPORTED | Criar contexto e desenhar triângulo | Contexto criado e frame visível |
| WebGL 1 | UNKNOWN | Consultar contexto efetivamente obtido | Versão registrada |
| WebGL 2 | REPORTED | Solicitar WebGL2 e consultar capacidades | Contexto criado e capacidades registradas |
| Three.js | REPORTED | Renderizar cubo e câmera com versão identificada | Cena renderiza sem erro |
| Revisão específica do Three.js | UNKNOWN | Registrar `THREE.REVISION` em runtime | Revisão observada, não presumida |
| BufferGeometry | UNKNOWN | Criar geometria simples própria | Geometria aparece corretamente |
| Instancing | UNKNOWN | Desenhar grupo de objetos instanciados | Resultado visual correto e custo medido |
| Batching/merge geometry | REPORTED | Comparar objetos separados com geometria fundida | Menos draw calls sem regressão visual |
| Shader customizado | REPORTED | Shader mínimo de cor/UV | Compila e renderiza no dispositivo |
| onBeforeCompile/material patch | UNKNOWN | Modificar shader de material padrão de forma mínima | Compila e mantém material funcional |
| Textura 2D | UNKNOWN | Carregar/criar textura pequena | UV e amostragem corretas |
| DataTexture | UNKNOWN | Criar textura pequena gerada por dados | Formato e upload funcionam |
| Data3DTexture | REPORTED | Teste mínimo com volume pequeno | Suporte real e custo de memória registrados |
| HalfFloat render target | REPORTED | Criar target pequeno e validar leitura/saída | Formato suportado ou fallback identificado |
| Limite de textura | UNKNOWN | Consultar limite real e testar dimensões seguras | Limite documentado no resultado |
| Precisão de shader | UNKNOWN | Consultar precisão disponível e executar shader mínimo | Precisão suficiente sem artefatos |

### C. Materiais, iluminação e atmosfera

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| Material padrão/PBR-like | REPORTED | Esfera com roughness/metalness distintos | Diferença visual consistente |
| Emissive | REPORTED | Objeto emissivo em fundo escuro | Emissão visível e previsível |
| Normal/bump map | UNKNOWN | Superfície com mapa pequeno | Relevo visual sem artefatos |
| AlphaTest | UNKNOWN | Folhas em quads com alpha cutout | Bordas corretas e custo observado |
| Transparência/blending | UNKNOWN | Duas superfícies transparentes sobrepostas | Ordenação e artefatos registrados |
| Fog | REPORTED | Cena com fog linear/exponencial | Distância e cor controláveis |
| Hemisphere/ambient light | UNKNOWN | Cena mínima com iluminação ambiente | Resultado e custo registrados |
| Luz direcional | UNKNOWN | Uma luz direcional | Sombreamento previsível |
| Shadow map estático | REPORTED | Uma sombra simples com resolução controlada | Sombra estável e custo aceitável |
| Sombras dinâmicas | UNKNOWN | Um objeto/luz em movimento | Frame time e qualidade medidos |
| Reflexo por ambiente/textura | UNKNOWN | Material refletivo com ambiente simples | Reflexo aparente sem render extra |
| Reflexo planar | REPORTED | Reflexo em plano a meia resolução | Ganho visual comparado ao custo de renderização extra |
| Fresnel | HYPOTHESIS | Shader mínimo de Fresnel | Efeito estável e custo baixo |
| Irradiância pré-calculada | REPORTED | Volume minúsculo ou aproximação 2D | Memória, upload e amostragem medidos |
| Raymarching volumétrico | REPORTED | Volume simplificado com baixa resolução | Custo e artefatos registrados |
| Partículas | REPORTED | Quantidade crescente de partículas | Limite estável identificado |

### D. Pós-processamento

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| Render target intermediário | UNKNOWN | Renderizar cena para textura | Formato e custo medidos |
| Bloom simples | REPORTED | Um passe com poucos pixels | Ganho visual e custo conhecidos |
| Bloom multi-escala | REPORTED | Comparar 1 e 3 escalas | Custo incremental conhecido |
| Tonemapping/ACES | REPORTED | Cena com altas luzes e tons escuros | Altas luzes sem clipping excessivo |
| Exposição adaptativa | REPORTED | Variar iluminação da cena | Adaptação estável e sem oscilação |
| SSAO | REPORTED | Cena com cantos/contato | Benefício visual versus custo |
| Vinheta/grão | REPORTED | Efeito leve e isolado | Legibilidade preservada |
| Aberração/distorção de lente | REPORTED | Ativar/desativar nas bordas | Benefício percebido justifica custo |

### E. Input, câmera e sensores

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| Toque/click | DOCUMENTED | Botão e área clicável | Resposta consistente |
| Drag/look | REPORTED | Arrastar área de câmera | Movimento suave sem perder eventos |
| Joystick virtual | UNKNOWN | Zona de toque persistente | Movimento proporcional e cancelamento seguro |
| Teclado desktop | REPORTED | WASD/setas | Controles funcionam no contexto suportado |
| Sensores de movimento | REPORTED | Testar apenas com permissão/fluxo permitido | Valor disponível e comportamento estável |
| Câmera/microfone | DOCUMENTED | Não solicitar sem necessidade; validar fluxo de permissão quando aplicável | Permissão clara e falha tratada |
| Haptics | REPORTED | Pulso curto acionado por interação | Feedback ocorre ou fallback silencioso |
| Colisão simples | HYPOTHESIS | Colisão com caixa/obstáculo | Jogador não atravessa limites críticos |
| Auto-walk | UNKNOWN | Caminho curto e interrupção por toque | Movimento interrompível e sem bloqueio |

### F. Áudio e estado

| Recurso | Estado inicial | Teste mínimo | Critério de aprovação |
|---|---|---|---|
| Player de áudio do Pocket | REPORTED | Tocar loop curto após ação permitida | Áudio inicia e termina corretamente |
| Web Audio API | REPORTED | Oscilador/ganho simples, se permitido | Som e controle de volume funcionam |
| Autoplay/ativação | UNKNOWN | Testar início sem e após gesto | Regras reais identificadas |
| Fade e volume | UNKNOWN | Fade-in/out curto | Sem estalos ou duplicação |
| Limpeza ao sair | UNKNOWN | Entrar/sair/reiniciar | Sem áudio duplicado ou vazamento de sessão |
| Armazenamento local | REPORTED | Salvar valor, reabrir e ler | Persistência no contexto documentada |
| Limpeza/expiração | UNKNOWN | Apagar dados ou iniciar sessão limpa | Comportamento conhecido |
| Salvamento de progresso | UNKNOWN | Salvar ID estável e retomar | Retomada correta sem corrupção |
| Nuvem/multiplayer | UNKNOWN | Não implementar sem API confirmada | Não presumir sincronização remota |

## 4. Matriz de desempenho

Medir cada teste com a mesma cena-base e alterar uma variável por rodada.

| Métrica | Como registrar | Estado |
|---|---|---|
| FPS atual/médio/mínimo | Ferramenta disponível no Pocket ou medição confiável | PENDENTE |
| Frame time (ms) | Média e picos, se mensurável | PENDENTE |
| Draw calls | Instrumentação disponível no renderer | PENDENTE |
| Triângulos/vertices | Contagem do renderer, quando disponível | PENDENTE |
| Objetos em cena | Contagem por grupo | PENDENTE |
| Texturas | Dimensões, formato e estimativa de memória | PENDENTE |
| Memória total | Métrica disponível; não inventar estimativa | PENDENTE |
| Tempo de carregamento | Do primeiro feedback ao primeiro frame utilizável | PENDENTE |
| Temperatura | Sensor do sistema se disponível; caso contrário percepção qualitativa | PENDENTE |
| Bateria | Percentual antes/depois e duração | PENDENTE |
| Estabilidade sustentada | Quedas, travamentos, degradação após vários minutos | PENDENTE |
| Qualidade percebida | Comparação visual em capturas equivalentes | PENDENTE |

### Protocolo mínimo de duração

- **Smoke test:** 30–60 segundos para detectar falha evidente.
- **Teste funcional:** 3–5 minutos para observar interação e estabilidade inicial.
- **Teste sustentado:** 10–15 minutos, ou mais quando o aparelho permitir, observando aquecimento e degradação.
- Repetir a rodada com o mesmo dispositivo e condições semelhantes.

Não declarar que o jogo é confortável apenas porque não travou. Frame time irregular, aquecimento e consumo de bateria também contam.

## 5. Prioridade de testes

### P0 — Base obrigatória
1. Runtime e viewport.
2. Renderização básica 2D/3D.
3. Toque e movimentação.
4. Redimensionamento/orientação.
5. Áudio básico e ciclo de vida.
6. Persistência local, se o jogo precisar salvar.
7. Teste sustentado simples no dispositivo real.

### P1 — Qualidade visual controlada
1. Three.js/revisão e contexto WebGL.
2. Materiais padrão, roughness/metalness e emissive.
3. Texturas Canvas e atlas.
4. Fog e transparência/alphaTest.
5. Batching/instancing.
6. Shader customizado simples.
7. Resolução adaptativa ou presets de qualidade.

### P2 — Efeitos caros / experimentais
1. Reflexo planar.
2. Sombras dinâmicas.
3. Bloom multi-escala e SSAO.
4. Raymarching/volumetria.
5. Data3DTexture/HalfFloat.
6. Irradiância volumétrica pré-calculada.
7. Fallback de rasterização em CPU.

Não iniciar P2 antes de uma cena-base P0/P1 estável.

## 6. Sala benchmark — THE HUMAN FREQUENCY

Criar uma sala de teste pequena e isolada, com:
- arquitetura brutalista simples;
- um material de concreto e um metal escovado;
- um núcleo emissivo;
- uma luz principal e iluminação ambiente;
- fog opcional;
- algumas partículas;
- câmera/movimento;
- áudio ambiente;
- Developer Panel com toggles reais.

O Developer Panel deve permitir comparar:
- baseline;
- emissive;
- fog;
- partículas;
- sombras;
- bloom;
- reflexo;
- qualidade/resolução.

Cada toggle deve controlar de fato o efeito. Incluir reset e presets de qualidade. Não transformar a sala benchmark em uma das salas finais sem decisão explícita.

## 7. Ficha padrão de experimento

Copiar uma ficha para cada teste:

### TESTE: [ID — recurso]
- **Data:**
- **Dispositivo:**
- **Contexto:** app nativo / viewer web / outro
- **Versão do Pocket:**
- **Gizmo/revisão:**
- **Objetivo:**
- **Hipótese:**
- **Código mínimo / configuração:**
- **Procedimento:**
- **Resultado observado:**
- **Métricas:** FPS, frame time, draw calls, memória, duração, bateria/temperatura quando disponíveis
- **Estado:** UNKNOWN / REPORTED / VERIFIED / DOCUMENTED / HYPOTHESIS / UNSUPPORTED / WORKAROUND
- **Limitações:**
- **Captura/log/link:**
- **Impacto para THE HUMAN FREQUENCY:**
- **Próximo passo:**

## 8. Critérios para promover a VERIFIED

Um recurso só pode passar para VERIFIED quando:
1. foi executado no Pocket real, não apenas descrito pelo agente;
2. o contexto e o dispositivo estão identificados;
3. o resultado é observável e foi registrado;
4. o teste pode ser repetido ou há evidência suficiente;
5. limitações e condições de uso estão descritas.

Para alegações de desempenho, acrescentar medidas. “Parece fluido” pode ser registrado como observação, mas não substitui FPS/frame time. “Não travou” não substitui teste sustentado.

## 9. Relação com o estudo de caso da rua japonesa

O estudo de caso contém técnicas relatadas como Three.js r170, WebGL2, texturas procedurais, volume de irradiância, reflexo planar, pós-processamento, batching e fallback CPU.

Esta matriz é o lugar para testar cada capacidade de forma pequena e isolada. A sequência recomendada é:

1. confirmar contexto/runtime;
2. provar a capacidade mínima;
3. medir custo isolado;
4. combinar apenas recursos que passaram;
5. testar a sala benchmark por vários minutos;
6. registrar resultados e atualizar o estudo de caso se necessário.

**Não tentar reproduzir o jogo inteiro como primeiro teste.** Primeiro descobrir quais partes são realmente possíveis e quais oferecem melhor relação entre qualidade e custo.

## 10. Estado inicial desta matriz

- Nenhuma capacidade foi validada por esta rodada de documentação.
- As etiquetas REPORTED refletem somente relatos e fontes já registradas.
- Nenhum limite de FPS, draw calls, memória ou temperatura foi inventado.
- Próxima atividade técnica: executar os testes P0 no Pocket e preencher as primeiras fichas.
