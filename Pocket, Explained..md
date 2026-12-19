PART 1 OF 22 of one document. Do not act yet. Reply only 'Got part 1' and wait for the next part.

# Pocket, Explained.
A field guide by hyperjoule

Field Manual No. 007 · 3 de dezembro de 2026

Última atualização: 3 de dezembro de 2026

## Version history

- No. 007 · 3 Dec 2026 · Importing rigged 3D models: the PNG pack, the transparent border that keeps it a PNG, loading the GLB with three's GLTFLoader, and making a bought rig move. Worked example: the flying pony (Pony Music Video).
- No. 006 · 29 Nov 2026 · three.js r187 and its post-processing addons build from a normal import line (probe on iPhone). Older "libraries fail to load" entry corrected. Quality tiers for heavy-graphics gizmos.
- No. 005 · 24 Nov 2026 · Build lessons from 22 and 24 Nov, how Pocket builds from a paste, and repairs of items earlier passes missed.
- No. 004 · 21 Nov 2026 · Second probe run: storage, camera, face landmarker shape, generated images, haptics, Korean, user agent.
- No. 003 · 18 Nov 2026 · 21 sections, tag system, 18 languages, card sized with 100vh.
- No. 002 · 16 Nov 2026 · First probe run on iPhone.
- No. 001 · 10 Nov 2026 · First edition.

Each new edition raises the Field Manual number by one. A fix-up pass on the same edition keeps its number. Never reuse or skip a number.

No. 005 · 24 Nov 2026

- 22 November 2026 — (s) Four new entries: paste limit, microphone blowing, updating live gizmos, and open questions.
- 24 November 2026 — (t) Field Manual No. 005, superseding Field Manual No. 001 — new entry: how Pocket builds from a paste.

No. 004 · 21 Nov 2026

- 21 November 2026 — (r) Probe results, hyperjoule's iPhone, Pocket editor, 21 Nov 2026: storage size and reload, camera orientation, face landmarker shape, generated image data URL and transparency, haptic styles, Hangul and keep-all, user agent.

No. 003 · 18 Nov 2026

- 18 November 2026 — (a) Fixed-size removal completed in all languages and code: every remaining claim of a fixed 375 x 535 frame was removed and replaced with 'size to the card with 100vh, never fixed pixels'. The measured 440 x 629 reading on one iPhone in the editor is kept, tagged VERIFIED, as a measurement — not a fixed size.
- 18 November 2026 — (b) Badge/tag rule corrected: an entry keeps its 'verified' badge when its main claim is VERIFIED or DOCUMENTED; individual facts inside the body, params, and limits are tagged VERIFIED / REPORTED / DOCUMENTED / UNKNOWN. 'Illustrative' is used only when the main claim itself is unverified. The howtoread badge legend now explains the tag system.
- 18 November 2026 — (c) Language-count correction: the guide has 18 languages; English and Portuguese (pt-BR and pt-PT, one shared Brazilian Portuguese body) have full entry bodies. The other 15 codes (es, fr, de, it, nl, pl, ru, uk, tr, ar, hi, ja, ko, zh-CN, zh-TW) show translated titles over English bodies. The stray legacy 'pt' UI key does not count as a 19th language.
- 18 November 2026 — (d) New entries created: generate-limits, haptic-motion-limits, textures, paste-upload, agent-edits, error-glossary, and platform-table — all 'illustrative', with most limits UNKNOWN.
- 18 November 2026 — (e) Per-track duration limit removed: no duration limit for a licensed track is verified, so the earlier per-track limit statement was removed from every language. The DOCUMENTED limit of at most 7 distinct licensed songs per gizmo is kept; enforcement is UNKNOWN.
- 18 November 2026 — (f) Microphone fixes: 'Microphone input is also supported' and similar promises were removed from the sound entry and from the Spanish, Portuguese, and French sound entries, and from the audio and camera category descriptions in all languages. Microphone remains a capability name only, in its own entry.
- 18 November 2026 — (g) The line claiming getUserMedia is NOT SUPPORTED as a Pocket path was deleted from the visiondetail code block; the camera entry keeps the user-reported pattern, tagged REPORTED.
- 18 November 2026 — (h) Storage-survival corrections: no claim that saves survive closing the guide remains. localStorage write/read-back in one session is VERIFIED; relaunch, restart, publishing, scope, and size limit are UNKNOWN. The joule counter note now says session-only.
- 18 November 2026 — (i) Tweaks font-group correction: every text element gets its OWN font tweak in its OWN group. The Spanish, Portuguese, and French wording that said the font tweak must share the element's group was fixed to match the English limits.
- 18 November 2026 — (j) Motion-demo fix: the 2-second error timeout was removed. If no motion data arrives, the demo stays 'running' and shows the no-data text; no Error pill is shown for missing data.
- 18 November 2026 — (k) Tracker-chooser relabel: the chooser now presents factory names only; options, detect calls, and results are UNKNOWN. The FrameCheck target box is now labelled 'measured on one iPhone in the editor, not a fixed size'.
- 18 November 2026 — (l) Earlier verified measurements are kept and tagged in their entries: 440 x 629 viewport, localStorage session write/read-back, AudioContext suspended-on-mount / running-after-resume, WebGL/WebGL2 / Web Worker / OffscreenCanvas 2d, clipboard writeText without a tap failing with NotAllowedError, input type=file creation only, upright motion values, asset-to-canvas readable pixels, generateText imageData accepting raw base64 and data URLs, and bare-name library imports failing.
- 18 November 2026 — (m) All 49 entries were translated into Portuguese on 18 November 2026, and Spanish and French entry text was switched to English bodies until it is retranslated.
- 18 November 2026 — (n) Revision correcting the gaps listed in the assistant's gap review — new entries publishing, soundcatalog, safearea, darkmode, keyboard, blankcard and probe (56 entries total), camera code block now shows the user-reported pattern, stale Spanish/French bodies removed to title-only, orphaned graphics keys removed, card375 renamed cardframe, appendix entry aligned to the four UI appendix items.
- 18 November 2026 — (o) Product fixes — hero 'Copy the whole guide' now actually copies the full guide, motion demo gains a Stop state, footer line now uses the localized footer string, export notes the changelog is in English in every export, demos added for previously text-only entries reusing existing demo components.
- 18 November 2026 — (p) Scope statement — no new Pocket behaviour is claimed in this revision and the edition date is unchanged; every gap that could not be verified remains tagged UNKNOWN, and Spanish/French entry bodies remain English until retranslated.
- 18 November 2026 — (q) Eight new entries added from this week's build questions (storage-published, vision-photo, image-sprites, imports-perf, music-search, haptic-android, korean-audience, code-size; 56 to 64 entries total), each with a full English body and a full Brazilian Portuguese body in ENTRY_PT and translated titles only in the other 15 codes. Every new question is tagged UNKNOWN; no result from HUZZAH!, Bean Ripper, or any other named build is claimed as REPORTED or VERIFIED, the edition date is unchanged, and no new Pocket behaviour is claimed.

The changelog in this export is in English.

Language: Português (Brasil) (pt-BR)

O Pocket transforma um pequeno cartão React em um instrumento minúsculo. Este guia mostra exatamente quais alavancas existem, o que fazem e como acioná-las sem quebrar nada.

Os corpos das entradas em inglês e português (pt-BR e pt-PT, um único corpo em português brasileiro partilhado) estão completos; os corpos das entradas nos outros 15 códigos (es, fr, de, it, nl, pl, ru, uk, tr, ar, hi, ja, ko, zh-CN, zh-TW) estão em inglês nesta exportação, com apenas os títulos traduzidos, exceto oito entradas (paste-limit, microphone-blow, open-questions, live-updates, craft-payoff, craft-materials, content-growth, paste-build), que têm corpos completos nos 18 códigos. O changelog desta exportação está em inglês.

Corpos completos nos 18 códigos: paste-limit, microphone-blow, open-questions, live-updates, craft-payoff, craft-materials, content-growth e paste-build. Todas as outras entradas têm corpo completo apenas em inglês e português (pt-BR e pt-PT, um único corpo em português brasileiro partilhado); nos outros 15 códigos, têm título traduzido sobre um corpo em inglês.

## Índice

- § 1 Primeiros passos (2 entradas)
- § 2 Ciclo de vida e estado do app (2 entradas)
- § 3 Layout e design responsivo (3 entradas)
- § 4 Desenho, gráficos e imagens (5 entradas)
- § 5 Animação e temporização (2 entradas)
- § 6 Toque, gestos e controles (2 entradas)
- § 7 Física e colisões (1 entradas)
- § 8 Áudio, música e voz (6 entradas)
- § 9 Câmera e microfone (4 entradas)
- § 10 IA, LLMs e geração (4 entradas)
- § 11 Arquivos, recursos e carregamento (9 entradas)
- § 12 Armazenamento e preferências (3 entradas)
- § 13 Tweaks (1 entradas)
- § 14 Rede e dados externos (1 entradas)
- § 15 Sensores do aparelho e háptica (5 entradas)
- § 16 Localização e acessibilidade (6 entradas)
- § 17 Compartilhar e exportar (1 entradas)
- § 18 Desempenho e otimização (2 entradas)
- § 19 Depuração e tratamento de erros (15 entradas)
- § 20 Receitas e exemplos completos (9 entradas)
- § 21 Regras e limites (1 entradas)

## § 1 Primeiros passos

Comece aqui: o menor cartão funcional e como ler os rótulos.

### Seu primeiro cartão funcional

Verificado na documentação do runtime

**O que faz:** API Pocket: o menor componente React que renderiza dentro do cartão. Um título, um parágrafo, uma ideia — a prova de que o shell, o quadro e o código concordam.

**Quando usar:** Comece todo gizmo aqui. Cole, veja renderizar e adicione uma capacidade por vez.



---

PART 2 OF 22 of one document. Do not act yet. Reply only 'Got part 2' and wait for the next part.

```js
import React from 'react';

export default function Component() {
  return (
    <div style={{ backgroundColor: '#12233A', color: '#F7F0DC', padding: 24 }}>
      <h1 style={{ fontFamily: 'Georgia, serif' }}>Hello, gizmo.</h1>
      <p>One card. One idea. One working button.</p>
    </div>
  );
}
```

**Parâmetros e retornos:**

- Um componente React exportado por padrão
- Estilos inline ou classes Tailwind
- Georgia serif para títulos, sans do sistema para o corpo

**Limitações:**

- Sem rede, sem navegação, sem mundo exterior — veja as entradas de layout
- Projete para a janela/cartão que você medir, não para um número fixo — veja a entrada do cartão

**Erros comuns e correções:**

- Erro: Adicionar cinco capacidades de uma vez
  Correção: Adicione uma, teste e depois adicione a próxima.
- Erro: Projetar para uma janela de desktop
  Correção: Projete para o cartão, não para a janela.

### Como ler este guia

Verificado na documentação do runtime

**O que faz:** Os rótulos de API Pocket e de API padrão do navegador dizem de onde vem cada fato. Um selo descreve a afirmação principal; fatos individuais dentro do corpo, dos parâmetros e dos limites recebem as etiquetas VERIFIED / REPORTED / DOCUMENTED / UNKNOWN. “Verificado na documentação do runtime” significa que a interface foi conferida com o runtime documentado. “Ilustrativo — não verificado” significa que a afirmação principal em si não foi verificada. “Pocket API” = gizmoRuntime ou uma fábrica de câmera. “Standard browser API — funciona dentro do cartão” = React, Web Audio, canvas, localStorage, rAF.

**Quando usar:** Leia o selo antes de copiar um trecho. Trechos verificados podem ser colados; trechos ilustrativos devem ser conferidos primeiro.

```js
// Badge check before you copy:
// [Verified in runtime docs]  -> paste it
// [Illustrative - not verified] -> check first
//
// "Pocket API" = gizmoRuntime / camera factory
// "Standard browser API" = React, Web Audio,
// canvas, localStorage, requestAnimationFrame
// Code and API names stay in English, always.
```

**Parâmetros e retornos:**

- Selo verificado: a afirmação principal é VERIFIED ou DOCUMENTED. Etiquetas internas: VERIFIED = medido pelo usuário (gizmo de teste, iPhone no editor Pocket, 16 Nov 2026, salvo outra data/superfície indicada); REPORTED = visto pelo usuário em um build real de gizmo, Nov 2026, superfície não registrada
- Selo ilustrativo: a afirmação principal em si não foi verificada. Etiquetas internas: DOCUMENTED = nas documentações/interfaces fornecidas; UNKNOWN = não verificado, confira antes de publicar. Um selo descreve a afirmação principal; fatos individuais recebem etiquetas internas

**Limitações:**

- Não verificado não é impossível — é uma pergunta a conferir
- Este guia não inventa métodos, parâmetros ou permissões

**Erros comuns e correções:**

- Erro: Tratar um esboço ilustrativo como trecho verificado
  Correção: Confira a documentação atual antes de publicar.
- Erro: Traduzir identificadores de código
  Correção: Mantenha nomes de API, parâmetros e código em inglês em todos os idiomas.

## § 2 Ciclo de vida e estado do app

Comece na hora, limpe sempre e mantenha os loops fora do estado.

### Comece na hora, limpe sempre

Verificado na documentação do runtime

**O que faz:** API Pocket + API padrão do navegador (React): um gizmo começa no estado de jogo ao montar, e cada listener, player e loop iniciado deve ser parado na limpeza de um useEffect. Listeners do gizmoRuntime retornam funções de limpeza; players de áudio devem receber dispose(). VERIFIED (editor) — document.visibilitychange dispara neste guia e pausa o ambience. UNKNOWN: comportamento publicado, comportamento ao rolar para fora da tela no feed e desmontagem versus pausa. Nenhum callback de visibilidade Pocket é afirmado.

**Quando usar:** Todo gizmo. A montagem inicia a experiência; a desmontagem não deve deixar nada rodando.

```js
import { useEffect } from 'react';
import { gizmoRuntime } from '@gizmo/runtime';

useEffect(() => {
  const stop = gizmoRuntime.addMotionListener(() => {});
  // const player = await gizmoRuntime.audio.createPlayer({...});
  return () => {
    stop(); // every listener
    // await player.dispose(); // every player
    // cancelAnimationFrame(raf); // every loop
  };
}, []);

// Games start in 'playing' state on mount.
```

**Parâmetros e retornos:**

- useEffect(() => { const stop = addMotionListener(cb); return () => stop(); }, [])
- player.dispose() on unmount
- cancelAnimationFrame in the loop cleanup
- Jogos começam no estado “playing” — sem tela de toque para começar
- VERIFIED — document.visibilitychange dispara neste guia (usado para pausar o ambience)
- NOT SUPPORTED — nenhum callback de visibilidade/pausa do gizmoRuntime nas interfaces fornecidas
- UNKNOWN — desmontado versus mantido em execução ao rolar para fora da tela em um feed
- UNKNOWN — se loops/timers continuam rodando enquanto oculto
- UNKNOWN — se gizmos ocultos sofrem throttling

**Limitações:**

- Um listener com vazamento continua disparando depois que o gizmo sai
- Um player com vazamento continua ocupando recursos de áudio
- Orientação: ouça visibilitychange diretamente, pause o trabalho custoso quando oculto e limpe ao desmontar; não presuma desmontagem nem execução contínua

**Erros comuns e correções:**

- Erro: Iniciar trabalho em um effect sem limpeza
  Correção: Retorne a função de limpeza do mesmo effect que iniciou o trabalho.
- Erro: Bloquear a experiência com uma introdução
  Correção: Comece ao montar. O feed é o convite.

### Refs em vez de estado nos loops

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão (refs do React): valores que mudam a cada quadro vivem em um ref e alteram um objeto DOM ou Three.js diretamente. Chamar setState a cada quadro renderiza 60 vezes por segundo e congela o app.

**Quando usar:** Loops de animação, fluxos de movimento, posições de arrasto e tudo atualizado por quadro.

```js
// BAD - freezes the app:
// useFrame(() => { setPosition(p => p + 1); });

// GOOD - zero re-renders:
const posRef = useRef(0);
useEffect(() => {
  let raf = 0;
  const loop = () => {
    posRef.current += 1;
    elRef.current.style.transform =
      'translateX(' + posRef.current + 'px)';
    raf = requestAnimationFrame(loop);
  };
  raf = requestAnimationFrame(loop);
  return () => cancelAnimationFrame(raf);
}, []);
```

**Parâmetros e retornos:**

- useRef para valores por quadro
- Altere ref.current e estilos de elementos diretamente no loop
- Chame setState apenas quando um valor exibido mudar de fato
- Copie valores de tweak para um ref para que arrastos continuem ativos no loop

**Limitações:**

- Refs não disparam re-renders — esse é o objetivo
- Rótulos exibidos ainda precisam de estado, atualizado com moderação

**Erros comuns e correções:**

- Erro: setState dentro de requestAnimationFrame
  Correção: Mova o valor para um ref e escreva diretamente no DOM.
- Erro: Ler um tweak uma vez em um ref
  Correção: Sincronize o ref novamente em um effect keyed pelo valor do tweak.

## § 3 Layout e design responsivo

O cartão/janela medido, o quadro e quando rolar é permitido.

### A. Ambiente e limites

Verificado na documentação do runtime

**O que faz:** Um gizmo Pocket é um app web React executado dentro de uma web view móvel, em um cartão vertical. Não é possível alcançar nada fora desse cartão. VERIFIED (medido em iPhone no editor, 16 Nov 2026): window e visualViewport são 440 x 629; uma div 100vh tem 629 de altura e é igual à altura raiz, portanto a viewport do gizmo é o cartão; h-screen / 100vh preenche o cartão; alturas em porcentagem colapsam (height:100% colapsa porque o contêiner não tem altura fixa). UNKNOWN — o contrato real de dimensionamento além deste único aparelho medido: se o tamanho difere por aparelho, editor versus iOS publicado versus Android versus web, e se existe alguma API de tamanho ou de safe-area, tudo é UNKNOWN.

**Quando usar:** Use este modelo mental antes de projetar qualquer coisa. Se um recurso precisa do mundo exterior, redesenhe-o para viver dentro do cartão.

```js
// Pocket gizmo environment
// React + mobile web view only
// Size to the card with 100vh, never fixed pixels.
// No rotate / resize / navigation

// NOT allowed:
// fetch()  scraping  redirects
// iframes  widgets  maps
// contacts  email  SMS  GPS
// live weather / news / sports
```

**Parâmetros e retornos:**

- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — window e visualViewport são 440 x 629; uma div 100vh tem 629 de altura e é igual à altura raiz, portanto a viewport do gizmo é o cartão
- h-screen / 100vh preenche o cartão; alturas em porcentagem colapsam porque o contêiner não tem altura fixa
- Size to the card with 100vh, never fixed pixels
- REPORTED — layouts de tamanho fixo causaram uma cena fora da tela, um rótulo rompendo o quadro e uma linha solta na borda inferior do cartão
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — a web view do editor se identifica como "FBAN/GizmoForiOS" (Pocket for iOS 38.0) no iOS 27.2.1
- Sem rotação ou redimensionamento
- Apenas React e APIs web
- UNKNOWN — se o tamanho difere por aparelho, editor versus iOS publicado versus Android versus web, e se existe alguma API de tamanho ou de safe-area

**Limitações:**
PART 3 OF 22 of one document. Do not act yet. Reply only 'Got part 3' and wait for the next part.

- UNKNOWN — qualquer API de tamanho/quadro, API de safe-area e se o tamanho difere entre editor, app publicado e web
- UNKNOWN — outros aparelhos e comportamento publicado em iOS/Android/web
- Sem fetch, scraping, redirecionamentos ou sincronização entre aparelhos
- Sem navegação para fora do host
- Sem iframes, widgets de terceiros ou mapas
- Sem contatos, e-mail, SMS, biblioteca de fotos, GPS, informações do telefone ou outros apps
- Sem feeds de dados ao vivo

**Erros comuns e correções:**

- Erro: Supor que fetch funciona
  Correção: Use recursos embutidos ou generateText. Não há rede.
- Erro: Supor GPS ou localização
  Correção: Projete sem localização. Pergunte por um lugar; não o detecte.

### O cartão / quadro

Verificado na documentação do runtime

**O que faz:** O cartão é a viewport medida. VERIFIED (gizmo de teste, iPhone no editor Pocket, 16 Nov 2026): window e visualViewport são 440 x 629; uma div 100vh tem 629 de altura e é igual à altura raiz, portanto a viewport do gizmo é o cartão; h-screen / 100vh preenche o cartão; alturas em porcentagem colapsam (height:100% colapsa porque o contêiner não tem altura fixa). Projete para o cartão com 100vh, nunca com pixels fixos. O shell raiz é: div h-screen w-screen flex flex-col overflow-hidden, com header/footer shrink-0 e main flex-1 min-h-0. UNKNOWN para outras superfícies: se o tamanho difere por aparelho, editor versus iOS publicado versus Android versus web, e se existe alguma API de tamanho ou de safe-area. Reduza primeiro a mídia, depois os gaps e depois as opções.

**Quando usar:** Cada decisão de layout. Coloque os controles principais na primeira tela; reduza primeiro mídia e decoração quando o espaço apertar. Projete para a viewport/cartão medido, não para um número fixo.

```js
// The card — size to the card with 100vh, never fixed pixels.
// Measured on one iPhone in the editor: 440 x 629
// (a VERIFIED measurement, not a fixed size).
//
// Root shell:
// <div className="h-screen w-screen flex flex-col overflow-hidden">
//   <header className="shrink-0">...</header>
//   <main className="flex-1 min-h-0">...</main>
//   <footer className="shrink-0">...</footer>
// </div>
//
// Shrink media first, then gaps, then options.
```

**Parâmetros e retornos:**

- VERIFIED (gizmo de teste, iPhone no editor Pocket, 16 Nov 2026) — window e visualViewport são 440 x 629; uma div 100vh tem 629 de altura e é igual à altura raiz, portanto a viewport do gizmo é o cartão
- Size to the card with 100vh, never fixed pixels
- Root shell: <div className="h-screen w-screen flex flex-col overflow-hidden"> with shrink-0 header/footer and flex-1 min-h-0 main, plus overflow-y-auto on the scrolling main only
- VERIFIED — h-screen / 100vh preenche o cartão; alturas em porcentagem colapsam porque o contêiner não tem altura fixa
- UNKNOWN — qualquer API de tamanho/quadro
- UNKNOWN — API de safe-area (este guia usa env(safe-area-inset-top/bottom) em CSS — DOCUMENTED-by-use apenas neste guia, efeito em outros shells UNKNOWN)
- UNKNOWN — se o tamanho difere entre editor, app publicado e web, e todo o comportamento em outras superfícies
- A demo FrameCheck mostra a medida 440 x 629 como a medida informada naquele aparelho, e a leitura ao vivo de window/visualViewport como o que este aparelho informa

**Limitações:**

- UNKNOWN — o contrato real de dimensionamento além deste único aparelho medido é UNKNOWN
- height:100% colapsa quando o contêiner não tem altura fixa
- Overflow horizontal nunca é aceitável

**Erros comuns e correções:**

- Erro: Dimensionar para window.innerWidth como se fosse o cartão
  Correção: Ajuste ao cartão; a leitura do FrameCheck é o tamanho da janela, não prova do tamanho do cartão.
- Erro: Empurrar a ação principal para abaixo da dobra
  Correção: Reduza primeiro a decoração, depois os gaps e depois as opções em grade.

### Quando rolar é permitido

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão: a maioria dos gizmos cabe em uma tela, mas um gizmo que rola por natureza — um feed, um artigo ou receita, um formulário longo, um log de chat, uma timeline, uma galeria, um leaderboard, uma página de várias seções — rola em uma região enquanto a navegação fica fixa.

**Quando usar:** Use a rolagem apenas quando o conteúdo é naturalmente longo. Este guia é um artigo, então rola; um jogo ou instrumento não deveria.

```js
// Scrolling shell - only when content scrolls by nature:
// <div className="h-screen w-screen flex flex-col overflow-hidden">
//   <nav className="shrink-0">tabs / compose bar</nav>
//   <main className="flex-1 min-h-0 overflow-y-auto">
//     {/* feed, article, form, chat, gallery */}
//   </main>
// </div>
//
// Items inside the scrolling column need shrink-0,
// or they squeeze instead of overflowing.
```

**Parâmetros e retornos:**

- Uma região de rolagem vertical; header/footer fixos mantêm o tamanho
- A região de rolagem ocupa a altura restante e encolhe primeiro
- A pesquisa fixa (sticky) fica visível enquanto o artigo rola

**Limitações:**

- Nada essencial pode exigir deslize lateral
- Sem overflow horizontal em nível de página

**Erros comuns e correções:**

- Erro: Fazer um jogo rolar para alcançar os controles
  Correção: Ajuste a primeira tela; rolar é para leitura, não para jogar.
- Erro: Deixar uma barra fixa espremer o conteúdo
  Correção: Dê à região de rolagem flex-1 e min-height 0.

## § 4 Desenho, gráficos e imagens

Canvas, SVG, imagens embutidas, 3D, shaders e arte generativa.

### Canvas 2D e SVG

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão: Canvas 2D simples para partículas e desenho, SVG para formas planas nítidas e ícones. Um loop requestAnimationFrame, refs para posições, sem setState por quadro. three.js r187 funciona a partir de um import normal no topo do arquivo (VERIFIED, 29 Nov 2026 — ver imports-perf); p5, matter-js e tone: imports de runtime por nome simples falharam com 'Module name does not resolve to a valid URL' (VERIFIED, teste/relato do usuário); um import normal no topo do arquivo de p5, matter-js ou tone é UNKNOWN. O caminho confirmado para esses é Canvas 2D, WebGL e Web Audio escritos à mão.

**Quando usar:** Partículas, rastros, explosões, gráficos e ícones de UI plana. Use canvas quando os pixels se movem; use SVG quando as formas ficam paradas.

```js
// Canvas 2D — draw every frame with rAF.
// Use refs, never setState per frame.
const canvasRef = useRef(null);

useEffect(() => {
  const ctx = canvasRef.current.getContext('2d');
  let raf = 0;
  const draw = (t) => {
    // draw with refs only
    raf = requestAnimationFrame(draw);
  };
  raf = requestAnimationFrame(draw);
  return () => cancelAnimationFrame(raf);
}, []);

// 3D: React Three Fiber worlds
// Generative: p5.js particles, flow fields
// Shaders: full-frame WebGL / GLSL
// Physics: Matter.js bodies and constraints
```

**Parâmetros e retornos:**

- canvas.getContext('2d')
- Loop requestAnimationFrame com delta time
- Backing store dimensionado em tamanho CSS x min(devicePixelRatio, 2)
- Ícones de linha SVG com stroke, sem fill, para arte de interface
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — WebGL, WebGL2, Web Worker e OffscreenCanvas 2d estão disponíveis; nenhum número de desempenho e nenhum outro contexto é afirmado
- VERIFIED — imports de runtime por nome simples de three, p5, matter-js e tone falham com 'Module name does not resolve to a valid URL'; UNKNOWN — um import normal no topo do arquivo, nenhum caminho de import nomeado

**Limitações:**

- Brilhos de canvas (shadowBlur) por quadro sobrecarregam telefones de entrada — pré-renderize os brilhos
- Nunca coloque um filtro de blur sobre um canvas animado

**Erros comuns e correções:**

- Erro: setState por partícula por quadro
  Correção: Mantenha as partículas em um ref e desenhe-as em um loop.
- Erro: Dimensionar o canvas com devicePixelRatio bruto
  Correção: Limite a proporção em 2 ou o custo de memória e GPU dispara.

### Recursos de imagem embutidos

Verificado na documentação do runtime

**O que faz:** API Pocket: imagens fornecidas na autoria vivem em URLs asset://image/<id> e renderizam com um elemento img simples. Logotipos, sprites e fundos estáticos devem ser embutidos — nunca gerados em tempo de execução.

**Quando usar:** Qualquer imagem igual em cada execução. Faça uma pergunta: será igual em cada execução? Se sim, embuta.

```js
// Same every run? Bake it. New from user input? Generate it.
// <img src="asset://image/<id>" alt="..." />
//
// For canvas drawing, add crossOrigin="anonymous"
// to the img element first.
//
// generateImage with transparentBackground: true
// is only for one isolated subject with clean edges,
// composited over your own UI.
```

**Parâmetros e retornos:**

- asset://image/<id> — escreva a URL literal em src
- transparentBackground: true apenas para resultados de generateImage com um único assunto isolado
- Adicione crossOrigin="anonymous" ao desenhar uma imagem em canvas
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — uma imagem de recurso desenha em canvas e seus pixels podem ser lidos sem taint; um quadrado vermelho foi lido como (254, 2, 1), portanto recursos podem não ser pixel-exatos — não presuma valores de cor exatos ao ler pixels
- Forneça um estado de carregamento e um fallback

**Limitações:**

- Nunca monte uma URL de recurso em tempo de execução a partir de um id
- Nunca teste o esquema de uma URL de recurso em tempo de execução — passe-a direto para src
- Usuários não podem mudar URLs de recursos editando texto; use o uploader

**Erros comuns e correções:**


---

PART 4 OF 22 of one document. Do not act yet. Reply only 'Got part 4' and wait for the next part.

- Erro: Gerar um logotipo estático com generateImage
  Correção: Embuta-o como recurso na autoria.
- Erro: Construir URLs asset:// por interpolação de string
  Correção: Apenas literais completos no código são reescritos; strings construídas não carregam nada.

### 3D, shaders e arte generativa

Ilustrativo — não verificado

**O que faz:** three.js r187 funciona a partir de uma linha de import normal no topo do arquivo (VERIFIED, gizmo de teste, iPhone, editor Pocket, 29 Nov 2026) — ver a entrada imports-perf. p5, matter-js e tone: imports de runtime por nome simples falharam com 'Module name does not resolve to a valid URL' (VERIFIED, teste/relato do usuário); um import normal no topo do arquivo de p5, matter-js ou tone é UNKNOWN. Addons de pós-processamento apenas importados (VERIFIED): EffectComposer, RenderPass e UnrealBloomPass compilaram e vieram como funções; se o bloom realmente desenha em um telefone é UNKNOWN. React Three Fiber nomeia mundos 3D, p5.js nomeia desenho generativo e shaders WebGL / GLSL nomeiam efeitos de quadro inteiro.

**Quando usar:** Use 3D ou shaders apenas onde valem o custo de bateria: mundos, planetas, voxels e espetáculo visual de quadro inteiro. UI plana fica em CSS e SVG.

```js
// three r187: import * as THREE from 'three'; — VERIFIED, builds and draws.
  // Addons import only; bloom drawing UNKNOWN. Exact APIs otherwise NOT verified.
//
// React Three Fiber: worlds, orbit / first-person /
//   joystick, planets, voxels
// p5.js: particles, flocking, noise / flow fields,
//   spirographs, trails
// WebGL / GLSL shaders: fractals, plasma,
//   kaleidoscopes, tunnels, glow, dithering
//
// Handle context loss. Wrap texture loading
// in <Suspense>. Never setState per frame.
```

**Parâmetros e retornos:**

- React Three Fiber: mundos, órbita / primeira pessoa / joystick, planetas, voxels
- p5.js: partículas, flocking, campos de ruído / fluxo, espirogramas, rastros
- WebGL / GLSL: fractais, plasma, caleidoscópios, túneis, brilho, pontilhado
- Trate perda de contexto WebGL; envolva o carregamento de texturas em Suspense
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — WebGL, WebGL2, Web Worker e OffscreenCanvas 2d estão disponíveis; nenhum número de desempenho e nenhum outro contexto é afirmado
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 29 Nov 2026) — import * as THREE from 'three'; compilou, desenhou um cubo girando e THREE.REVISION leu 187; escreva com a API r187, não com exemplos mais antigos

**Limitações:**

- APIs exatas de bibliotecas NÃO são verificadas aqui — confira a documentação atual
- VERIFIED — um import() em runtime por nome falha (16 Nov); uma linha de import normal no topo do arquivo funciona para three r187 (VERIFIED, 29 Nov)
- UNKNOWN — uma linha de import normal no topo do arquivo para p5, matter-js e tone
- Shaders e 3D custam bateria; use-os onde valem a pena
- Nunca chame setState a cada quadro em um loop 3D — use refs

**Erros comuns e correções:**

- Erro: Usar um shader para UI plana
  Correção: CSS e SVG fazem UI plana melhor e mais rápido.
- Erro: Usar p5 para um jogo simples
  Correção: Canvas 2D simples ou React é mais leve e claro.

### Imports no topo do arquivo e taxa de quadros WebGL — three VERIFIED, bloom UNKNOWN

Ilustrativo — não verificado

**O que faz:** VERIFIED (gizmo de teste, iPhone, editor Pocket, 29 Nov 2026) — um import no topo do arquivo de three funciona e desenhou um cubo girando (THREE.REVISION 187); se imports no topo do arquivo de matter funcionam e qual taxa de quadros cenas WebGL detalhadas escritas à mão obtêm em telefones mais antigos e no Android. VERIFIED: imports de runtime por nome simples de three, p5, matter-js e tone falham com "Module name does not resolve to a valid URL". As três linhas de import de addons foram compiladas e os nomes vieram como funções (apenas import, não executado); se o bloom realmente desenha em um telefone é UNKNOWN. Um import no topo do arquivo de p5, matter-js ou tone é UNKNOWN. A disponibilidade de WebGL/WebGL2 foi VERIFIED em um teste do editor; nenhum número de taxa de quadros é afirmado para qualquer aparelho.

**Quando usar:** Antes de escolher three/Matter.js em vez de Canvas 2D/WebGL escritos à mão, ou prometer 3D suave em telefones mais antigos ou no Android.

```js
// UNKNOWN — top-of-file imports and WebGL frame rate.
// Top-of-file import of three: UNKNOWN; no import path named.
// Top-of-file import of matter: UNKNOWN; no import path named.
// Frame rate on older phones: UNKNOWN.
// Frame rate on Android: UNKNOWN.
// VERIFIED only: bare-name runtime imports fail; WebGL/WebGL2 available.
// Related: shaders3d, matter, canvas2d, keep60.
```

**Parâmetros e retornos:**

- VERIFIED — imports de runtime por nome simples de three, p5, matter-js e tone falham
- VERIFIED — um import normal no topo do arquivo de three (r187) compila e desenha
- UNKNOWN — um import normal no topo do arquivo de matter
- VERIFIED (apenas import) — EffectComposer, RenderPass, UnrealBloomPass de three/addons/postprocessing; desenho do bloom UNKNOWN
- UNKNOWN — taxa de quadros de WebGL detalhado escrito à mão em telefones mais antigos
- UNKNOWN — taxa de quadros no Android
- VERIFIED (teste do editor) — WebGL/WebGL2 disponível; nenhum número de desempenho
- Orientação — o caminho confirmado é Canvas 2D, WebGL e Web Audio escritos à mão; limite partículas/corpos; use refs, um loop rAF

**Limitações:**

- UNKNOWN — imports no topo do arquivo de p5, matter-js e tone, renderização do bloom e todos os números de taxa de quadros
- APIs exatas de bibliotecas NÃO são verificadas aqui

**Erros comuns e correções:**

- Erro: Escrever código three a partir de exemplos mais antigos
  Correção: Escreva com a API r187: THREE.REVISION leu 187 no teste.
- Erro: Prometer 60fps de 3D em telefones mais antigos
  Correção: A taxa de quadros em telefones mais antigos e no Android é UNKNOWN.

### GLTFLoader e OrbitControls — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (gizmo Pony Music Video, editor Pocket, iPhone, 23 Nov a 1 Dez 2026) — carregue o GLB desempacotado com GLTFLoader e orbite a câmera com OrbitControls, importados dos caminhos de exemplos do three. No three r187, 'three/addons/...' e 'three/examples/jsm/...' levam aos mesmos arquivos. Use o caminho que o gizmo já usa e não o altere.

**Quando usar:** Quando um gizmo carrega um GLB desempacotado e precisa de uma câmera orbitável.

```js
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';

// Load the unpacked GLB:
new GLTFLoader().parse(glbArrayBuffer, '', onLoad, onError);
// In three r187, 'three/addons/...' and 'three/examples/jsm/...'
// lead to the same files. Use the path the gizmo already
// uses and do not change it.
```

**Parâmetros e retornos:**

- import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
- import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
- new GLTFLoader().parse(glbArrayBuffer, '', onLoad, onError)
- No three r187, 'three/addons/...' e 'three/examples/jsm/...' levam aos mesmos arquivos
- Use o caminho que o gizmo já usa e não o altere
- REPORTED — GLTFLoader e OrbitControls no gizmo da pônei

**Limitações:**

- UNKNOWN — outros loaders (DRACOLoader, KTX2Loader)
- UNKNOWN — tocar os próprios clipes de animação de um GLB com AnimationMixer
- Não altere o caminho de import que o gizmo já usa

**Erros comuns e correções:**

- Erro: Trocar o caminho de import para o outro alias
  Correção: No r187, ambos os caminhos levam aos mesmos arquivos; use o caminho que o gizmo já usa e não o altere.
- Erro: Presumir que os próprios clipes de um GLB tocam sozinhos
  Correção: Tocar os próprios clipes de animação de um GLB com AnimationMixer é UNKNOWN.

## § 5 Animação e temporização

Loops de quadros, transições e movimento que pode ser atenuado.

### Loops requestAnimationFrame

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão: um loop requestAnimationFrame impulsiona a animação. Calcule o delta time a partir do timestamp para que aparelhos de 60fps e 120fps se movam na mesma velocidade, e cancele o quadro na limpeza.

**Quando usar:** Toda animação contínua: partículas, bolas, parallax e loops de jogo.

```js
let raf = 0;
let last = performance.now();

const loop = (time) => {
  const dt = (time - last) / 16.667; // 60fps units
  last = time;
  // position += speed * dt  (never speed alone)
  raf = requestAnimationFrame(loop);
};
raf = requestAnimationFrame(loop);

// cleanup: cancelAnimationFrame(raf);
```

**Parâmetros e retornos:**

- requestAnimationFrame(draw) retorna um id; cancelAnimationFrame(id) para o loop
- dt = (time - lastTime) / 16.667 normaliza para unidades de 60fps
- Guarde o id em um ref; um loop por gizmo quando possível
- Pause ou reduza loops quando a página estiver oculta (visibilitychange)

**Limitações:**

- Movimento ligado à contagem de quadros roda duas vezes mais rápido a 120fps
- Um loop sem limpeza continua rodando após a desmontagem

**Erros comuns e correções:**

- Erro: position += speed sem multiplicador de delta
  Correção: Multiplique cada atualização por quadro por dt.
- Erro: Iniciar um segundo loop a cada render
  Correção: Inicie uma vez em um effect; proteja com um ref.

### Transições CSS e movimento reduzido

Verificado na documentação do runtime

PART 5 OF 22 of one document. Do not act yet. Reply only 'Got part 5' and wait for the next part.

**O que faz:** API padrão do navegador — funciona dentro do cartão: transições CSS animam mudanças de estado discretas com baixo custo, e prefers-reduced-motion indica quando mostrar o estado final em vez do movimento. Este guia desativa o balanço do assistente, brilhos e piscadas sob movimento reduzido, e a demo de partículas desenha um único quadro estático.

**Quando usar:** Toques de botão, revelação de painéis e pequenas mudanças de estado. Respeite o movimento reduzido em todo movimento decorativo.

```js
@media (prefers-reduced-motion: reduce) {
  .assistant-bob, .sparkle-star {
    animation: none !important;
  }
}

// In JS, branch on the same preference:
const reduced = window.matchMedia(
  '(prefers-reduced-motion: reduce)').matches;
// reduced ? draw the settled frame once
//         : run the animation loop
```

**Parâmetros e retornos:**

- @media (prefers-reduced-motion: reduce) { animation: none }
- transition apenas em transform e opacity, para composição barata
- window.matchMedia('(prefers-reduced-motion: reduce)').matches para ramificar em JS

**Limitações:**

- Movimento reduzido é uma preferência, não um rótulo de deficiência — respeite em silêncio
- Informação essencial nunca deve viver apenas no movimento

**Erros comuns e correções:**

- Erro: Animar propriedades de layout a cada quadro
  Correção: Anime transform e opacity; mudanças de layout são caras.
- Erro: Ignorar movimento reduzido em demos de canvas
  Correção: Desenhe o quadro final uma vez em vez de animar.

## § 6 Toque, gestos e controles

Um manipulador por elemento, alvos de 44px, toques e arrastos.

### Um manipulador por elemento

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão, verificada como regra Pocket: exatamente um manipulador por elemento pode executar a ação. Um toque entrega eventos de toque e ponteiro e depois um clique sintetizado, portanto dois manipuladores executam a ação duas vezes.

**Quando usar:** Cada botão, bloco, cartão e controle. Toques discretos usam onClick só; resposta ao pressionar usa onPointerDown só; gestos contínuos usam manipuladores de toque só.

```js
// Discrete tap - onClick ALONE:
// <button onClick={buy}>Buy</button>
//
// Press-down response - onPointerDown ALONE:
// <button onPointerDown={playNote}>Note</button>
//
// Continuous gesture - touch handlers ALONE:
// <div onTouchStart={start} onTouchMove={move}
//   onTouchEnd={end} className="touch-none" />
//
// Never two handlers that both perform the action.
```

**Parâmetros e retornos:**

- onClick só para toques discretos, blocos e itens de menu
- onPointerDown só para toques rápidos, teclas e segurar para carregar
- onTouchStart / onTouchMove / onTouchEnd com touch-action: none para arrastos
- Alvo de toque mínimo de 44px

**Limitações:**

- Nunca combine onClick com onPointerDown no mesmo elemento
- Nunca use preventDefault em um touchstart passivo para parar um clique — remova o segundo manipulador
- UNKNOWN — setPointerCapture, contagem de toques, mouse/teclado na web e pressão de toque

**Erros comuns e correções:**

- Erro: onClick mais onPointerDown comprando dois itens
  Correção: Mantenha um manipulador; o segundo pode apenas definir um estado visual de pressionado.
- Erro: Alvos menores que 44px
  Correção: Aumente o alvo; dedos não são cursores.

### Arrastos, toques e multitoque

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão: eventos de ponteiro e toque descrevem arrastos, deslizes, joysticks e pintura. Controle a rolagem com touch-action em CSS, nunca com preventDefault, e mantenha o elemento do gesto touch-none para que a página não role no meio do arrasto.

**Quando usar:** Sliders, joysticks, arrastar para mover, navegação por deslize e superfícies de desenho.

```js
// Gesture element: touch-action none in CSS.
// <div className="touch-none"
//   onTouchStart={onStart} onTouchMove={onMove}
//   onTouchEnd={onEnd} onTouchCancel={onEnd} />
//
// const touch = e.changedTouches[0];
// const rect = el.getBoundingClientRect();
// const x = touch.clientX - rect.left;
// const y = touch.clientY - rect.top;
// Clamp x/y to the element bounds every move.
```

**Parâmetros e retornos:**

- touch-action: none (Tailwind touch-none) no elemento do gesto
- Acompanhe um ponteiro por gesto; ignore ponteiros extras ou trate-os deliberadamente
- Limite as posições aos limites do elemento a cada movimento
- Termine o gesto em touchend e touchcancel
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — um elemento input type=file pode ser criado (apenas criação)

**Limitações:**

- Um manipulador de pressionar dentro de uma lista rolável dispara quando a rolagem começa
- Multitoque precisa de acompanhamento explícito — dedos extras não são gratuitos; nenhuma contagem de toques é afirmada
- UNKNOWN — setPointerCapture, contagem de toques, mouse/teclado na web e pressão de toque
- UNKNOWN — o que acontece ao tocar, comportamento do seletor, leitura de arquivo e limites de tamanho para um elemento input type=file são UNKNOWN

**Erros comuns e correções:**

- Erro: Chamar preventDefault para parar a rolagem
  Correção: Defina touch-action em CSS; o listener touchstart do React é passivo.
- Erro: Esquecer touchcancel
  Correção: Um gesto cancelado deve liberar o estado ou o controle trava.

## § 7 Física e colisões

Corpos, restrições e colisões em nível de capacidade.

### Corpos e colisões do Matter.js

Ilustrativo — não verificado

**O que faz:** Apenas em nível de capacidade — ilustrativo, não verificado. Matter.js é a capacidade nomeada para cair, quicar, empilhar, balançar, ragdolling e rasgar. matter-js NÃO é confirmado como importável — um import de runtime por nome simples falhou com 'Module name does not resolve to a valid URL' (VERIFIED, teste/relato do usuário); um import normal no topo do arquivo é UNKNOWN e nenhum caminho de import é nomeado. Esta entrada descreve apenas conceitos: corpos com posição e velocidade, restrições que unem corpos e eventos de colisão disparados quando corpos se encontram. Nenhuma assinatura de API é afirmada aqui.

**Quando usar:** Quando a diversão é a própria física: torres que empilham, bolas que quicam, cordas que balançam e estruturas que desabam. Se apenas uma coisa cai, a gravidade simples de canvas é mais leve.

```js
// CONCEPTUAL SKETCH - not a verified snippet.
// Verify exact Matter.js signatures before shipping.
//
// world: bodies fall under gravity
// body: a shape with position + velocity
// constraint: a rope / joint joining two bodies
// collision: an event when two bodies meet
//
// loop: step the world once per frame (delta time),
// then write body positions to refs / canvas.
// Keep body counts small on phones.
```

**Parâmetros e retornos:**

- Conceitos: corpos, restrições, colisões — verifique as assinaturas exatas antes de publicar
- Esboço conceitual abaixo, claramente rotulado — não é um trecho verificado
- VERIFIED — import de runtime por nome simples de matter-js falha; UNKNOWN — um import normal no topo do arquivo, nenhum caminho de import nomeado
- Avance o mundo uma vez por quadro com delta time
- Mantenha pequenas as contagens de corpos em telefones

**Limitações:**

- A API exata do Matter.js NÃO é verificada aqui
- Física custa CPU; limite corpos e coloque os ociosos para dormir onde a biblioteca permitir
- Nunca chame setState por passo de física — escreva posições em refs

**Erros comuns e correções:**

- Erro: Enviar o esboço abaixo como API verificada
  Correção: Verifique com a documentação atual do Matter.js primeiro.
- Erro: Simular centenas de corpos em um telefone
  Correção: Menos corpos, formas mais simples e a mesma diversão visível.

## § 8 Áudio, música e voz

Reprodução e som procedural.

### G. Reprodução de áudio — audio.createPlayer

Verificado na documentação do runtime

**O que faz:** Toca áudio embutido: faixas de música licenciadas e sons enviados, por meio de um player controlado com precisão.

**Quando usar:** Música de fundo, efeitos sonoros, sincronização de karaokê e visualizadores guiados pela posição real de reprodução.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const player = await gizmoRuntime.audio.createPlayer({
  source: 'asset://licensed_audio/<id>',
  autoplay: true,
  params: { loop: true, volume: 0.8 },
});

await player.play({ fromMs: 5000 });
await player.pause();
await player.seek(30000);
await player.setParams({ volume: 0.5 });
const status = await player.getStatus();
const off = player.addStatusListener((s) => {}, { intervalMs: 50 });
const offViz = player.addMonitor((d) => {}, { sampleCount: 128, intervalMs: 33 });
await player.stop();
await player.dispose(); // on unmount
```

**Parâmetros e retornos:**

- createPlayer({ source, autoplay?, params? }) — source é asset://audio/<id> ou asset://licensed_audio/<id>
- params: { volume, rate, loop, muted, preservePitch } — todos opcionais
- Declare loop sempre explicitamente: true para música licenciada, false para efeitos
- Player: play({ fromMs? }), pause(), stop(), seek(ms), setParams(), getStatus(), addStatusListener(cb, { intervalMs? }), addMonitor(cb, { sampleCount?, intervalMs? }), dispose()
- Status: { state, positionMs, durationMs, params }
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — AudioContext suspenso ao montar, em execução após um resume() ao carregar sem toque; audível sem toque UNKNOWN
- REPORTED — em um gizmo, os primeiros sons de aterrissagem não tocaram na primeira vez; orientação: retome ao montar e novamente a cada toque
- UNKNOWN — mudo do shell sobre Web Audio e leitura do estado de mudo

**Limitações:**
PART 6 OF 22 of one document. Do not act yet. Reply only 'Got part 6' and wait for the next part.

- DOCUMENTED — no máximo 7 músicas licenciadas diferentes por gizmo (documentos fornecidos)
- UNKNOWN — aplicação real do limite de 7 faixas: um usuário observou mais funcionando quando permitido; não confie em exceder 7
- UNKNOWN — limite de duração por faixa: nenhum verificado
- UNKNOWN — se a contagem é por gizmo, por versão ou por usuário
- UNKNOWN — efeito do mudo do shell sobre Web Audio e leitura do estado de mudo
- Nenhuma faixa acompanha este guia

**Erros comuns e correções:**

- Erro: Esquecer dispose
  Correção: Faça dispose ao desmontar ou o player vaza.
- Erro: Adicionar um botão de mudo
  Correção: O shell fornece mudo. Não adicione outro salvo se solicitado.
- Erro: Exceder 7 faixas licenciadas porque mais funcionou uma vez
  Correção: Trate 7 como o limite documentado; o comportamento em excesso é UNKNOWN e não testado aqui.

### Efeitos sonoros de catálogo versus sons gerados

Ilustrativo — não verificado

**O que faz:** Distinção DOCUMENTED, como orientação das próprias entradas de áudio deste guia: faixas licenciadas são tocadas via gizmoRuntime.audio.createPlayer com source asset://licensed_audio/<id> e loop: true (no máximo 7 faixas licenciadas distintas por gizmo, DOCUMENTED); one-shots enviados são tocados via createPlayer com source asset://audio/<id> e loop: false; sons procedurais são Web Audio escrito à mão (osciladores e ruído). UNKNOWN: qualquer catálogo de efeitos sonoros prontos, como solicitar um, seus limites e se um catálogo existe — não afirmar que existe um catálogo de efeitos sonoros.

**Quando usar:** Ao escolher como um som é produzido: uma faixa licenciada, um one-shot enviado ou um efeito procedural.

```js
// Licensed: createPlayer, asset://licensed_audio/<id>, loop: true (max 7, DOCUMENTED).
// Uploaded one-shot: createPlayer, asset://audio/<id>, loop: false.
// Procedural: hand-written Web Audio, oscillators and noise.
// UNKNOWN: any catalog of ready-made sound effects —
// do not claim a sound-effect catalog exists.
```

**Parâmetros e retornos:**

- DOCUMENTED — faixas licenciadas: createPlayer, asset://licensed_audio/<id>, loop: true
- DOCUMENTED — no máximo 7 faixas licenciadas distintas por gizmo
- DOCUMENTED — one-shots enviados: createPlayer, asset://audio/<id>, loop: false
- DOCUMENTED — sons procedurais: Web Audio escrito à mão, osciladores e ruído
- UNKNOWN — qualquer catálogo de efeitos sonoros prontos
- UNKNOWN — como solicitar um efeito sonoro de catálogo e seus limites
- UNKNOWN — se um catálogo de efeitos sonoros existe

**Limitações:**

- UNKNOWN — se existe um catálogo de efeitos sonoros prontos
- Não afirmar que existe um catálogo de efeitos sonoros
- UNKNOWN — limites de catálogo e como solicitar um

**Erros comuns e correções:**

- Erro: Afirmar que existe um catálogo de efeitos sonoros
  Correção: Nenhum catálogo é verificado; usar faixas licenciadas, envios ou Web Audio.
- Erro: Repetir um one-shot enviado por padrão
  Correção: Envios são one-shots; loop: false, salvo se solicitado.

### Encontrar uma música licenciada por clima ou época — UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — se um prompt pode encontrar uma música licenciada por clima ou época (por exemplo, uma música de época "Florida old folks"), o que o catálogo licenciado cobre e se a busca por clima/época funciona na autoria. Nenhuma API de runtime para buscar no catálogo licenciado é documentada; createPlayer precisa de um asset://licensed_audio/<id> fornecido na autoria. Não prometa uma faixa correta para a época até que a faixa esteja em mãos. A questão do mudo do shell também é UNKNOWN aqui e nas entradas de áudio/som: se o botão de mudo do shell silencia sons de Web Audio (chiado de pewter, crinkle de ASMR) e se um gizmo pode ler o estado de mudo são UNKNOWN.

**Quando usar:** Antes de prometer uma faixa licenciada correspondente a clima ou época, ou afirmar que um som é silenciado pelo mudo do shell.

```js
// UNKNOWN — finding a licensed song by mood or era.
// Finding a licensed song by mood: UNKNOWN.
// Finding a licensed song by era/period: UNKNOWN.
// Licensed catalog coverage: UNKNOWN.
// Any runtime search API for licensed tracks: UNKNOWN.
// Shell mute silences Web Audio sounds: UNKNOWN.
// Reading the shell muted state: UNKNOWN.
// Related: audio, soundcatalog, sound.
```

**Parâmetros e retornos:**

- UNKNOWN — encontrar uma música licenciada por clima
- UNKNOWN — encontrar uma música licenciada por época/período
- UNKNOWN — cobertura do catálogo licenciado
- UNKNOWN — qualquer API de busca em runtime para faixas licenciadas
- DOCUMENTED — createPlayer precisa de asset://licensed_audio/<id>, loop: true, no máximo 7 faixas licenciadas distintas
- UNKNOWN — o mudo do shell silencia sons de Web Audio
- UNKNOWN — ler o estado de mudo do shell
- Orientação — não adicione um botão de mudo; o shell fornece um

**Limitações:**

- UNKNOWN — busca por clima/época, cobertura do catálogo, efeito do mudo do shell sobre Web Audio
- Nenhuma faixa acompanha este guia

**Erros comuns e correções:**

- Erro: Prometer uma música de época antes de encontrá-la
  Correção: A cobertura do catálogo e a busca por clima/época são UNKNOWN.
- Erro: Afirmar que o mudo do shell silencia Web Audio
  Correção: O efeito do mudo do shell sobre Web Audio é UNKNOWN.

### J. Som — Tone.js + Web Audio

Ilustrativo — não verificado

**O que faz:** Duas formas de criar som a partir de código: Tone.js para música e instrumentos, Web Audio para efeitos procedurais curtos. Microfone é apenas um nome de capacidade; nenhum método Pocket, fluxo de permissão ou resultado é documentado — UNKNOWN; toda ação de voz precisa de uma alternativa sem voz.

**Quando usar:** Caixas de ritmo, melodias, música generativa e cada toque, moeda, salto, laser e explosão no meio.

```js
// Web Audio — one short procedural effect.
// Tone.js snippet below is an illustrative pattern.
const ctx = new AudioContext();
const osc = ctx.createOscillator();
const gain = ctx.createGain();
osc.connect(gain);
gain.connect(ctx.destination);
osc.frequency.value = 440;
gain.gain.setValueAtTime(0.2, ctx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.3);
osc.start();
osc.stop(ctx.currentTime + 0.3);

// Tone.js (illustrative): instruments, drums,
// melodies, chords, generative / ambient.
```

**Parâmetros e retornos:**

- Tone.js: instrumentos tocáveis, caixas de ritmo, melodias, acordes, generativo / ambiente — tone NÃO é confirmado como importável: um import de runtime por nome simples falhou com 'Module name does not resolve to a valid URL' (VERIFIED, teste/relato do usuário); um import normal no topo do arquivo é UNKNOWN e nenhum caminho de import é nomeado; o caminho confirmado é Web Audio escrito à mão
- Web Audio: osciladores e ruído para toques, batidas, moedas, saltos, explosões, lasers, motores, assobios, bipes
- UNKNOWN — microfone: apenas um nome de capacidade; nenhum método Pocket, fluxo de permissão ou resultado é documentado; toda ação de voz precisa de uma alternativa sem voz
- Um AudioContext compartilhado, um ganho mestre, envelopes em cada som
- Orientação: retome o AudioContext ao montar e novamente a cada toque
- Início de áudio — DOCUMENTED: createPlayer({ autoplay: true }) é o caminho de autoplay documentado
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — AudioContext está suspenso ao montar e em execução após um resume() chamado ao carregar sem toque

**Limitações:**

- A API exata do Tone.js é ilustrativa aqui — verifique antes de publicar
- Os efeitos devem ser one-shots curtos com envelopes, ou estalam
- Limite a polifonia; regule as repetições
- UNKNOWN — audível sem toque ainda é UNKNOWN — não afirme que som foi ouvido sem toque
- NOT SUPPORTED / UNKNOWN — efeito do botão de mudo do shell sobre Web Audio e qualquer API para ler o estado de mudo do shell: nenhuma API desse tipo nas interfaces fornecidas, portanto um gizmo não deve afirmar que pode ler o estado de mudo

**Erros comuns e correções:**

- Erro: Adicionar um botão de mudo ou volume
  Correção: O shell fornece um. O botão deste guia só controla os pads de demo.
- Erro: Iniciar áudio sem resume
  Correção: Retome o contexto ao montar e a cada toque.

### Entrada de microfone

Ilustrativo — não verificado

**O que faz:** UNKNOWN — apenas capacidade, nenhum método verificado. A entrada de microfone é uma capacidade nomeada que cobre gravação, captura de voz, reconhecimento de fala e processamento de áudio. Nenhum método de microfone, fluxo de permissão ou forma de transcrição/resultado é documentado nas interfaces fornecidas; não invente nenhum.

**Quando usar:** Apenas quando a voz é a interação central. Projete a experiência para continuar funcionando — de forma visível e honesta — quando a permissão for negada ou a capacidade estiver ausente.

```js
// Capability only - NO verified method is claimed.
// Named capabilities:
// - recording
// - voice capture
// - speech recognition
// - audio processing
//
// Design for: granted, denied, unavailable, error.
// Every voice action needs a tap / type alternative.
// Do not invent a permission flow or a method name.
```

**Parâmetros e retornos:**

- UNKNOWN — apenas nomes de capacidade: gravação, captura de voz, reconhecimento de fala, processamento de áudio
- UNKNOWN — nenhum método de microfone é documentado nas interfaces fornecidas
- UNKNOWN — nenhum fluxo de permissão é documentado
- UNKNOWN — nenhuma forma de transcrição/resultado é documentada
- Planeje estados de permissão, negação e erro antes de construir; toda ação de voz precisa de uma alternativa sem voz

**Limitações:**
PART 6 OF 22 of one document. Do not act yet. Reply only 'Got part 6' and wait for the next part.

- DOCUMENTED — no máximo 7 músicas licenciadas diferentes por gizmo (documentos fornecidos)
- UNKNOWN — aplicação real do limite de 7 faixas: um usuário observou mais funcionando quando permitido; não confie em exceder 7
- UNKNOWN — limite de duração por faixa: nenhum verificado
- UNKNOWN — se a contagem é por gizmo, por versão ou por usuário
- UNKNOWN — efeito do mudo do shell sobre Web Audio e leitura do estado de mudo
- Nenhuma faixa acompanha este guia

**Erros comuns e correções:**

- Erro: Esquecer dispose
  Correção: Faça dispose ao desmontar ou o player vaza.
- Erro: Adicionar um botão de mudo
  Correção: O shell fornece mudo. Não adicione outro salvo se solicitado.
- Erro: Exceder 7 faixas licenciadas porque mais funcionou uma vez
  Correção: Trate 7 como o limite documentado; o comportamento em excesso é UNKNOWN e não testado aqui.

### Efeitos sonoros de catálogo versus sons gerados

Ilustrativo — não verificado

**O que faz:** Distinção DOCUMENTED, como orientação das próprias entradas de áudio deste guia: faixas licenciadas são tocadas via gizmoRuntime.audio.createPlayer com source asset://licensed_audio/<id> e loop: true (no máximo 7 faixas licenciadas distintas por gizmo, DOCUMENTED); one-shots enviados são tocados via createPlayer com source asset://audio/<id> e loop: false; sons procedurais são Web Audio escrito à mão (osciladores e ruído). UNKNOWN: qualquer catálogo de efeitos sonoros prontos, como solicitar um, seus limites e se um catálogo existe — não afirmar que existe um catálogo de efeitos sonoros.

**Quando usar:** Ao escolher como um som é produzido: uma faixa licenciada, um one-shot enviado ou um efeito procedural.

```js
// Licensed: createPlayer, asset://licensed_audio/<id>, loop: true (max 7, DOCUMENTED).
// Uploaded one-shot: createPlayer, asset://audio/<id>, loop: false.
// Procedural: hand-written Web Audio, oscillators and noise.
// UNKNOWN: any catalog of ready-made sound effects —
// do not claim a sound-effect catalog exists.
```

**Parâmetros e retornos:**

- DOCUMENTED — faixas licenciadas: createPlayer, asset://licensed_audio/<id>, loop: true
- DOCUMENTED — no máximo 7 faixas licenciadas distintas por gizmo
- DOCUMENTED — one-shots enviados: createPlayer, asset://audio/<id>, loop: false
- DOCUMENTED — sons procedurais: Web Audio escrito à mão, osciladores e ruído
- UNKNOWN — qualquer catálogo de efeitos sonoros prontos
- UNKNOWN — como solicitar um efeito sonoro de catálogo e seus limites
- UNKNOWN — se um catálogo de efeitos sonoros existe

**Limitações:**

- UNKNOWN — se existe um catálogo de efeitos sonoros prontos
- Não afirmar que existe um catálogo de efeitos sonoros
- UNKNOWN — limites de catálogo e como solicitar um

**Erros comuns e correções:**

- Erro: Afirmar que existe um catálogo de efeitos sonoros
  Correção: Nenhum catálogo é verificado; usar faixas licenciadas, envios ou Web Audio.
- Erro: Repetir um one-shot enviado por padrão
  Correção: Envios são one-shots; loop: false, salvo se solicitado.

### Encontrar uma música licenciada por clima ou época — UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — se um prompt pode encontrar uma música licenciada por clima ou época (por exemplo, uma música de época "Florida old folks"), o que o catálogo licenciado cobre e se a busca por clima/época funciona na autoria. Nenhuma API de runtime para buscar no catálogo licenciado é documentada; createPlayer precisa de um asset://licensed_audio/<id> fornecido na autoria. Não prometa uma faixa correta para a época até que a faixa esteja em mãos. A questão do mudo do shell também é UNKNOWN aqui e nas entradas de áudio/som: se o botão de mudo do shell silencia sons de Web Audio (chiado de pewter, crinkle de ASMR) e se um gizmo pode ler o estado de mudo são UNKNOWN.

**Quando usar:** Antes de prometer uma faixa licenciada correspondente a clima ou época, ou afirmar que um som é silenciado pelo mudo do shell.

```js
// UNKNOWN — finding a licensed song by mood or era.
// Finding a licensed song by mood: UNKNOWN.
// Finding a licensed song by era/period: UNKNOWN.
// Licensed catalog coverage: UNKNOWN.
// Any runtime search API for licensed tracks: UNKNOWN.
// Shell mute silences Web Audio sounds: UNKNOWN.
// Reading the shell muted state: UNKNOWN.
// Related: audio, soundcatalog, sound.
```

**Parâmetros e retornos:**

- UNKNOWN — encontrar uma música licenciada por clima
- UNKNOWN — encontrar uma música licenciada por época/período
- UNKNOWN — cobertura do catálogo licenciado
- UNKNOWN — qualquer API de busca em runtime para faixas licenciadas
- DOCUMENTED — createPlayer precisa de asset://licensed_audio/<id>, loop: true, no máximo 7 faixas licenciadas distintas
- UNKNOWN — o mudo do shell silencia sons de Web Audio
- UNKNOWN — ler o estado de mudo do shell
- Orientação — não adicione um botão de mudo; o shell fornece um

**Limitações:**

- UNKNOWN — busca por clima/época, cobertura do catálogo, efeito do mudo do shell sobre Web Audio
- Nenhuma faixa acompanha este guia

**Erros comuns e correções:**

- Erro: Prometer uma música de época antes de encontrá-la
  Correção: A cobertura do catálogo e a busca por clima/época são UNKNOWN.
- Erro: Afirmar que o mudo do shell silencia Web Audio
  Correção: O efeito do mudo do shell sobre Web Audio é UNKNOWN.

### J. Som — Tone.js + Web Audio

Ilustrativo — não verificado

**O que faz:** Duas formas de criar som a partir de código: Tone.js para música e instrumentos, Web Audio para efeitos procedurais curtos. Microfone é apenas um nome de capacidade; nenhum método Pocket, fluxo de permissão ou resultado é documentado — UNKNOWN; toda ação de voz precisa de uma alternativa sem voz.

**Quando usar:** Caixas de ritmo, melodias, música generativa e cada toque, moeda, salto, laser e explosão no meio.

```js
// Web Audio — one short procedural effect.
// Tone.js snippet below is an illustrative pattern.
const ctx = new AudioContext();
const osc = ctx.createOscillator();
const gain = ctx.createGain();
osc.connect(gain);
gain.connect(ctx.destination);
osc.frequency.value = 440;
gain.gain.setValueAtTime(0.2, ctx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.3);
osc.start();
osc.stop(ctx.currentTime + 0.3);

// Tone.js (illustrative): instruments, drums,
// melodies, chords, generative / ambient.
```

**Parâmetros e retornos:**

- Tone.js: instrumentos tocáveis, caixas de ritmo, melodias, acordes, generativo / ambiente — tone NÃO é confirmado como importável: um import de runtime por nome simples falhou com 'Module name does not resolve to a valid URL' (VERIFIED, teste/relato do usuário); um import normal no topo do arquivo é UNKNOWN e nenhum caminho de import é nomeado; o caminho confirmado é Web Audio escrito à mão
- Web Audio: osciladores e ruído para toques, batidas, moedas, saltos, explosões, lasers, motores, assobios, bipes
- UNKNOWN — microfone: apenas um nome de capacidade; nenhum método Pocket, fluxo de permissão ou resultado é documentado; toda ação de voz precisa de uma alternativa sem voz
- Um AudioContext compartilhado, um ganho mestre, envelopes em cada som
- Orientação: retome o AudioContext ao montar e novamente a cada toque
- Início de áudio — DOCUMENTED: createPlayer({ autoplay: true }) é o caminho de autoplay documentado
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — AudioContext está suspenso ao montar e em execução após um resume() chamado ao carregar sem toque

**Limitações:**

- A API exata do Tone.js é ilustrativa aqui — verifique antes de publicar
- Os efeitos devem ser one-shots curtos com envelopes, ou estalam
- Limite a polifonia; regule as repetições
- UNKNOWN — audível sem toque ainda é UNKNOWN — não afirme que som foi ouvido sem toque
- NOT SUPPORTED / UNKNOWN — efeito do botão de mudo do shell sobre Web Audio e qualquer API para ler o estado de mudo do shell: nenhuma API desse tipo nas interfaces fornecidas, portanto um gizmo não deve afirmar que pode ler o estado de mudo

**Erros comuns e correções:**

- Erro: Adicionar um botão de mudo ou volume
  Correção: O shell fornece um. O botão deste guia só controla os pads de demo.
- Erro: Iniciar áudio sem resume
  Correção: Retome o contexto ao montar e a cada toque.

### Entrada de microfone

Ilustrativo — não verificado

**O que faz:** UNKNOWN — apenas capacidade, nenhum método verificado. A entrada de microfone é uma capacidade nomeada que cobre gravação, captura de voz, reconhecimento de fala e processamento de áudio. Nenhum método de microfone, fluxo de permissão ou forma de transcrição/resultado é documentado nas interfaces fornecidas; não invente nenhum.

**Quando usar:** Apenas quando a voz é a interação central. Projete a experiência para continuar funcionando — de forma visível e honesta — quando a permissão for negada ou a capacidade estiver ausente.

```js
// Capability only - NO verified method is claimed.
// Named capabilities:
// - recording
// - voice capture
// - speech recognition
// - audio processing
//
// Design for: granted, denied, unavailable, error.
// Every voice action needs a tap / type alternative.
// Do not invent a permission flow or a method name.
```

**Parâmetros e retornos:**

- UNKNOWN — apenas nomes de capacidade: gravação, captura de voz, reconhecimento de fala, processamento de áudio
- UNKNOWN — nenhum método de microfone é documentado nas interfaces fornecidas
- UNKNOWN — nenhum fluxo de permissão é documentado
- UNKNOWN — nenhuma forma de transcrição/resultado é documentada
- Planeje estados de permissão, negação e erro antes de construir; toda ação de voz precisa de uma alternativa sem voz

**Limitações:**

PART 7 OF 22 of one document. Do not act yet. Reply only 'Got part 7' and wait for the next part.

- UNKNOWN — cada detalhe: método, fluxo de permissão, forma de resultado
- NOT SUPPORTED — nenhum método de microfone suportado é nomeado nas interfaces fornecidas
- Nunca presuma que a permissão foi concedida; nunca presuma que a capacidade existe
- Não invente um fluxo de solicitação de permissão

**Erros comuns e correções:**

- Erro: Inventar um método de microfone para preencher a lacuna
  Correção: Rotule a capacidade e verifique antes de publicar.
- Erro: Inventar um fluxo de permissão de microfone
  Correção: Nenhum método de microfone ou fluxo de permissão é documentado; não invente nenhum.
- Erro: Projetar uma experiência apenas de voz sem fallback
  Correção: Ofereça uma alternativa de toque ou digitação para cada ação de voz.

### Microfone: soprar funciona — sempre enviar um fallback de toque — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026, STRAW MAN) — soprar no microfone funcionou. Nenhum método de microfone, fluxo de permissão ou forma de resultado é afirmado aqui; a entrada de microfone continua apenas como capacidade e UNKNOWN em todos os detalhes. Sempre enviar um fallback de toque. O comportamento de permissão em iOS publicado, Android e web é UNKNOWN.

**Quando usar:** Quando um gizmo usa soprar ou qualquer entrada de microfone como interação, e antes de prometer que funciona em uma superfície publicada.

```js
// REPORTED — blowing into the mic worked in STRAW MAN.
// Always ship a touch fallback.
// No microphone method is claimed here.
// Permission behaviour on published iOS, Android, web: UNKNOWN.
```

**Parâmetros e retornos:**

- REPORTED — soprar no microfone funcionou em STRAW MAN
- Orientação — sempre enviar um fallback de toque para cada ação de microfone
- UNKNOWN — comportamento de permissão de microfone em iOS publicado
- UNKNOWN — comportamento de permissão de microfone no Android
- UNKNOWN — comportamento de permissão de microfone na web
- UNKNOWN — método de microfone, fluxo de permissão e forma de resultado (ver microphone)

**Limitações:**

- UNKNOWN — comportamento de permissão em iOS publicado, Android e web
- UNKNOWN — cada detalhe de método, fluxo de permissão e resultado de microfone
- Nunca projetar uma experiência apenas de microfone

**Erros comuns e correções:**

- Erro: Projetar uma interação apenas de sopro, sem fallback
  Correção: Sempre enviar um fallback de toque; cada ação de voz/sopro precisa de uma alternativa sem voz.
- Erro: Prometer comportamento de permissão de microfone em uma superfície publicada
  Correção: O comportamento de permissão em iOS publicado, Android e web é UNKNOWN.

## § 9 Câmera e microfone

Fábricas de visão e falhas de permissão com elegância.

### H. Captura de câmera — padrão relatado pelo usuário

Ilustrativo — não verificado

**O que faz:** VERIFIED (relatado pelo usuário, de Dash Dancer Drive, medido no iPhone do usuário no editor em 16 Nov 2026) — o padrão de câmera é: navigator.mediaDevices.getUserMedia com facingMode ideal 'user' ou 'environment', um pequeno elemento vídeo com playsInline, muted e autoPlay, um único stream compartilhado, parar suas tracks antes de trocar, um contador de solicitações para ignorar um resultado obsoleto, verificar videoWidth > 0, desenhar em canvas com cover-fit e espelhado para a câmera frontal, e parar tracks ao desmontar. Nada além dessa descrição é afirmado. Os seis nomes de fábricas de visão (createFaceLandmarker, createHandLandmarker, createPersonSegmenter, createHairSegmenter, createPoseLandmarker, createHolisticLandmarker) são DOCUMENTED apenas como nomes; cada detalhe de fábrica é UNKNOWN (ver visiondetail).

**Quando usar:** Pré-visualização ao vivo de câmera desenhada em canvas, troca frontal/traseira e qualquer gizmo de câmera construído sobre o padrão relatado pelo usuário acima. Verifique cada detalhe além desse padrão antes de publicar.

```js
// REPORTED pattern sketch — comments only.
// From the user-reported Dash Dancer Drive pattern.
// navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'user' } } })
// or facingMode: { ideal: 'environment' }.
// A tiny video element with playsInline, muted, autoPlay.
// One shared stream variable; stop its tracks before switching.
// A request counter incremented per request and checked before
// applying a stale result.
// Guard videoWidth > 0 before drawing.
// Draw to canvas cover-fit, mirrored for the front camera.
// Stop all tracks on unmount.
// DOCUMENTED names only: createFaceLandmarker, createHandLandmarker,
// createPersonSegmenter, createHairSegmenter, createPoseLandmarker,
// createHolisticLandmarker.
// UNKNOWN: options, detect, result, mirroring, cost, and close
// for every factory above. No detect/close call is shown here.
```

**Parâmetros e retornos:**

- VERIFIED (relatado pelo usuário, Dash Dancer Drive, editor de iPhone, 16 Nov 2026) — navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'user' } } }) ou ideal 'environment'
- VERIFIED — um pequeno elemento vídeo com playsInline, muted e autoPlay
- VERIFIED — uma única variável de stream compartilhada; pare suas tracks antes de trocar
- VERIFIED — um contador de solicitações incrementado por solicitação e verificado antes de aplicar um resultado obsoleto
- REPORTED — proteja videoWidth > 0 antes de desenhar
- VERIFIED — desenhe em canvas com cover-fit, espelhado para a câmera frontal (scale(-1,1) / translate)
- VERIFIED — pare todas as tracks ao desmontar
- DOCUMENTED — apenas nomes de fábricas: createFaceLandmarker, createHandLandmarker, createPersonSegmenter, createHairSegmenter, createPoseLandmarker, createHolisticLandmarker

**Limitações:**

- UNKNOWN — aparência de permissão negada e forma de erro
- UNKNOWN — disponibilidade frontal/traseira em outros aparelhos
- UNKNOWN — qualquer coisa fora da descrição relatada pelo usuário acima, incluindo cada detalhe de fábrica de visão
- REPORTED — sempre envie um fallback de câmera negada que continue totalmente utilizável; não afirme ancoragem de plano ou oclusão; verifique a direção de condução e de espelhamento na câmera frontal
- UNKNOWN — microfone: apenas nome de capacidade; nenhum método, fluxo de permissão ou resultado é documentado; toda ação de voz precisa de uma alternativa sem voz

**Erros comuns e correções:**

- Erro: Adicionar opções, restrições, códigos de erro ou campos de resultado além da descrição do usuário
  Correção: Use apenas os elementos do padrão acima; todo o resto é UNKNOWN.
- Erro: Copiar um trecho de detect/close de visão de outro lugar como verificado
  Correção: Detalhes de fábrica são UNKNOWN; o código exato de fábrica de Squish Yourself e Pocket Salon não estava acessível a partir deste guia e não é reproduzido aqui.
- Erro: Projetar uma experiência apenas de câmera sem fallback
  Correção: Projete estados negado/indisponível/erro sem inventar códigos de erro e ofereça uma alternativa sem câmera.

### Fábricas de visão — o que NÃO se sabe

Ilustrativo — não verificado

**O que faz:** UNKNOWN — para cada uma das seis fábricas de visão, as opções, a fonte de vídeo, a chamada de detecção, a forma do resultado, o espaço de coordenadas, o espelhamento, o custo por quadro e close()/dispose são todos UNKNOWN. Apenas os nomes/imports das fábricas são DOCUMENTED (ver a entrada de câmera). O código exato das fábricas de visão usado por Squish Yourself e Pocket Salon não estava acessível a partir deste guia e não é reproduzido aqui; não copie um trecho de detect/close de outro lugar como verificado.

**Quando usar:** Leia antes de copiar qualquer trecho de visão: não chame um método detect, não leia um campo de resultado, nem presuma espelhamento ou coordenadas que não estejam documentados.

```js
// Comment-only: every detail below is UNKNOWN.
// createFaceLandmarker: options UNKNOWN, video UNKNOWN,
//   detect call UNKNOWN, result shape UNKNOWN,
//   coordinates UNKNOWN, mirroring UNKNOWN, cost UNKNOWN,
//   methods detectForVideo, detect, setOptions, close exist (VERIFIED, shape only).
// createHandLandmarker: same — all UNKNOWN.
// createPersonSegmenter: same — all UNKNOWN.
// createHairSegmenter: same — all UNKNOWN.
// createPoseLandmarker: same — all UNKNOWN.
// createHolisticLandmarker: same — all UNKNOWN.
// Capturing a frame to canvas/base64: UNKNOWN.
// (No getUserMedia claim is made here.)
```

**Parâmetros e retornos:**

PART 8 OF 22 of one document. Do not act yet. Reply only 'Got part 8' and wait for the next part.

- UNKNOWN — createFaceLandmarker: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN
- UNKNOWN — createHandLandmarker: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN
- UNKNOWN — createPersonSegmenter: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN
- UNKNOWN — createHairSegmenter: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN
- UNKNOWN — createPoseLandmarker: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN
- UNKNOWN — createHolisticLandmarker: opções UNKNOWN, como obtém vídeo UNKNOWN, chamada de detecção UNKNOWN, forma completa do resultado UNKNOWN, coordenadas normalizadas versus pixels UNKNOWN, espelhado ou não UNKNOWN, custo por quadro UNKNOWN, close()/dispose UNKNOWN

**Limitações:**

- UNKNOWN — capturar um quadro para canvas e para base64 além do padrão de câmera relatado pelo usuário na entrada de câmera; tainting UNKNOWN
- UNKNOWN — seleção frontal/traseira, fluxo de permissão e aparência do estado negado além do padrão de câmera relatado pelo usuário
- UNKNOWN — microfone: nenhum método, fluxo de permissão ou resultado é documentado
- O código exato das fábricas de visão usado por Squish Yourself e Pocket Salon não estava acessível a partir deste guia e não é reproduzido aqui

**Erros comuns e correções:**

- Erro: Inventar uma assinatura de detecção
  Correção: Não chame nenhum método detect/close; todas as assinaturas são UNKNOWN.
- Erro: Presumir que as coordenadas são normalizadas ou espelhadas
  Correção: Espaço de coordenadas e espelhamento são UNKNOWN para cada fábrica.

### Falhas de permissão da câmera

Ilustrativo — não verificado

**O que faz:** UNKNOWN — apenas orientação, nenhuma API afirmada. Seus estados são apenas orientação: pedindo, concedido, negado, indisponível, erro. A forma do erro de permissão é UNKNOWN. Projete para esses estados sem inventar um método de câmera ou um código de erro.

**Quando usar:** Todo gizmo de câmera, antes da primeira demo do caminho feliz. O estado de falha faz parte do produto.

```js
// States to design for (guidance only, not an API):
// asking -> granted -> live preview
// asking -> denied -> explain + retry + alternative
// unavailable -> fallback content, never a black box
// error -> readable message, retry control
//
// No camera method is claimed here.
// Permission error shape: UNKNOWN — invent no error codes.
// Close trackers when the view unmounts.
```

**Parâmetros e retornos:**

- Estados (apenas orientação): pedindo, concedido, negado, indisponível, erro
- UI de fallback: explique, ofereça nova tentativa, ofereça uma alternativa sem câmera
- Sempre envie um fallback de câmera negada que continue totalmente utilizável
- Nunca deixe um retângulo preto sem explicação
- Faça dispose e feche trackers quando a visualização de câmera desmontar
- UNKNOWN — forma do erro de permissão; nenhum código de erro é afirmado

**Limitações:**

- UNKNOWN — formas exatas de erro de permissão; nenhum código de erro é afirmado
- Apenas orientação — nenhuma API de câmera é afirmada nesta entrada
- Não prometa um diálogo de sistema ou texto específico

**Erros comuns e correções:**

- Erro: Mostrar um spinner para sempre após a negação
  Correção: Mostre o estado negado com nova tentativa e uma alternativa.
- Erro: Travar com uma câmera indisponível
  Correção: Trate indisponível como um estado normal com conteúdo de fallback.

### Resultados de visão, câmera traseira e salvar foto — UNKNOWN

Ilustrativo — não verificado

**O que faz:** VERIFIED (apenas forma, gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado): createFaceLandmarker retorna um objeto com detectForVideo, detect, setOptions e close. O que a detecção retorna continua UNKNOWN. UNKNOWN — se a câmera traseira (environment) funciona fora do editor e se pressionar longamente um <img> feito a partir do canvas da câmera salva em Fotos no app publicado são todos UNKNOWN. O padrão de câmera relatado pelo usuário (getUserMedia, facingMode user/environment, desenho cover-fit espelhado) é o único padrão de câmera neste guia; ele não responde a nenhuma dessas perguntas. Não construa uma coroa de flores, uma tira de fotos de quatro cortes ou qualquer efeito ancorado na cabeça com base em uma forma de resultado presumida.

**Quando usar:** Antes de construir qualquer filtro ancorado no rosto, recurso de câmera traseira ou tira de fotos compartilhável.

```js
// VERIFIED (shape only) — createFaceLandmarker
// returns detectForVideo, detect, setOptions, close.
// What detection returns: UNKNOWN.
// Result shape, fields, head position: UNKNOWN.
// Coordinates, mirroring, cost: UNKNOWN.
// Rear camera (environment) outside the editor: UNKNOWN.
// Long-press save to Photos in the published app: UNKNOWN.
// Related: camera, visiondetail, copysave.
```

**Parâmetros e retornos:**

- VERIFIED (apenas forma, gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — createFaceLandmarker retorna um objeto com detectForVideo, detect, setOptions e close
- UNKNOWN — o que a detecção retorna, sua forma de resultado, campos e posição da cabeça
- UNKNOWN — coordenadas, espelhamento, custo, close/dispose (ver visiondetail)
- UNKNOWN — câmera traseira (environment) fora do editor
- UNKNOWN — salvar com toque longo em Fotos de um <img> do canvas da câmera no app publicado
- UNKNOWN — diferenças de salvamento com toque longo entre imagens data-URL e imagens de recurso
- Orientação — envie um fallback sem câmera; renderize a imagem pronta em um <img>, nunca a deixe apenas em um canvas

**Limitações:**

- UNKNOWN — cada detalhe de fábrica, comportamento da câmera traseira fora do editor e salvamento com toque longo publicado
- Nenhum trecho de detect/close é mostrado ou afirmado

**Erros comuns e correções:**

- Erro: Colocar uma coroa a partir de um campo de landmark presumido
  Correção: Nenhum campo de resultado é documentado; não invente nenhum.
- Erro: Prometer uma tira de fotos compartilhável na Coreia ou em qualquer lugar
  Correção: O salvamento com toque longo publicado é UNKNOWN; meça primeiro.

## § 10 IA, LLMs e geração

Texto e imagens gerados, chamados com calma e honestidade.

### E. Texto IA — generateText

Verificado na documentação do runtime

**O que faz:** Pede ao runtime que escreva texto a partir de um prompt, opcionalmente com uma imagem anexada. Lento, limitado e vale a pena quando as palavras precisam ser novas.

**Quando usar:** Haicais, histórias, quizzes, provocações, traduções e tudo gerado a partir da entrada do usuário em tempo de execução.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const result = await gizmoRuntime.generateText({
  prompt: 'Write a haiku about the moon',
  // imageData: base64Image, // optional
});

const text = result.text;
```

**Parâmetros e retornos:**

- generateText({ prompt, imageData? }) — imageData é opcional
- VERIFIED (relato do usuário) — generateText aceita imageData como base64 bruto e como URL de dados completa sem erro; a resposta com URL de dados descreveu a imagem, a resposta com base64 bruto não descreveu. Recomende a forma de URL de dados.
- Resolve { text }
- Assíncrono — aguarde sempre

**Limitações:**

- Lento e limitado; nunca chame em loop
- UNKNOWN — tamanho máximo de texto, latência e limites de taxa (ver generate-limits); nenhuma forma de erro/recusa é documentada, portanto trate uma promise rejeitada de forma genérica com try/catch e nova tentativa
- REPORTED — generateText recusou um prompt pedindo que um personagem insultasse a si mesmo e retornou "I can't help with that" como texto normal, não como erro; orientação: mantenha prompts suaves, trate texto de recusa como falha, use fallback para linhas embutidas, chame apenas a partir de um toque
- UNKNOWN — qualquer outro comportamento de imageData é UNKNOWN
- Precisa de estado de carregamento e caminho de erro

**Erros comuns e correções:**

- Erro: Bloquear a UI sem estado de carregamento
  Correção: Mostre carregamento e depois o resultado. A demo abaixo faz exatamente isso.
- Erro: Chamar ao carregar sem interação
  Correção: Gere a partir de um toque, não da montagem.

### F. Imagem IA — generateImage

Verificado na documentação do runtime

**O que faz:** Pede ao runtime que crie uma imagem totalmente nova a partir de um prompt. Poderosa, lenta, limitada e cara — uma ferramenta especialista, não um pincel.

**Quando usar:** Apenas quando o trabalho central do gizmo é transformar a entrada do usuário em tempo de execução em uma imagem nova: criadores de avatares, geradores de cenas, reestilizadores.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const result = await gizmoRuntime.generateImage({
  prompt: 'A watercolor fox asleep on a mossy log',
  targetAspectRatio: '1:1',
  // transparentBackground: true,
});

const url = result.url; // render with an img element
```

**Parâmetros e retornos:**


PART 9 OF 22 of one document. Do not act yet. Reply only 'Got part 9' and wait for the next part.

- generateImage({ prompt, imageData?, targetAspectRatio?, transparentBackground? })
- imageData é um array de imagens base64 para edição
- targetAspectRatio: '1:1' | '16:9' | '9:16' e outros
- Resolve { url } — renderize com um elemento img usando essa url
- VERIFIED — getImageData funciona em uma imagem gerada; uma data URL não contamina o canvas
- VERIFIED — a data URL salva em localStorage foi desenhada novamente após recarregar, portanto não expira; guarde os dados da imagem, não um link
- VERIFIED — uma imagem de 1024 x 1024 tem cerca de 430.000 caracteres; redesenhe menor (por exemplo, 256 x 256) antes de salvar

**Limitações:**

- Lenta, limitada, cara — uma chamada por ação do usuário, nunca em loop
- Apenas '1:1', '9:16', '16:9' são exatos; outras proporções se ajustam à mais próxima
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — transparentBackground funciona: cerca de 80% dos pixels eram totalmente transparentes e apenas 0,42% parcialmente transparentes, portanto as bordas são duras, com pouca suavização; suavize com um contorno ou borda desenhada em código, se necessário
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — a data URL do generateImage salva em localStorage foi desenhada novamente após recarregar, portanto não expira; guarde os dados da imagem, não um link
- VERIFIED — uma imagem de 1024 x 1024 tem cerca de 430.000 caracteres; redesenhe menor (por exemplo, 256 x 256) antes de salvar
- UNKNOWN — tamanhos máximos, latência, limites de taxa e forma de erro/recusa (ver generate-limits)
- Nunca chame ao carregar ou com temporizador

**Erros comuns e correções:**

- Erro: Gerar um logotipo estático
  Correção: Embuta a arte estática como recurso na autoria.
- Erro: Chamar para cada render
  Correção: Um toque, uma chamada, controle desativado até concluir.

### Limites de geração — quase tudo UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — os limites de generateText e generateImage são em grande parte não documentados: tamanhos máximos, latência, limites de taxa e forma de erro/recusa são todos UNKNOWN. VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — a data URL do generateImage salva em localStorage foi desenhada novamente após recarregar, portanto não expira; guarde os dados da imagem, não um link, e nenhum número é inventado aqui. REPORTED — generateText recusou um prompt pedindo que um personagem insultasse a si mesmo e retornou "I can't help with that" como texto normal, não como erro.

**Quando usar:** Antes de prometer um recurso de geração, um prazo ou uma demo que dependa de um limite não documentado.

```js
// UNKNOWN — generateText / generateImage limits.
// No maximum text size, latency, rate limit,
// or error/refusal shape is documented.
// VERIFIED — generateImage URL lifetime: the data URL
// saved to localStorage drew again after a reload,
// so it does not expire; store the image data, not a link.
//
// Call only from a tap. Keep prompts gentle.
// Treat a refusal returned as normal text as a failure
// and fall back to baked lines.
```

**Parâmetros e retornos:**

- UNKNOWN — tamanho máximo de texto do generateText
- UNKNOWN — latência e limites de taxa do generateText
- UNKNOWN — forma de erro/recusa do generateText
- UNKNOWN — tamanhos máximos do generateImage
- UNKNOWN — latência e limites de taxa do generateImage
- UNKNOWN — forma de erro/recusa do generateImage
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — tempo de vida da URL do generateImage: a data URL salva em localStorage foi desenhada novamente após recarregar, portanto não expira; guarde os dados da imagem, não um link
- REPORTED — recusa retornada como texto normal, não como erro
- Orientação: mantenha prompts suaves, trate texto de recusa como falha, use fallback para linhas embutidas, chame apenas a partir de um toque

**Limitações:**

- Nenhum número é inventado para qualquer limite nesta entrada
- Uma promise rejeitada e uma recusa como texto são falhas diferentes — trate ambas

**Erros comuns e correções:**

- Erro: Tratar uma frase de recusa como resposta bem-sucedida
  Correção: Trate texto de recusa como falha e use fallback para linhas embutidas.
- Erro: Chamar geração ao carregar ou em loop
  Correção: Chame apenas a partir de um toque, uma chamada por ação.

### Imagens geradas como sprites

Ilustrativo — não verificado

**O que faz:** VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — transparentBackground funciona: cerca de 80% dos pixels eram totalmente transparentes e apenas 0,42% parcialmente transparentes, portanto as bordas são duras. VERIFIED — getImageData funciona em uma imagem gerada: uma data URL não contamina o canvas. VERIFIED — a data URL salva em localStorage foi desenhada novamente após recarregar, portanto não expira. VERIFIED — uma imagem de 1024 x 1024 tem cerca de 430.000 caracteres, portanto redesenhe menor (por exemplo, 256 x 256) antes de salvar. Guarde os dados da imagem, não um link.

**Quando usar:** Antes de usar uma imagem gerada como sprite, ler seus pixels ou armazenar sua URL para depois.

```js
// VERIFIED — generated images as sprites.
// transparentBackground works: about 80% of pixels
// fully transparent, 0.42% partly, so hard edges.
// VERIFIED — getImageData works on a generated image;
// a data URL does not taint the canvas.
// VERIFIED — the data URL saved to localStorage drew
// again after a reload, so it does not expire.
// VERIFIED — one 1024 x 1024 image is about 430,000
// characters; redraw smaller (for example 256 x 256)
// before saving. Store the image data, not a link.
// Related: aiimage, generate-limits, baked.
```

**Parâmetros e retornos:**

- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — transparentBackground funciona: cerca de 80% dos pixels totalmente transparentes, 0,42% parcialmente transparentes, portanto bordas duras
- VERIFIED — getImageData funciona em uma imagem gerada; uma data URL não contamina o canvas
- VERIFIED — a data URL salva em localStorage foi desenhada novamente após recarregar, portanto não expira; guarde os dados da imagem, não um link
- VERIFIED — uma imagem de 1024 x 1024 tem cerca de 430.000 caracteres; redesenhe menor (por exemplo, 256 x 256) antes de salvar
- VERIFIED (apenas imagens de recurso, teste do editor) — imagem de recurso desenha em canvas, pixels legíveis, (254,2,1) não pixel-exato
- Orientação — um toque, uma chamada; mantenha prompts suaves; use fallback para um sprite embutido

**Limitações:**

- VERIFIED — a transparência tem bordas duras; suavize com um contorno ou borda desenhada em código, se necessário
- VERIFIED — uma data URL salva não expira após recarregar; guarde os dados da imagem, não um link
- Nunca chame ao carregar ou em loop

**Erros comuns e correções:**

- Erro: Salvar apenas a URL e prometer que o traje sobrevive
  Correção: Guarde os dados da imagem (a data URL), redesenhados menores antes de salvar; a data URL salva foi desenhada novamente após recarregar.
- Erro: Presumir que transparente significa bordas suaves de sprite
  Correção: As bordas são duras: cerca de 80% dos pixels totalmente transparentes e apenas 0,42% parcialmente transparentes; suavize com um contorno ou borda desenhada em código, se necessário.

## § 11 Arquivos, recursos e carregamento

Onde vivem os recursos e como o trabalho lento deve parecer.

### Recursos vivem em URLs asset://

Verificado na documentação do runtime

**O que faz:** API Pocket: imagens enviadas, áudio e música licenciada são referenciados por URLs asset:// escritas literalmente no código. Imagens usam asset://image/<id>, envios usam asset://audio/<id> e faixas licenciadas usam asset://licensed_audio/<id>. O build reescreve cada literal para uma fonte buscável.

**Quando usar:** Cada imagem, efeito sonoro e faixa musical incluída. Se acompanha o gizmo, vive em uma URL asset://.

```js
// Images:  asset://image/<id>
// Uploads:  asset://audio/<id>
// Licensed: asset://licensed_audio/<id>
//
// Pass the literal straight to src / createPlayer.
// NEVER build it at runtime, NEVER test its scheme.
//
// Limits: 7 distinct licensed tracks per gizmo (DOCUMENTED);
// real enforcement UNKNOWN — do not rely on exceeding 7.
//
// UNKNOWN: asset:// in CSS url(), as a WebGL texture,
// reading bytes as ArrayBuffer — all UNKNOWN.
```

**Parâmetros e retornos:**

- asset://image/<id> para imagens
- asset://audio/<id> para envios do usuário (one-shots; loop: false)
- asset://licensed_audio/<id> para música (loop: true)
- DOCUMENTED — no máximo 7 faixas licenciadas distintas por gizmo
- UNKNOWN — aplicação real do limite de 7 faixas (ver a entrada de áudio); não confie em exceder 7
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — uma imagem de recurso desenha em canvas com pixels legíveis, sem taint; um quadrado vermelho foi lido como (254, 2, 1), portanto recursos podem não ser pixel-exatos
- UNKNOWN — asset:// em CSS url(), como textura WebGL e leitura de bytes como ArrayBuffer

**Limitações:**

- Apenas literais completos no código são reescritos
- Nunca monte, teste ou transforme uma URL de recurso em tempo de execução
- Nunca permita que usuários mudem URLs de recursos por tweaks de texto
- UNKNOWN — asset:// em CSS url(), como textura WebGL e leitura de bytes como ArrayBuffer

**Erros comuns e correções:**

- Erro: Interpolar um id em uma URL de recurso em tempo de execução
  Correção: Escreva o literal completo; uma string construída não carrega nada.
- Erro: Repetir um one-shot enviado por padrão
  Correção: Envios são one-shots salvo se o usuário pedir repetição.
- PART 10 OF 22 of one document. Do not act yet. Reply only 'Got part 10' and wait for the next part.

### Texturas — suaves, sutis, personagens desenhados em código

Ilustrativo — não verificado

**O que faz:** REPORTED — Pocket gera até 8 texturas em um prompt. Tamanho, formato e tileability são UNKNOWN. Orientação REPORTED: peça texturas suaves e sutis — um build voltou muito movimentado. REPORTED — folhas de sprites de rostos geradas foram inutilizáveis, portanto desenhe personagens em código.

**Quando usar:** Fundos, superfícies e padrões que devem ficar quietos atrás da ação.

```js
// REPORTED — Pocket generates up to 8 textures in one prompt.
// Size, format, and tileability: UNKNOWN.
//
// Ask for gentle, subtle textures.
// Generated face sprite sheets were unusable —
// draw characters in code instead.
```

**Parâmetros e retornos:**

- REPORTED — até 8 texturas em um prompt
- UNKNOWN — tamanho da textura
- UNKNOWN — formato da textura
- UNKNOWN — tileability
- UNKNOWN — se o Pocket pode gerar um panorama largo
- Orientação REPORTED — peça texturas suaves e sutis
- REPORTED — folhas de sprites de rostos geradas foram inutilizáveis; desenhe personagens em código

**Limitações:**

- UNKNOWN — tamanho, formato e tileability
- UNKNOWN — se o Pocket pode gerar um panorama largo
- Uma textura movimentada sobrecarrega o gizmo — mantenha suave e sutil
- Não confie em folhas de sprites de rostos geradas

**Erros comuns e correções:**

- Erro: Pedir uma textura alta e movimentada
  Correção: Peça suave e sutil; um build movimentado precisou ser refeito.
- Erro: Usar uma folha de sprites de rostos gerada
  Correção: Desenhe personagens em código.

### Estados de carregamento para trabalho lento

Verificado na documentação do runtime

**O que faz:** API Pocket + API padrão do navegador (React): trabalho lento — generateText e generateImage — sempre mostra um estado de carregamento, desativa o controle que o dispara até concluir e mostra um erro legível com nova tentativa. A demo de haicai neste guia é o padrão a copiar.

**Quando usar:** Cada chamada assíncrona que o usuário pode esperar: geração, configuração de reprodução e inicialização de câmera.

```js
const [status, setStatus] = useState('ready');

const generate = async () => {
  if (status === 'running') return; // guard
  setStatus('running');
  try {
    const res = await gizmoRuntime.generateText({ prompt });
    setResult(res.text);
    setStatus('complete');
  } catch {
    setStatus('error'); // readable message + retry
  }
};
// <button disabled={status === 'running'}>
```

**Parâmetros e retornos:**

- Estados: ready, running, complete, error — sempre visíveis
- Desative o controle que dispara enquanto estiver em execução
- Capture a rejeição e renderize uma mensagem legível com nova tentativa
- Nunca chame geração ao carregar, com temporizador ou em loop

**Limitações:**

- Geração é lenta e limitada; um spinner sem mensagem não é um estado
- Uma ação do usuário produz no máximo uma chamada de generateImage

**Erros comuns e correções:**

- Erro: Deixar um spinner rodando para sempre em caso de falha
  Correção: Capture, saia do estado de carregamento e mostre nova tentativa.
- Erro: Bloquear toda a interface enquanto espera
  Correção: Mantenha o restante do gizmo utilizável durante o trabalho lento.

### Limite de tamanho do código — UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — se existe um limite máximo de tamanho de código para um gizmo e o que acontece nesse limite. REPORTED apenas, e diferente: uma falha de colagem anterior foi um erro de tipos TypeScript, não de tamanho (ver paste-upload). Colagens grandes podem falhar (ver paste-limit). Colar bem não é um limite de tamanho de código. Um gizmo com muitos mais critters, telas ou sistemas (Bean Ripper) não deve ter a promessa de caber até que um limite de tamanho, se houver, seja medido. Orientação: mantenha uma ideia por gizmo, divida o trabalho grande em menos sistemas e confira os tipos primeiro quando uma colagem falhar.

**Quando usar:** Antes de aumentar um gizmo com muitos personagens, telas ou sistemas e prometer que caberá.

```js
// UNKNOWN — code size limit.
// Top limit on code size: UNKNOWN.
// Behaviour at the limit: UNKNOWN.
// REPORTED (different question): an earlier failure was a types error, not size.
// Large pastes can fail — see paste-limit.
// Paste/upload size limits: UNKNOWN.
// // @ts-nocheck behaviour: UNKNOWN.
// Related: paste-upload, agent-edits, assetsurls.
```

**Parâmetros e retornos:**

- UNKNOWN — limite máximo de tamanho de código
- UNKNOWN — qualquer limite de tamanho de um gizmo com three incluído
- UNKNOWN — comportamento no limite
- REPORTED (pergunta diferente) — uma falha anterior foi um erro de tipos, não de tamanho; colagens grandes podem falhar (ver paste-limit)
- UNKNOWN — limites de tamanho de colagem/envio (ver paste-upload)
- UNKNOWN — comportamento de // @ts-nocheck
- Orientação — uma ideia por gizmo; confira os tipos primeiro em uma falha de colagem

**Limitações:**

- UNKNOWN — qualquer limite de tamanho de código
- UNKNOWN — qualquer limite de tamanho com three incluído
- Uma colagem bem-sucedida não prova que não há limite de tamanho de código

**Erros comuns e correções:**

- Erro: Tratar uma colagem grande bem-sucedida como prova de que não há limite
  Correção: O sucesso da colagem e um limite de tamanho de código são perguntas diferentes.
- Erro: Culpar o tamanho por uma falha de colagem
  Correção: Confira primeiro se há um erro de tipos TypeScript.

### Arte de imagem e música feitas fora do Pocket — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 a 24 Nov 2026) — imagens mostradas como imagens (fundos, cenas) ficam melhores quando feitas fora do Pocket em um tamanho e formato exatos, depois enviadas e colocadas com um prompt que cobre todas as imagens. Texturas aplicadas por código podem ficar a cargo do Pocket. Refira-se às imagens enviadas pelo que elas mostram, não pelo nome do arquivo. Música feita fora do Pocket em uma duração exata pode ser enviada para substituir música feita por código. Limites de envio: UNKNOWN.

**Quando usar:** Quando uma imagem será mostrada como imagem/fundo/cena, ou quando a música precisa ter uma duração exata, antes de prometer que arte feita pelo Pocket ou música feita por código corresponderá.

```js
// REPORTED — picture art (backdrops, scenes): make outside Pocket at an exact size and format, upload, place with one prompt covering every image.
// Refer to uploaded images by what they show, not by file name.
// Code-applied textures: fine to leave to Pocket.
// REPORTED — music made outside Pocket at an exact length can be uploaded to replace code-made music.
// Upload limits for images and audio: UNKNOWN.
```

**Parâmetros e retornos:**

- REPORTED — imagens de imagem (fundos, cenas) ficam melhores quando feitas fora do Pocket em um tamanho e formato exatos, depois enviadas
- REPORTED — coloque imagens enviadas com um prompt que cobre todas as imagens
- REPORTED — texturas aplicadas por código podem ficar a cargo do Pocket
- Orientação — refira-se às imagens enviadas pelo que elas mostram, não pelo nome do arquivo
- REPORTED — música feita fora do Pocket em uma duração exata pode ser enviada para substituir música feita por código
- UNKNOWN — limites de envio de imagens e áudio

**Limitações:**

- UNKNOWN — limites de envio de imagens
- UNKNOWN — limites de envio de áudio
- UNKNOWN — requisitos exatos de tamanho/formato além de "um tamanho e formato exatos" escolhidos fora do Pocket

**Erros comuns e correções:**

- Erro: Pedir ao Pocket para fazer uma imagem de imagem/fundo/cena e esperar que corresponda a uma feita fora
  Correção: Faça a arte de imagem fora do Pocket em um tamanho e formato exatos, envie-a e coloque-a com um prompt que cubra todas as imagens.
- Erro: Referir-se a uma imagem enviada pelo nome do arquivo
  Correção: Refira-se a ela pelo que ela mostra.

### Modelos 3D e rigs: o pacote PNG — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (visto no gizmo Pony Music Video de hyperjoule, uma pônei rigged, versões 1 a 3, 23 Nov a 1 Dez 2026, no editor Pocket no iPhone dela) — o código de um gizmo não pode receber um arquivo de modelo diretamente, então um GLB rigged viaja dentro de uma imagem PNG. A pônei voadora (uma base de pônei rigged comprada, feita no Blender) chegou assim e dança e voa no editor. Como o pacote é feito, fora do Pocket: (a) coloque os arquivos (a pônei usou pony.glb e rig-info.json) em um único payload: um comprimento de manifesto de 4 bytes little-endian, um manifesto JSON listando o nome, o offset e o comprimento de cada arquivo, e depois os arquivos um após o outro; (b) comprima o payload com zlib deflate; (c) coloque um cabeçalho de 16 bytes na frente: as quatro letras PKA1, o comprimento comprimido como um número little-endian de 4 bytes no byte 4, e um CRC-32 do payload comprimido no byte 12; (d) escreva cabeçalho mais payload como bytes R, G, B brutos, linha por linha, nos 1022 x 1022 pixels internos de um PNG de 1024 x 1024 — isso comporta 3.133.452 bytes, cerca de 3 MB após a compressão; (e) cada pixel de dados é totalmente opaco (alfa 255), porque os navegadores pré-multiplicam o alfa, o que altera R, G e B onde o alfa está abaixo de 255; (f) a borda de 1 pixel ao redor dos dados é totalmente transparente (ver a próxima entrada); (g) salve sem perfil de cor (sem chunk ICC ou gAMA), envie ao Pocket como imagem e mantenha sua URL asset://image/ exatamente como o Pocket a fornece. O diagrama abaixo mostra o pacote: um quadrado de 1024 x 1024, uma borda transparente de 1 pixel, uma faixa de cabeçalho PKA1 no canto superior esquerdo e o payload de bytes R, G, B com alfa 255.

PART 11 OF 22 of one document. Do not act yet. Reply only 'Got part 11' and wait for the next part.

**Quando usar:** Ao trazer um modelo 3D rigged para um gizmo por meio de um pacote PNG, antes de presumir que um arquivo de modelo pode ser colado ou enviado diretamente, ou que os pixels enviados são exatos.

```js
// REPORTED — a rigged GLB travels inside a PNG image.
// Payload: 4-byte little-endian manifest length, JSON manifest
// (name, offset, length), then the files back to back.
// Compress with zlib deflate.
// 16-byte header: PKA1, compressed length (4-byte LE at byte 4),
// CRC-32 of the compressed payload (byte 12).
// Header + payload as raw R, G, B bytes into the inner
// 1022 x 1022 pixels of a 1024 x 1024 PNG: 3,133,452 bytes.
// Data pixels: alpha 255. Border: 1 px fully transparent.
// Save with no colour profile (no ICC or gAMA chunk).
```

**Parâmetros e retornos:**

- REPORTED — um GLB rigged viaja dentro de uma imagem PNG; a pônei usou pony.glb e rig-info.json
- Payload — um comprimento de manifesto de 4 bytes little-endian, um manifesto JSON (nome, offset, comprimento por arquivo) e depois os arquivos um após o outro
- Compressão — zlib deflate
- Cabeçalho — 16 bytes: PKA1, comprimento comprimido como número little-endian de 4 bytes no byte 4, CRC-32 do payload comprimido no byte 12
- Layout — cabeçalho mais payload como bytes R, G, B brutos, linha por linha, nos 1022 x 1022 pixels internos de um PNG de 1024 x 1024; 3.133.452 bytes, cerca de 3 MB após a compressão
- Pixels de dados — totalmente opacos, alfa 255; navegadores pré-multiplicam o alfa, o que altera R, G e B onde o alfa está abaixo de 255
- Borda — uma borda totalmente transparente de 1 pixel ao redor dos dados (ver a próxima entrada)
- Salvar — sem perfil de cor (sem chunk ICC ou gAMA); envie ao Pocket como imagem; mantenha a URL asset://image/ exatamente como o Pocket a fornece

**Limitações:**

- UNKNOWN — se o pacote decodifica byte a byte em um gizmo publicado, até ser testado com o checksum (ver a entrada da borda transparente)
- UNKNOWN — o maior modelo que cabe: um pacote de 1024 x 1024 comporta cerca de 3 MB comprimidos; PNGs maiores não testados
- UNKNOWN — exatidão de pixels dos envios em geral (pixels do recurso lidos de volta (254, 2, 1), não exatos, no teste de 16 Nov)

**Erros comuns e correções:**

- Erro: Presumir que um arquivo de modelo pode ser dado a um gizmo diretamente
  Correção: O código de um gizmo não pode receber um arquivo de modelo diretamente; o GLB viaja dentro de um pacote PNG.
- Erro: Escrever pixels de dados com alfa abaixo de 255
  Correção: Navegadores pré-multiplicam o alfa e alteram R, G e B; os pixels de dados devem ter alfa 255.
- Erro: Salvar com perfil de cor
  Correção: Salve sem perfil de cor (sem chunk ICC ou gAMA).

### A borda transparente: por que o pacote precisa continuar PNG — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED — o Pocket disse que publicar um gizmo converte PNGs enviados em JPG, a menos que o PNG tenha uma camada de transparência (alfa), que é mantida como PNG. JPG tem perda e destrói os bytes de um pacote. Um PNG com todos os pixels opacos pode contar como sem transparência, então o pacote da pônei recebeu uma borda totalmente transparente de 1 pixel ao redor dos dados. Os pixels de dados dentro da borda permanecem opacos. Nota do teste de 16 Nov: um recurso vermelho simples foi lido de volta como (254, 2, 1), então nunca confie que um envio opaco permaneça exato. Se o pacote da pônei decodifica byte a byte em um gizmo publicado: UNKNOWN até ser testado com o checksum. "Pocket disse" significa que o próprio chat do Pocket deu a resposta: isso é REPORTED, não VERIFIED.

**Quando usar:** Ao criar um pacote PNG, antes de enviá-lo, e antes de confiar que um gizmo publicado mantém o pacote byte a byte.

```js
// REPORTED (Pocket said) — publishing converts uploaded PNGs
// to JPG, unless the PNG has a transparency (alpha) layer,
// which is kept as PNG. JPG is lossy and destroys a pack.
// Fix: a fully transparent 1-pixel border around the data.
// Data pixels inside the border stay opaque (alpha 255).
// A plain red asset read back as (254, 2, 1) — never trust
// an opaque upload to stay exact.
// Byte-for-byte decoding in a published gizmo: UNKNOWN
// until tested with the checksum.
```

**Parâmetros e retornos:**

- REPORTED (Pocket disse) — publicar converte PNGs enviados em JPG, a menos que o PNG tenha uma camada de transparência (alfa), que é mantida como PNG
- JPG tem perda e destrói os bytes de um pacote
- REPORTED — um PNG com todos os pixels opacos pode contar como sem transparência
- Correção — uma borda totalmente transparente de 1 pixel ao redor dos dados; os pixels de dados dentro da borda permanecem opacos
- REPORTED (teste de 16 Nov) — um recurso vermelho simples foi lido de volta como (254, 2, 1); nunca confie que um envio opaco permaneça exato
- UNKNOWN — se o pacote da pônei decodifica byte a byte em um gizmo publicado, até ser testado com o checksum

**Limitações:**

- UNKNOWN — se o pacote da pônei decodifica byte a byte em um gizmo publicado
- REPORTED, não VERIFIED — a resposta sobre a conversão para JPG veio do próprio chat do Pocket

**Erros comuns e correções:**

- Erro: Enviar um pacote com todos os pixels opacos
  Correção: Dê a ele uma borda totalmente transparente de 1 pixel para que conte como tendo uma camada de transparência.
- Erro: Confiar que um envio opaco permanece exato
  Correção: Um recurso vermelho simples foi lido de volta como (254, 2, 1); confira o CRC-32 após decodificar.

### Decodificando o pacote no gizmo — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (gizmo Pony Music Video, editor Pocket, iPhone, 23 Nov a 1 Dez 2026) — carregue a imagem do pacote, confira seu tamanho e leia os pixels internos com o código abaixo. Depois: confira se os quatro primeiros bytes leem PKA1; leia o comprimento no byte 4 e o CRC-32 no byte 12; confira o CRC-32 e mostre um erro claro se ele não corresponder; descomprima o payload com new DecompressionStream('deflate'); leia o manifesto; fatie cada arquivo por seu offset e comprimento. DecompressionStream('deflate'): REPORTED funcionando no editor.

**Quando usar:** Quando um gizmo precisa desempacotar um pacote PNG em tempo de execução e carregar o GLB que ele traz.

```js
const img = new Image();
img.crossOrigin = 'anonymous';
img.src = 'asset://image/YOUR_PACK_ID'; // the literal URL Pocket gave, never built in code
// after onload: check naturalWidth and naturalHeight are both 1024
const cv = document.createElement('canvas'); cv.width = 1024; cv.height = 1024;
const g = cv.getContext('2d', { willReadFrequently: true });
g.drawImage(img, 0, 0);
const d = g.getImageData(0, 0, 1024, 1024).data;
const rgb = new Uint8Array(1022 * 1022 * 3); let j = 0;
for (let y = 1; y <= 1022; y++) for (let x = 1; x <= 1022; x++) { const i = (y * 1024 + x) * 4; rgb[j++] = d[i]; rgb[j++] = d[i + 1]; rgb[j++] = d[i + 2]; }
// Then: check PKA1, length at byte 4, CRC-32 at byte 12;
// check the CRC-32, show a clear error on mismatch;
// decompress with new DecompressionStream('deflate');
// read the manifest; slice each file by offset and length.
```

**Parâmetros e retornos:**

- Carregue a imagem do pacote com crossOrigin = 'anonymous' e a URL literal asset://image/ que o Pocket forneceu, nunca construída em código
- Após onload: confira se naturalWidth e naturalHeight são ambos 1024
- Desenhe em um canvas de 1024 x 1024 com getContext('2d', { willReadFrequently: true }) e leia getImageData(0, 0, 1024, 1024)
- Leia apenas os pixels internos (x e y de 1 a 1022), pegando R, G, B e pulando o alfa, em um Uint8Array de 1022 * 1022 * 3 bytes
- Confira se os quatro primeiros bytes leem PKA1; leia o comprimento no byte 4 e o CRC-32 no byte 12
- Confira o CRC-32 e mostre um erro claro se ele não corresponder
- Descomprima com new DecompressionStream('deflate') — REPORTED funcionando no editor
- Leia o manifesto; fatie cada arquivo por seu offset e comprimento

**Limitações:**

- REPORTED funcionando apenas no editor; comportamento publicado UNKNOWN
- Uma incompatibilidade de CRC-32 significa que os bytes não sobreviveram — mostre um erro claro, não carregue um modelo corrompido

**Erros comuns e correções:**

- Erro: Ler os pixels da borda como dados
  Correção: Leia apenas os 1022 x 1022 pixels internos; a borda de 1 pixel é transparente.
- Erro: Construir a URL do recurso em código
  Correção: Use a URL literal que o Pocket forneceu, nunca construída em código.
- Erro: Pular a verificação do CRC-32
  Correção: Confira-o e mostre um erro claro se ele não corresponder.

### Envie uma vez, guarde — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (gizmo Pony Music Video, editor Pocket, iPhone, 23 Nov a 1 Dez 2026) — a pônei foi carregada primeiro por meio de um gizmo em branco com seu próprio controle de envio de arquivo (input type=file). Esse gizmo decodificou o pacote e salvou os bytes no IndexedDB (banco de dados pony-viewer-db, store models, chave pony). Builds posteriores carregam o modelo a partir da URL do recurso do pacote ou dessa cópia salva, então o modelo e o rig permanecem nesse gizmo para cada prompt posterior e nunca precisam ser enviados novamente. IndexedDB funciona no editor: REPORTED. Após um relançamento completo e no app publicado: UNKNOWN.

**Quando usar:** Quando um modelo ou rig precisa permanecer em um gizmo ao longo de prompts posteriores sem ser enviado novamente.

PART 12 OF 22 of one document. Do not act yet. Reply only 'Got part 12' and wait for the next part.

```js
// REPORTED — first load through a blank gizmo with its own
// file-upload control (input type=file).
// That gizmo decoded the pack and saved the bytes to
// IndexedDB: database pony-viewer-db, store models, key pony.
// Later builds load the model from the pack's asset URL
// or from that saved copy — never upload it again.
// IndexedDB works in the editor: REPORTED.
// After a full relaunch and in the published app: UNKNOWN.
```

**Parâmetros e retornos:**

- REPORTED — primeiro carregamento por meio de um gizmo em branco com seu próprio controle de envio de arquivo (input type=file)
- REPORTED — esse gizmo decodificou o pacote e salvou os bytes no IndexedDB: banco de dados pony-viewer-db, store models, chave pony
- REPORTED — builds posteriores carregam o modelo a partir da URL do recurso do pacote ou dessa cópia salva
- REPORTED — o modelo e o rig permanecem nesse gizmo para cada prompt posterior e nunca precisam ser enviados novamente
- REPORTED — IndexedDB funciona no editor
- UNKNOWN — IndexedDB após um relançamento completo e no app publicado

**Limitações:**

- UNKNOWN — IndexedDB após um relançamento completo e no app publicado
- Afirme apenas que o modelo permanece nesse gizmo para prompts posteriores

**Erros comuns e correções:**

- Erro: Reenviar o modelo a cada prompt
  Correção: Carregue-o uma vez por meio do gizmo em branco; builds posteriores o carregam da URL do recurso ou da cópia salva.
- Erro: Prometer que a cópia salva sobrevive a um relançamento ou à publicação
  Correção: Isso é UNKNOWN; IndexedDB é REPORTED apenas no editor.

## § 12 Armazenamento e preferências

Um único blob de localStorage e lembrar o que o usuário escolheu.

### L. Persistência

Verificado na documentação do runtime

**O que faz:** VERIFIED — progresso armazenado com o padrão de blob único JSON em localStorage usado por este próprio guia (idioma, preferências de som, contador de joules): pontuações, moedas, melhorias, desbloqueios e conquistas.

**Quando usar:** Clickers, jogos idle, lojas, progressão e tudo que o jogador ficaria triste de perder.

```js
// Persist with localStorage — one JSON blob, one key.
// Wrap every read / write in try/catch.
// NEVER use document.cookie.

const KEY = 'pocket-save-v1'; // VERIFIED pattern used by this guide

function loadSave() {
  try {
    const raw = localStorage.getItem(KEY);
    return raw ? JSON.parse(raw) : null;
  } catch { return null; }
}

function saveGame(state) {
  try {
    localStorage.setItem(KEY, JSON.stringify(state));
  } catch { /* storage full / unavailable */ }
}
```

**Parâmetros e retornos:**

- Padrão VERIFIED usado por este guia: um blob JSON sob uma chave, em localStorage
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — escrita seguida de leitura em localStorage funciona em uma sessão
- Cada leitura e escrita envolvida em try/catch
- Nunca document.cookie
- NOT SUPPORTED — qualquer API de armazenamento gizmoRuntime: nenhuma existe nas interfaces fornecidas

**Limitações:**

- UNKNOWN — se os dados salvos sobrevivem a relançamento ou reinício
- UNKNOWN — comportamento de publicação
- UNKNOWN — escopo por usuário versus por gizmo
- UNKNOWN — limite de tamanho/cota
- UNKNOWN — sessionStorage e IndexedDB
- UNKNOWN — se o armazenamento é compartilhado entre gizmos
- Nunca guarde segredos
- Não salve a cada frame

**Erros comuns e correções:**

- Erro: Salvar a cada frame
  Correção: Salve em eventos significativos e ao pausar.
- Erro: Usar cookies
  Correção: Cookies não funcionam aqui. Só localStorage.
- Erro: Presumir que existe uma API de armazenamento Pocket
  Correção: Nenhuma é documentada; use localStorage e trate escopo/limites como UNKNOWN — teste em um gizmo publicado antes de prometer persistência.

### Lembrar idioma e mudo

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão (localStorage): este guia lembra o próprio idioma e as escolhas de som no mesmo padrão de blob único dos saves de jogo — um blob JSON sob uma chave, cada leitura e escrita em try/catch, lido ao montar, escrito ao mudar.

**Quando usar:** Qualquer preferência que o usuário não deva repetir: idioma, som, tema, dificuldade ou última posição.

```js
// One JSON blob, one key, try/catch everywhere.
const [lang, setLang] = useState(() => {
  try {
    const saved = localStorage.getItem('pocket-guide-lang');
    return saved ?? 'en';
  } catch { return 'en'; }
});

useEffect(() => {
  try { localStorage.setItem('pocket-guide-lang', lang); }
  catch { /* ignore */ }
}, [lang]);
// NEVER document.cookie.
```

**Parâmetros e retornos:**

- Uma chave por assunto, um blob JSON por chave
- Leia de forma preguiçosa no inicializador de useState para que a primeira renderização seja correta
- Escreva em um effect keyed pelo valor
- Nunca document.cookie — não funciona aqui

**Limitações:**

- UNKNOWN — escopo de armazenamento além do padrão de blob único, incluindo sobrevivência após relançamento/reinício, comportamento de publicação e escopo; para o valor de 5 MB, ver L. Persistência
- Nunca guarde segredos
- Uma escrita com falha nunca deve travar o gizmo

**Erros comuns e correções:**

- Erro: Ler armazenamento durante a renderização sem proteção
  Correção: Envolva cada leitura em try/catch; o armazenamento pode lançar erro.
- Erro: Salvar a cada frame
  Correção: Salve em mudança significativa, não por frame.

### Armazenamento publicado — sobrevivência e compartilhamento UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — se o localStorage sobrevive ao fechar e reabrir um gizmo PUBLICADO, se o armazenamento é compartilhado com outros gizmos e se um remix compartilha o armazenamento com o original são todos UNKNOWN. VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — cerca de 5 MB: uma escrita de 5.110 KB teve sucesso e uma escrita de 5.120 KB falhou com QuotaExceededError. VERIFIED — valores, incluindo um de 430.000 caracteres, sobrevivem a um recarregamento no editor. Ainda UNKNOWN: sobrevivência após um relançamento completo e no app publicado, compartilhamento com outros gizmos (o teste encontrou 10 chaves, mais do que escreveu) e compartilhamento com remix. Uma coleção construída durante um dia inteiro não deve ter a sobrevivência prometida até ser medida em um gizmo publicado.

**Quando usar:** Antes de prometer que qualquer coleção, sequência ou traje salvo sobrevive a um relançamento.

```js
// VERIFIED — about 5 MB: 5,110 KB saved,
// 5,120 KB failed with QuotaExceededError.
// VERIFIED — values, including a 430,000-character
// one, survive a reload in the editor.
// Survival after a full relaunch and in the
// published app: UNKNOWN.
// Shared with other gizmos: UNKNOWN (probe found
// 10 keys, more than it wrote).
// Shared with remixes of the same gizmo: UNKNOWN.
// Per-user vs per-gizmo scope: UNKNOWN.
// Related: persistence, platform-table, publishing.
```

**Parâmetros e retornos:**

- UNKNOWN — sobrevivência ao fechar e reabrir um gizmo publicado
- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — cerca de 5 MB: 5.110 KB salvos, 5.120 KB falharam com QuotaExceededError
- VERIFIED — valores, incluindo um de 430.000 caracteres, sobrevivem a um recarregamento no editor
- UNKNOWN — sobrevivência após um relançamento completo e no app publicado
- UNKNOWN — compartilhado com outros gizmos: o teste encontrou 10 chaves, mais do que escreveu
- UNKNOWN — compartilhado com remixes do mesmo gizmo
- UNKNOWN — escopo por usuário versus por gizmo
- VERIFIED — sessionStorage setItem e removeItem funcionam; UNKNOWN — IndexedDB
- VERIFIED (apenas editor) — escrita/leitura em uma sessão
- Orientação — envolva cada leitura/escrita em try/catch, salve em eventos significativos, nunca prometa sobrevivência, mantenha uma contagem visível para que a perda seja óbvia

**Limitações:**

- UNKNOWN — sobrevivência publicada, compartilhamento, escopo de remix
- VERIFIED — tamanho de cerca de 5 MB (ver params)
- Nunca guarde segredos
- Não salve a cada frame

**Erros comuns e correções:**

- Erro: Prometer que uma coleção sobrevive o dia inteiro
  Correção: Meça primeiro em um gizmo publicado; a sobrevivência é UNKNOWN.
- Erro: Presumir que um remix começa com os saves do original
  Correção: O compartilhamento de armazenamento com remix é UNKNOWN.

## § 13 Tweaks

O menu externo de sliders, interruptores, cores, texto e fontes.

### K. Tweaks — gizmoRuntime.tweaks

Verificado na documentação do runtime

**O que faz:** Um menu externo de controles que o agente e os usuários podem arrastar: sliders, interruptores, cores, texto, fontes e enums — lidos ao vivo no componente.

**Quando usar:** Tudo que um usuário ou agente deve ajustar sem editar código: velocidades, cores, rótulos, modos e fontes.

```js
import { gizmoRuntime } from '@gizmo/runtime';
import { useEffect, useRef } from 'react';

const tweaks = gizmoRuntime.tweaks({
  speed: { index: 0, name: 'Speed', type: 'slider',
    value: 30, min: 5, max: 100, step: 1 },
  glow: { index: 1, name: 'Glow', type: 'toggle', value: true },
  ballColor: { index: 2, name: 'Ball', type: 'color', value: '#75F94C' },
  label: { index: 3, name: 'Label', type: 'text',
    value: 'Play', group: 'Play Button' },
  labelFont: { index: 4, name: 'Label Font', type: 'font',
    value: 'quicksand', group: 'Play Button' },
  mode: { index: 5, name: 'Mode', type: 'enum', value: 'calm',
    options: [
      { value: 'calm', name: 'Calm' },
      { value: 'wild', name: 'Wild' },
    ] },
});

// Read with tweaks.speed.useState().
// Copy values to a ref so loops see drags live.
// color and enum ARE included above; font value format is UNKNOWN
// beyond the example-only 'quicksand' value shown.
```

PART 13 OF 22 of one document. Do not act yet. Reply only 'Got part 13' and wait for the next part.

**Parâmetros e retornos:**

- DOCUMENTED — campos de configuração para todos os tipos: { type, value, name?, index?, group? }
- DOCUMENTED — slider: { type, value, min, max, step }
- DOCUMENTED — toggle: { type, value }
- DOCUMENTED — color: { type, value: string hexadecimal }
- DOCUMENTED — text: { type, value: string }
- DOCUMENTED — font: { type, value: string, no grupo PRÓPRIO do elemento de texto }
- DOCUMENTED — enum: { type, value, options: [{ value, name }] }
- DOCUMENTED — index controla a ordenação, name é o rótulo legível, group agrupa entradas
- UNKNOWN — formato do valor de fonte, exceto que o próprio código de exemplo deste guia mostra um valor como 'quicksand' — apenas exemplo, não afirmar que é o único formato
- tweaks.<key>.useState() lê o valor atual

**Limitações:**

- Valores usados fora da renderização devem ser copiados para um ref a cada renderização
- Cada elemento de texto recebe seu próprio tweak de fonte, em seu próprio grupo
- Valores de tweak de fonte são nomes de família resolvidos — aplicar literalmente
- UNKNOWN — formato do valor de fonte além do valor apenas de exemplo no código deste guia

**Erros comuns e correções:**

- Erro: Ler um tweak uma vez em um ref
  Correção: Sincronizar novamente o ref em um effect keyed pelo valor, ou o arrastar não faz nada.
- Erro: Um tweak de fonte para muitos elementos
  Correção: Dar a cada elemento de texto seu próprio tweak de fonte.

## § 14 Rede e dados externos

Não há rede. Esta categoria documenta essa ausência.

### Não há rede

Verificado na documentação do runtime

**O que faz:** API Pocket — limite verificado: não há fetch, scraping, redirecionamentos, sincronização entre aparelhos, navegação para fora do host, iframes, widgets de terceiros, mapas, contatos, e-mail, SMS, biblioteca de fotos, GPS ou informações do telefone, e nenhum feed de dados ao vivo. Esta categoria documenta uma ausência, com clareza.

**Quando usar:** Sempre que uma ideia de recurso precisa do mundo exterior. Redesenhar para viver dentro do cartão em vez de prometer uma conexão que não pode existir.

```js
// There is no network. Verified absence.
//
// NOT available:
// fetch()  scraping  redirects  sync
// iframes  widgets  maps  navigation
// contacts  email  SMS  photos  GPS
// live weather / news / sports feeds
//
// Alternatives: baked assets, generateText,
// or ask the user and design around the answer.
```

**Parâmetros e retornos:**

- Sem fetch() — usar recursos embutidos ou generateText
- Sem GPS — perguntar por um lugar; não detectá-lo
- Sem feeds ao vivo — embutir os dados ou gerá-los em tempo de execução
- Sem navegação — o gizmo nunca sai do host

**Limitações:**

- Esta é uma ausência verificada, não um recurso ausente a contornar
- Sem demo: não há nada honesto a demonstrar

**Erros comuns e correções:**

- Erro: Presumir que fetch funciona e publicar uma tela em branco
  Correção: Projetar sem rede desde o primeiro esboço.
- Erro: Prometer clima, notícias ou placares ao vivo
  Correção: Embutir um instantâneo ou gerar o conteúdo; dizer qual dos dois.

## § 15 Sensores do aparelho e háptica

Movimento, balanço e os cinco estilos hápticos.

### B. Movimento — addMotionListener

Verificado na documentação do runtime

**O que faz:** Transmite a atitude e a gravidade do telefone ao incliná-lo e movê-lo. A permissão é tratada automaticamente.

**Quando usar:** Controles por inclinação, jogos de equilíbrio, parallax e tudo que deve reagir a como o telefone é segurado.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const stop = gizmoRuntime.addMotionListener((event) => {
  const { roll, pitch, yaw } = event.attitude; // radians
  const { x, y, z } = event.gravity; // in G
  // event.interval is in milliseconds
});

stop(); // cleanup
```

**Parâmetros e retornos:**

- addMotionListener(cb) — cb recebe { attitude: { roll, pitch, yaw }, gravity: { x, y, z }, interval }
- Ângulos em radianos; gravidade em G; intervalo em milissegundos
- Retorna uma função de limpeza — chamá-la para parar de ouvir
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — addMotionListener entrega valores; telefone em pé: gravity y cerca de -0.93, pitch cerca de 1.2

**Limitações:**

- Precisa de movimento real; um telefone parado informa números parados
- Os valores variam por aparelho e pela forma de segurar o telefone
- Limpar sempre ao parar e ao desmontar
- UNKNOWN — convenções de sinal dos eixos além dessa única leitura em pé, taxa de atualização e limite de balanço são UNKNOWN

**Erros comuns e correções:**

- Erro: Esquecer a limpeza
  Correção: Guardar a função retornada e chamá-la ao parar e ao desmontar.
- Erro: Atualizar o estado a cada evento
  Correção: Limitar as atualizações. Os eventos de movimento chegam rápido.

### C. Balanço — addShakeListener

Verificado na documentação do runtime

**O que faz:** Dispara um callback quando o telefone é balançado. Sem argumentos, sem configuração — só o balanço.

**Quando usar:** Balançar para embaralhar, balançar para redefinir e surpresas lúdicas que merecem um gesto físico.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const stop = gizmoRuntime.addShakeListener(() => {
  // the phone was shaken
});

stop(); // cleanup
```

**Parâmetros e retornos:**

- addShakeListener(cb) — cb não recebe argumentos
- Retorna uma função de limpeza

**Limitações:**

- Precisa de um balanço real e deliberado
- Pode estar indisponível em alguns aparelhos ou navegadores
- Debounce: um balanço pode disparar mais de uma vez
- UNKNOWN — limite de balanço UNKNOWN; taxa de atualização UNKNOWN

**Erros comuns e correções:**

- Erro: Sem cooldown
  Correção: Adicionar um cooldown de 800 ms para que um balanço seja uma ação.
- Erro: Esquecer a limpeza
  Correção: Chamar a função retornada quando o listener não for mais necessário.

### D. Háptica — performHaptic

Verificado na documentação do runtime

**O que faz:** Uma vibração minúscula com uma sensação nomeada. Cinco estilos, sem controles — o estilo é toda a API.

**Quando usar:** Confirmar um toque, celebrar uma vitória, marcar um erro ou dar presença física a um botão.

```js
import { gizmoRuntime } from '@gizmo/runtime';

gizmoRuntime.performHaptic('light');
// 'light' | 'medium' | 'heavy' | 'soft' | 'rigid'
// returns nothing — there is no intensity parameter
```

**Parâmetros e retornos:**

- performHaptic(style) — style: 'light' | 'medium' | 'heavy' | 'soft' | 'rigid'
- Não retorna nada

**Limitações:**

- Sem parâmetro de intensidade ou duração
- Pode ser silenciosa em aparelhos sem háptica
- UNKNOWN — limite de taxa háptica e comportamento na web; orientação: limitar a taxa de háptica, nunca disparar centenas de uma vez
- UNKNOWN — 10 hápticas heavy com 50 ms de intervalo foram sentidas uma vez, portanto vibrações muito próximas podem se fundir. Orientação: espaçar as hápticas pelo menos 100 a 150 ms
- O uso excessivo embota o efeito — reservar para momentos importantes

**Erros comuns e correções:**

- Erro: Inventar um parâmetro de intensidade
  Correção: Não existe. Escolher o estilo mais próximo.
- Erro: Vibrar a cada render
  Correção: Disparar háptica a partir de eventos, nunca do render.

### Limites hápticos e de movimento — quase tudo UNKNOWN

Ilustrativo — não verificado

**O que faz:** UNKNOWN — limite de taxa háptica e comportamento na web, sinais dos eixos de movimento além de uma leitura em pé, taxa de atualização de movimento e limite de balanço são todos UNKNOWN. Orientação: um cooldown de balanço de 800 ms (orientação, não um limite verificado) e limitação da taxa de háptica. VERIFIED (teste, iPhone no editor, 16 Nov 2026) — uma leitura em pé: gravity y cerca de -0.93, pitch cerca de 1.2.

**Quando usar:** Antes de ajustar sensibilidade de balanço, rajadas hápticas ou controles por inclinação que dependam de um limite ou taxa não documentado.

```js
// UNKNOWN — haptic rate limit, web behaviour,
// motion axis signs beyond one upright reading,
// motion update rate, shake threshold.
//
// Guidance: 800 ms shake cooldown.
// Rate-limit haptics; never fire hundreds at once.
// UNKNOWN — 10 heavy haptics 50 ms apart were felt once,
// so buzzes that come too close may merge. Guidance:
// space haptics at least 100 to 150 ms apart.
```

**Parâmetros e retornos:**

- UNKNOWN — limite de taxa háptica
- UNKNOWN — comportamento háptico na web
- UNKNOWN — sinais dos eixos de movimento além da única leitura em pé
- UNKNOWN — taxa de atualização de movimento
- UNKNOWN — limite de balanço
- Orientação — cooldown de balanço de 800 ms para que um balanço seja uma ação
- Orientação — limitar a taxa de háptica, nunca disparar centenas de uma vez
- UNKNOWN — 10 hápticas heavy com 50 ms de intervalo foram sentidas uma vez, portanto vibrações muito próximas podem se fundir. Orientação: espaçar as hápticas pelo menos 100 a 150 ms
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — leitura em pé: gravity y cerca de -0.93, pitch cerca de 1.2

**Limitações:**

- O cooldown de 800 ms é orientação, não um limite verificado
- Nenhum número de limite de taxa háptica é afirmado
- UNKNOWN — 10 hápticas heavy com 50 ms de intervalo foram sentidas uma vez, portanto vibrações muito próximas podem se fundir. Orientação: espaçar as hápticas pelo menos 100 a 150 ms
- Nenhum número de limite de balanço é afirmado

**Erros comuns e correções:**

- Erro: Disparar centenas de hápticas de uma vez
  Correção: Limitar a taxa de háptica; reservar para momentos importantes.
- Erro: Tratar o cooldown de 800 ms como um limite medido
  Correção: É orientação — o próprio limite é UNKNOWN.

### Háptica heavy rápida e háptica no Android — UNKNOWN

Ilustrativo — não verificado
PART 14 OF 22 of one document. Do not act yet. Reply only 'Got part 14' and wait for the next part.

**O que faz:** UNKNOWN — se disparar háptica heavy rapidamente sofre throttling ou é descartada, e se existe algum feedback háptico no Android. Apenas DOCUMENTED: os cinco nomes de estilo (light, medium, heavy, soft, rigid) e performHaptic(style) não retornando nada, sem parâmetro de intensidade ou duração. Nenhuma taxa, nenhum comportamento no Android e nenhum comportamento na web são afirmados. Orientação: limite a taxa de háptica, dispare apenas a partir de eventos e nunca dispare centenas de uma vez.

**Quando usar:** Antes de construir feedback háptico de disparo rápido ou prometer qualquer sensação no Android.

```js
// UNKNOWN — rapid heavy haptics and Android haptics.
// Rapid heavy haptics throttled or dropped: UNKNOWN.
// Any haptic feedback on Android: UNKNOWN.
// Haptic rate limit: UNKNOWN.
// Haptic behaviour on web: UNKNOWN.
// DOCUMENTED only: five styles, no intensity/duration parameter.
// UNKNOWN — 10 heavy haptics 50 ms apart were felt once,
// so buzzes that come too close may merge. Guidance:
// space haptics at least 100 to 150 ms apart.
// Related: haptics, haptic-motion-limits, shake.
```

**Parâmetros e retornos:**

- UNKNOWN — háptica heavy rápida sofre throttling ou é descartada
- UNKNOWN — qualquer feedback háptico no Android
- UNKNOWN — limite de taxa háptica
- UNKNOWN — comportamento háptico na web
- UNKNOWN — 10 hápticas heavy com 50 ms de intervalo foram sentidas uma vez, portanto vibrações muito próximas podem se fundir. Orientação: espaçar as hápticas pelo menos 100 a 150 ms
- DOCUMENTED — cinco estilos, sem parâmetro de intensidade/duração
- Orientação — limite a taxa; dispare a partir de eventos, nunca do render

**Limitações:**

- UNKNOWN — throttling, comportamento no Android, comportamento na web
- UNKNOWN — 10 hápticas heavy com 50 ms de intervalo foram sentidas uma vez, portanto vibrações muito próximas podem se fundir. Orientação: espaçar as hápticas pelo menos 100 a 150 ms
- A háptica pode ser silenciosa em aparelhos sem ela

**Erros comuns e correções:**

- Erro: Disparar háptica heavy em um loop apertado
  Correção: O throttling é UNKNOWN; limite a taxa e teste.
- Erro: Prometer uma sensação no Android
  Correção: O comportamento háptico no Android é UNKNOWN.

## § 16 Localização e acessibilidade

Dezoito idiomas, contraste, foco e alvos de toque.

### Dezoito idiomas, um guia

Verificado na documentação do runtime

**O que faz:** Orientação da própria implementação deste gizmo: um dicionário de UI por idioma, com cada string visível da interface em dezoito idiomas — inglês, espanhol, francês, alemão, italiano, português brasileiro e europeu, holandês, polonês, russo, ucraniano, turco, árabe, hindi, japonês, coreano e chinês simplificado e tradicional. São 18 códigos de idioma; inglês e português (pt-BR e pt-PT, um único corpo de entrada em português brasileiro partilhado; menus/interface diferem) têm corpos de entrada completos; os outros 15 códigos de idioma (es, fr, de, it, nl, pl, ru, uk, tr, ar, hi, ja, ko, zh-CN, zh-TW) têm títulos traduzidos com corpos de entrada em inglês. O texto das entradas em português é um único corpo em português brasileiro partilhado por pt-BR e pt-PT; os menus diferem. Identificadores de API, código e nomes de parâmetros ficam em inglês em todos os idiomas; apenas a explicação ao redor é traduzida. Oito entradas (paste-limit, microphone-blow, open-questions, live-updates, craft-payoff, craft-materials, content-growth, paste-build) têm corpos completos nos 18 códigos. Onde um corpo de entrada ainda não tem tradução, o texto em inglês é exibido como fallback documentado — nunca uma string vazia, nunca uma chave bruta. A linha de marca do herói "Pocket, Explained." e o subtítulo "A field guide by hyperjoule", bem como o changelog, permanecem em inglês por design.

**Quando usar:** Qualquer gizmo com público além de um idioma. Traduza a interface, nunca o código.

```js
// One dictionary, fallback to English, never blank:
// const UI = { en, es, fr, de, it, 'pt-BR', 'pt-PT', nl, pl, ru, uk, tr, ar, hi, ja, ko, 'zh-CN', 'zh-TW' }; // 18 languages
// const t = (k) => UI[lang]?.[k] ?? UI.en[k] ?? k;
//
// Translate UI strings only.
// API names, code, and parameters stay in English.
// Long labels wrap: min-height 44px, flex-wrap,
// normal white-space - never clip, never truncate.
```

**Parâmetros e retornos:**

- Dicionários de UI para dezoito idiomas, com fallback para inglês
- Idioma lembrado em localStorage sob uma chave versionada; a detecção roda apenas na primeira visita
- Rótulos traduzidos longos quebram em duas linhas — nunca corte, nunca trunque
- Linhas com pelo menos 44px de altura, com flex-wrap e white-space normal
- Árabe usa dir="rtl"; blocos de código ficam dir="ltr"
- A pesquisa corresponde tanto ao texto localizado quanto ao texto em inglês e aos nomes de API
- Texto em coreano: use word-break: keep-all — coreano longo quebra dentro das palavras por padrão (VERIFIED, gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado)

**Limitações:**

- Uma tradução ausente deve usar fallback para inglês, nunca para uma string vazia
- Blocos de código, nomes de fábricas e chaves de tweak nunca são traduzidos
- Corpos de entrada nos outros 15 códigos (es, fr, de, it, nl, pl, ru, uk, tr, ar, hi, ja, ko, zh-CN, zh-TW) estão em inglês, com apenas os títulos traduzidos, exceto oito entradas (paste-limit, microphone-blow, open-questions, live-updates, craft-payoff, craft-materials, content-growth, paste-build), que têm corpos completos nos 18 códigos; inglês e português (pt-BR e pt-PT, um único corpo em português brasileiro partilhado) têm corpos de entrada completos para todas as entradas

**Erros comuns e correções:**

- Erro: Deixar uma string vazia para uma chave não traduzida
  Correção: Use fallback para a string em inglês.
- Erro: Cortar um rótulo longo em alemão ou francês
  Correção: Deixe quebrar; dê espaço para a linha crescer.

### Contraste, foco e alvos de toque

Verificado na documentação do runtime

**O que faz:** Orientação que sintetiza regras verificadas: alto contraste entre texto e fundo, um contorno de foco visível em cada elemento interativo, alvos de toque de 44px e respeito ao movimento reduzido. Este guia usa marfim sobre azul-marinho profundo, contornos de foco em latão e linhas de 44px em todo o guia.

**Quando usar:** Cada tela, cada controle. Acessibilidade é o layout, não uma camada adicionada no fim.

```js
// Visible focus on every control:
// :focus-visible {
//   outline: 1px solid #D9CFA8;
//   outline-offset: 2px;
// }
//
// Minimum tap target: 44px.
// Contrast: #12233A ink on #F7F0DC paper,
// #F7F0DC on #12233A navy.
// Reduced motion: show the settled state.
```

**Parâmetros e retornos:**

- Alvo de toque mínimo: 44px nas duas dimensões
- Foco visível: contorno de latão de 2px com deslocamento
- Contraste: tinta escura sobre papel marfim, marfim sobre azul-marinho
- Movimento reduzido: mostrar o estado final, não a animação

**Limitações:**

- Movimento decorativo nunca deve carregar informação essencial
- Um contorno de foco removido por estética é um bug, não um estilo

**Erros comuns e correções:**

- Erro: Remover contornos com outline: none e sem substituto
  Correção: Manter o estilo :focus-visible em cada controle.
- Erro: Texto cinza sobre fundo movimentado
  Correção: Aumentar o contraste ou simplificar o fundo.

### Áreas seguras

Ilustrativo — não verificado

**O que faz:** Este guia usa env(safe-area-inset-top) no header e env(safe-area-inset-bottom) no drawer — DOCUMENTED-by-use apenas neste guia. UNKNOWN: qualquer API de safe-area do Pocket, se os insets existem em iOS/Android/web publicados e o comportamento em outros shells. Orientação: usar insets env(), nunca fixar uma altura de notch e manter os controles principais afastados das bordas.

**Quando usar:** Todo layout que alcança a borda superior ou inferior do cartão.

```js
// This guide: env(safe-area-inset-top) on the header,
// env(safe-area-inset-bottom) in the drawer.
// DOCUMENTED-by-use in this guide only.
// UNKNOWN: any Pocket safe-area API, insets on
// published iOS/Android/web, behaviour on other shells.
// Never hard-code a notch height.
```

**Parâmetros e retornos:**

- DOCUMENTED-by-use apenas neste guia — env(safe-area-inset-top) no header
- DOCUMENTED-by-use apenas neste guia — env(safe-area-inset-bottom) no drawer
- UNKNOWN — qualquer API de safe-area do Pocket
- UNKNOWN — se os insets existem em iOS/Android/web publicados
- UNKNOWN — comportamento em outros shells
- Orientação — usar insets env(), nunca fixar uma altura de notch
- Orientação — manter os controles principais afastados das bordas

**Limitações:**

- UNKNOWN — qualquer API de safe-area do Pocket
- UNKNOWN — se os insets existem em iOS/Android/web publicados
- UNKNOWN — comportamento em outros shells

**Erros comuns e correções:**

- Erro: Fixar uma altura de notch
  Correção: Usar insets env().
- Erro: Colocar controles principais na borda
  Correção: Manter os controles principais afastados das bordas.

### Modo escuro / aparência do sistema

Ilustrativo — não verificado

**O que faz:** UNKNOWN — se o Pocket expõe um sinal de modo escuro ou de aparência do sistema ou uma API é UNKNOWN. A paleta marfim/azul-marinho deste guia é uma escolha fixa de design, não uma resposta ao sistema. Orientação: escolher uma paleta de alto contraste e mantê-la; não afirmar que segue o tema do sistema.

**Quando usar:** Ao escolher a paleta do gizmo. Escolher uma paleta e mantê-la.

```js
// UNKNOWN: any dark-mode or system-appearance
// signal or API in Pocket.
// This guide's ivory/navy palette is a fixed
// design choice, not a system response.
// Pick one high-contrast palette and keep it;
// do not claim to follow the system theme.
```

PART 15 OF 22 of one document. Do not act yet. Reply only 'Got part 15' and wait for the next part.

**Parâmetros e retornos:**

- UNKNOWN — se o Pocket expõe um sinal de modo escuro
- UNKNOWN — se o Pocket expõe um sinal de aparência do sistema ou uma API
- A paleta marfim/azul-marinho deste guia é uma escolha fixa de design, não uma resposta ao sistema
- Orientação — escolher uma paleta de alto contraste e mantê-la
- Orientação — não afirmar que segue o tema do sistema

**Limitações:**

- UNKNOWN — qualquer sinal de modo escuro ou de aparência do sistema ou API
- Este guia não segue o tema do sistema

**Erros comuns e correções:**

- Erro: Afirmar que o gizmo segue o tema do sistema
  Correção: Nenhum sinal de aparência do sistema é verificado; escolher uma paleta e mantê-la.
- Erro: Trocar de paleta sem um sinal
  Correção: Manter uma paleta de alto contraste.

### Teclado e acessibilidade de foco

Ilustrativo — não verificado

**O que faz:** Orientação que sintetiza regras verificadas já presentes neste guia: um contorno :focus-visible visível, alvos de 44px, Escape fecha o drawer e os menus, o foco retorna ao gatilho e títulos podem receber foco para leitores de tela. UNKNOWN: qualquer API de teclado do Pocket, comportamento de mouse/teclado na web e pressão de toque. Orientação: toda ação alcançável por toque também deve ser alcançável por foco de teclado + Enter/Space onde a web view suportar; nunca remover contornos de foco.

**Quando usar:** Todo controle, menu e drawer do gizmo.

```js
// Visible :focus-visible outline, 44px targets,
// Escape closes drawer/menus, focus returns
// to the trigger, headings focusable.
// UNKNOWN: any Pocket keyboard API, mouse/keyboard
// behaviour on web, touch pressure.
// Never remove focus outlines.
```

**Parâmetros e retornos:**

- Contorno :focus-visible visível em todo controle
- Alvo de toque mínimo: 44px
- Escape fecha o drawer e os menus
- O foco retorna ao gatilho
- Títulos podem receber foco para leitores de tela
- UNKNOWN — qualquer API de teclado do Pocket
- UNKNOWN — comportamento de mouse/teclado na web
- UNKNOWN — pressão de toque
- Orientação — toda ação alcançável por toque também deve ser alcançável por foco de teclado + Enter/Space onde a web view suportar
- Orientação — nunca remover contornos de foco

**Limitações:**

- UNKNOWN — qualquer API de teclado do Pocket
- UNKNOWN — comportamento de mouse/teclado na web
- UNKNOWN — pressão de toque

**Erros comuns e correções:**

- Erro: Remover contornos de foco por estética
  Correção: Nunca remover contornos de foco; manter o estilo :focus-visible.
- Erro: Uma ação apenas por toque, sem caminho de teclado
  Correção: Tornar toda ação de toque alcançável por foco de teclado + Enter/Space onde a web view suportar.

### Público coreano — idioma, Hangul e quebras de linha

Ilustrativo — não verificado

**O que faz:** VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — em um iPhone em inglês, navigator.language, navigator.languages e o locale Intl informam en-US; um telefone coreano e o app publicado: UNKNOWN. VERIFIED — Hangul é exibido sem caixas de glifo ausente na fonte do sistema, em Georgia, em monospace e em um tweak de fonte (dm-sans). Evite monospace para coreano (espaços largos após pontuação). VERIFIED — coreano longo quebra dentro das palavras por padrão; use word-break: keep-all. Reproduções por país: UNKNOWN. Nenhuma API de analytics ou de reproduções por país é documentada neste guia.

**Quando usar:** Antes de prometer um lançamento com coreano em primeiro lugar, um visual de Hangul com tweak de fonte ou números de público por país.

```js
// VERIFIED — on an English iPhone: navigator.language,
// navigator.languages and the Intl locale report en-US;
// a Korean phone and the published app: UNKNOWN.
// VERIFIED — Hangul displays with no missing-glyph boxes
// in the system font, Georgia, monospace and a font
// tweak (dm-sans). Avoid monospace for Korean.
// VERIFIED — long Korean breaks inside words by default;
// use word-break: keep-all.
// Plays by country: UNKNOWN.
// This guide in the editor only: reads navigator.language,
// remembers language, includes Korean UI strings.
// Related: fourlang, contrast, rememberprefs.
```

**Parâmetros e retornos:**

- VERIFIED (gizmo de teste, iPhone, editor Pocket, 21 Nov 2026 — não o app publicado) — em um iPhone em inglês, navigator.language, navigator.languages e o locale Intl informam en-US
- UNKNOWN — leituras de idioma em um telefone coreano e no app publicado
- VERIFIED — Hangul é exibido sem caixas de glifo ausente na fonte do sistema, em Georgia, em monospace e em um tweak de fonte (dm-sans)
- Orientação — evite monospace para coreano (espaços largos após pontuação)
- VERIFIED — coreano longo quebra dentro das palavras por padrão; use word-break: keep-all
- UNKNOWN — reproduções por país; nenhuma API de analytics / reproduções por país é documentada
- Este guia (apenas editor) — lê navigator.language/languages, lembra o idioma, inclui strings de UI em coreano
- Orientação — traduza apenas strings de UI; mantenha nomes de API/código em inglês; deixe rótulos longos quebrarem; nunca mostre uma string vazia

**Limitações:**

- UNKNOWN — leituras de idioma em um telefone coreano e no app publicado, e reproduções por país
- Nenhuma API de analytics é afirmada

**Erros comuns e correções:**

- Erro: Presumir que o gizmo publicado abre automaticamente em coreano
  Correção: O comportamento publicado de navigator.language é UNKNOWN; em um iPhone em inglês, as leituras informam en-US.
- Erro: Prometer contagens de reproduções por país
  Correção: Nenhuma API de reproduções por país é documentada.
- Erro: Usar monospace para texto em coreano
  Correção: Evite monospace para coreano: espaços largos aparecem após pontuação.
- Erro: Deixar coreano longo quebrar dentro das palavras
  Correção: Use word-break: keep-all.

## § 17 Compartilhar e exportar

Só o verificado: copiar e salvar com toque longo em uma imagem.

### Copiar e salvar, com honestidade

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão: nenhuma API Pocket de compartilhamento ou exportação verificada existe nas interfaces documentadas, portanto este guia documenta apenas o verificado ou padrão. A cópia na área de transferência usa navigator.clipboard.writeText com fallback de textarea, exatamente como os botões de cópia deste guia fazem. Salvar uma imagem é o comportamento padrão de toque longo sobre um elemento img renderizado na web view.

**Quando usar:** Quando o usuário quer guardar texto ou uma imagem pronta. Copiar texto com o padrão da área de transferência; deixar um img renderizado ser salvo com toque longo — não inventar um método de compartilhamento.

```js
// Clipboard copy with fallback (standard browser API):
async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch {
    const ta = document.createElement('textarea');
    ta.value = text;
    document.body.appendChild(ta);
    ta.select();
    document.execCommand('copy');
    document.body.removeChild(ta);
    return true;
  }
}
// Save: long-press a rendered <img>. No share API exists.
```

**Parâmetros e retornos:**

- navigator.clipboard.writeText(text) com fallback de execCommand
- VERIFIED (medido em iPhone no editor, 16 Nov 2026) — navigator.clipboard.writeText sem toque falha com NotAllowedError; chamar apenas a partir de um toque
- VERIFIED (teste) — apenas criação: um elemento input type=file pode ser criado; toque, seletor, leitura e limites de tamanho UNKNOWN
- Feedback de cópia: mudar o rótulo do botão para “Copied” brevemente
- img renderizado com pointer-events habilitado para salvar com toque longo
- Nenhuma API de compartilhamento é afirmada — nenhuma é documentada

**Limitações:**

- Nenhuma API Pocket de compartilhamento/exportação verificada existe nas interfaces documentadas
- Um canvas não recebe menu de toque longo — renderizar a imagem pronta em um img
- O acesso à área de transferência pode falhar; o fallback ainda deve tentar
- UNKNOWN — se o fallback de execCommand funciona sem toque; o fallback não corrige uma chamada sem gesto
- UNKNOWN — diferenças de salvamento com toque longo entre imagens data-URL e imagens de recurso

**Erros comuns e correções:**

- Erro: Inventar um método de compartilhamento
  Correção: Não afirmar nenhum. Copiar e salvar com toque longo são as opções honestas.
- Erro: Adicionar um botão de download que ninguém pediu
  Correção: O toque longo na imagem é o caminho de salvamento; manter a tela limpa.

## § 18 Desempenho e otimização

Mantenha 60 fps no telefone sem esgotar a bateria.

### Mantenha 60 fps no telefone

Verificado na documentação do runtime

**O que faz:** Orientação que sintetiza limites verificados: refs em vez de estado por quadro, um único loop de animação, eventos de movimento limitados, partículas e polifonia limitadas, players e listeners liberados, e shaders ou 3D só onde valem o custo de bateria.

**Quando usar:** Sempre que o gizmo se move, soa ou brilha continuamente. Desempenho é um recurso que o usuário sente na mão e na bateria.

```js
// Keep 60fps on a phone:
// - refs, never setState per frame
// - one rAF loop, delta-timed, cancelled on cleanup
// - throttle motion events (~90ms)
// - cap particles (120) and polyphony
// - dispose players, close trackers, remove listeners
// - no shadowBlur / blur filter per frame
// - canvas backing store capped at DPR 2
// - pause work when the page is hidden
```

**Parâmetros e retornos:**

PART 16 OF 22 of one document. Do not act yet. Reply only 'Got part 16' and wait for the next part.

- Um loop rAF, com delta time, cancelado na limpeza
- Eventos de movimento limitados (cerca de 90ms neste guia)
- Partículas limitadas (120 aqui); polifonia limitada; repetições limitadas
- VERIFIED (teste, iPhone no editor, 16 Nov 2026) — WebGL, WebGL2, Web Worker e OffscreenCanvas 2d estão disponíveis, como contexto para trabalho de desempenho; nenhum número de desempenho afirmado
- Fazer dispose de players, fechar trackers, remover listeners ao desmontar
- DOCUMENTED — gizmos com gráficos pesados são construídos em níveis de qualidade; ver quality-tiers

**Limitações:**

- shadowBlur e filtros de blur por quadro sobrecarregam telefones de entrada
- Blur de backdrop sobre conteúdo animado re-aplica blur a cada quadro — usar translucidez sólida
- Backing stores de canvas limitados a devicePixelRatio 2

**Erros comuns e correções:**

- Erro: Um canvas ou bitmap novo por partícula
  Correção: Pintar muitos sprites em um canvas; reciclar um pool fixo.
- Erro: Deixar uma cena 3D rodando atrás de uma tela estática
  Correção: Pausar ou reduzir o trabalho quando oculto ou ocioso.

### Níveis de qualidade para gizmos com gráficos pesados — DOCUMENTED

Verificado na documentação do runtime

**O que faz:** DOCUMENTED (regra de build de hyperjoule, ainda não medida em um telefone): qualquer gizmo com cena 3D ou WebGL, bloom, muitas partículas ou muitas texturas é construído em pelo menos três níveis de qualidade (alto, médio, baixo). Ele escolhe um nível inicial a partir do que o telefone informa (devicePixelRatio, navigator.hardwareConcurrency, navigator.deviceMemory, WebGL2, MAX_TEXTURE_SIZE, nome da GPU), cada leitura dentro de try/catch, com médio como fallback. Depois ele cronometra os quadros e desce uma coisa de cada vez quando eles ficam lentos: pós-processamento primeiro, depois escala de renderização, depois densidade e depois distância de desenho. Mudar de nível nunca reinicia o gizmo, e o nível mais baixo mantém o mesmo estilo de arte e as mesmas texturas.

**Quando usar:** Qualquer gizmo com cena 3D ou WebGL, bloom, muitas partículas ou muitas texturas — antes de prometer gráficos pesados suaves em todos os telefones.

```js
// DOCUMENTED build rule — not yet measured on a phone.
// At least three tiers: high, medium, low.
// Starting tier from capability reads, each in try/catch,
// medium as fallback:
// devicePixelRatio, navigator.hardwareConcurrency,
// navigator.deviceMemory, WebGL2, MAX_TEXTURE_SIZE, GPU name.
// Frame timing steps down one thing at a time:
// post-processing, render scale, density, draw distance.
// Changing tier never restarts the gizmo.
// Lowest tier keeps the same art style and textures.
```

**Parâmetros e retornos:**

- DOCUMENTED — pelo menos três níveis de qualidade: alto, médio, baixo
- DOCUMENTED — nível inicial escolhido a partir de devicePixelRatio, navigator.hardwareConcurrency, navigator.deviceMemory, WebGL2, MAX_TEXTURE_SIZE, nome da GPU
- DOCUMENTED — cada capacidade lida dentro de try/catch, com médio como fallback
- DOCUMENTED — a cronometragem dos quadros desce uma coisa de cada vez quando os quadros ficam lentos
- DOCUMENTED — ordem de descida: pós-processamento primeiro, depois escala de renderização, depois densidade, depois distância de desenho
- DOCUMENTED — mudar de nível nunca reinicia o gizmo
- DOCUMENTED — o nível mais baixo mantém o mesmo estilo de arte e as mesmas texturas

**Limitações:**

- DOCUMENTED (regra de build, ainda não medida em um telefone) — nenhum número de taxa de quadros é afirmado para qualquer nível ou aparelho
- UNKNOWN — taxa de quadros do bloom em um telefone (ver open-questions)
- UNKNOWN — se algum nível é suficiente em telefones mais antigos ou no Android

**Erros comuns e correções:**

- Erro: Uma única qualidade fixa para todos os telefones
  Correção: Construa níveis alto, médio e baixo e desça uma coisa de cada vez.
- Erro: Reiniciar o gizmo para mudar a qualidade
  Correção: Mudar de nível nunca reinicia o gizmo; mantenha o mesmo estilo de arte e as mesmas texturas no nível mais baixo.

## § 19 Depuração e tratamento de erros

Estados visíveis, redefinições e o que não pôde ser verificado.

### Metodologia de teste — como as medições foram feitas

Verificado na documentação do runtime

**O que faz:** Medições VERIFIED foram feitas com um gizmo de teste em um iPhone no editor Pocket em 16 Nov 2026: window/visualViewport 440x629, 100vh = 629 = altura raiz, alturas em porcentagem colapsam, escrita/leitura de localStorage em uma sessão, AudioContext suspenso e depois em execução após resume() sem toque, WebGL/WebGL2/Web Worker/OffscreenCanvas 2d disponíveis, writeText da área de transferência sem toque falhando com NotAllowedError, criação apenas de input type=file, movimento em pé com gravity y cerca de -0.93 / pitch cerca de 1.2, pixels de recursos legíveis, mas (254,2,1) não pixel-exato, imageData de generateText em base64 bruto e data URL, imports de bibliotecas por nome simples falhando. Uma segunda rodada, um iPhone, editor Pocket, 21 Nov 2026, cobriu tamanho e recarregamento de armazenamento, sessionStorage, câmera frontal a 30 fps e orientação, forma de createFaceLandmarker, data URL de generateImage, transparência, leituras de pixels, estilos hápticos, leituras de idioma, Hangul e o user agent. Como medir novamente: usar a leitura da demo FrameCheck, uma div de teste 100vh e a demo de movimento no próprio aparelho/superfície, e registrar aparelho, superfície (pré-visualização do editor versus iOS/Android/web publicados) e data com cada número. UNKNOWN: todos os outros aparelhos e superfícies.

**Quando usar:** Antes de citar qualquer número deste guia e ao medir em um novo aparelho ou superfície.

```js
// VERIFIED — probe gizmo, one iPhone, Pocket editor, 16 Nov 2026.
// 440x629 window/visualViewport; 100vh = 629 = root height.
// Re-measure: FrameCheck readout, a 100vh test div,
// and the motion demo on your own device/surface.
// Record device, surface, and date with every number.
// UNKNOWN: every other device and surface.
```

**Parâmetros e retornos:**

- VERIFIED — gizmo de teste, um iPhone, editor Pocket, 16 Nov 2026
- VERIFIED — window/visualViewport 440x629; 100vh = 629 = altura raiz
- VERIFIED — alturas em porcentagem colapsam
- VERIFIED — escrita/leitura de localStorage em uma sessão
- VERIFIED — AudioContext suspenso, depois em execução após resume() sem toque
- VERIFIED — WebGL/WebGL2/Web Worker/OffscreenCanvas 2d disponíveis
- VERIFIED — writeText da área de transferência sem toque falha com NotAllowedError
- VERIFIED — criação apenas de input type=file
- VERIFIED — movimento em pé: gravity y cerca de -0.93, pitch cerca de 1.2
- VERIFIED — pixels de recursos legíveis, mas (254,2,1) não pixel-exato
- VERIFIED — imageData de generateText: base64 bruto e data URL
- VERIFIED — imports de bibliotecas por nome simples falhando
- VERIFIED — terceira rodada de teste: um iPhone, editor Pocket, 29 Nov 2026: three r187 compilou e desenhou um cubo girando; addons apenas importados
- REPORTED — perguntado diretamente ao Pocket em 29 Nov 2026, o Pocket respondeu "not documented" sobre se three compila, qual versão, se addons importam, limites de tamanho, texturas tileable e panoramas; teste com um gizmo de teste em vez de perguntar
- VERIFIED — segunda rodada de teste: um iPhone, editor Pocket, 21 Nov 2026
- VERIFIED — a segunda rodada cobriu tamanho e recarregamento de armazenamento, sessionStorage, câmera frontal a 30 fps e orientação, forma de createFaceLandmarker, data URL de generateImage, transparência, leituras de pixels, estilos hápticos, leituras de idioma, Hangul e o user agent
- Como medir novamente — leitura da demo FrameCheck, uma div de teste 100vh e a demo de movimento no próprio aparelho/superfície
- Registrar aparelho, superfície (pré-visualização do editor versus iOS/Android/web publicados) e data com cada número
- UNKNOWN — todos os outros aparelhos e superfícies

**Limitações:**

- UNKNOWN — todos os outros aparelhos e superfícies
- Um iPhone, uma sessão de editor, uma data — não generalizar

**Erros comuns e correções:**

- Erro: Citar um número de teste sem aparelho, superfície e data
  Correção: Registrar aparelho, superfície e data com cada número.
- Erro: Presumir que outro aparelho corresponde ao teste
  Correção: Medir novamente com a leitura do FrameCheck e a demo de movimento.

### Estados: pronto, em execução, concluído, erro

Verificado na documentação do runtime

**O que faz:** Orientação das próprias demos deste guia: cada demo interativa mostra um de quatro estados visíveis, oferece redefinir, protege toques repetidos enquanto está em execução e envolve chamadas de armazenamento e geração em try/catch. Um usuário nunca deve se perguntar se algo aconteceu.

**Quando usar:** Cada botão que faz trabalho lento, falível ou repetível: geração, escuta de movimento, salvamento e reprodução.

```js
// Four visible states, one pill, one reset:
// type Status = 'ready' | 'running' | 'complete' | 'error';
//
// const run = async () => {
//   if (status === 'running') return; // guard repeats
//   setStatus('running');
//   try { await work(); setStatus('complete'); }
//   catch { setStatus('error'); } // show retry
// };
// <button onClick={reset}>Reset</button>
```

**Parâmetros e retornos:**

- Pílula de status: ready / running / complete / error, sempre visível
- Proteção: ignorar toques enquanto o status está running
- Controle de redefinição retorna a demo para ready
- try/catch em torno de leituras/escritas de localStorage e chamadas de geração

**Limitações:**

- Um estado de erro sem nova tentativa é um beco sem saída
- Um estado em execução sem caminho de volta prende o usuário

**Erros comuns e correções:**


PART 17 OF 22 of one document. Do not act yet. Reply only 'Got part 17' and wait for the next part.

- Erro: Sem proteção contra toques repetidos
  Correção: Um toque, uma ação; desativar ou ignorar enquanto estiver em execução.
- Erro: Engolir erros em silêncio
  Correção: Mostrar o estado de erro e a correção, em palavras simples.

### Apêndice de limites e “não verificado”

Ilustrativo — não verificado

**O que faz:** O que este guia não pôde verificar, dito com clareza. Não verificado não é o mesmo que impossível — significa: confira antes de publicar. (12) Pacotes PNG e modelos rigged — ver as entradas do pacote PNG, da borda transparente, da decodificação, de envio único, do GLTFLoader e de personagens rigged: se um pacote PNG decodifica byte a byte em um gizmo publicado, IndexedDB após um relançamento completo e no app publicado, o maior modelo que cabe (um pacote de 1024 x 1024 comporta cerca de 3 MB comprimidos; PNGs maiores não testados), outros loaders (DRACOLoader, KTX2Loader) e tocar os próprios clipes de animação de um GLB com AnimationMixer são todos UNKNOWN. (1) Opções e formas de retorno exatas das fábricas de câmera — ver as entradas de câmera e visiondetail para o padrão de captura de câmera relatado pelo usuário, métodos de microfone, usos de URLs de recursos e comportamento de visibilidade/desmontagem. (2) API exata do Tone.js — ver a entrada de som para autoplay/mudo de Web Audio e a entrada haptic-motion-limits para limites hápticos e de movimento. (3) APIs exatas de Matter.js, p5.js e React Three Fiber — ver as entradas graphics, shaders3d, matter e canvas2d para o contrato de tamanho do cartão além de um aparelho, limites de geração e limites de colagem/envio. (4) Detalhes de escopo de armazenamento além do padrão de blob único — ver as entradas persistence e rememberprefs para aplicação de músicas licenciadas, regras de publicação e tela preta. O padrão de captura de câmera na entrada de câmera é apenas o padrão relatado pelo usuário. (5) Câmera traseira e resultados de detecção de rosto — ver a entrada vision-photo: qual câmera é usada e o que um resultado de rosto contém são UNKNOWN. (6) Taxa de quadros WebGL, bloom e imports no topo do arquivo — ver a entrada imports-perf: three r187 compila a partir de um import normal no topo do arquivo (VERIFIED, 29 Nov 2026); a taxa de quadros em telefones, se o bloom realmente renderiza, outros addons e se um import normal no topo do arquivo de p5, matter-js ou tone funciona são UNKNOWN. (11) Bloom, outros addons de three, limite de tamanho do gizmo com three incluído, tamanho em pixels de texturas tileable e panoramas — ver a entrada open-questions: todos UNKNOWN. (7) Mudo do shell versus Web Audio e espaçamento de hápticas rápidas — ver as entradas sound, audio e haptic-android: se o mudo do shell afeta Web Audio e como hápticas rápidas muito próximas são sentidas são UNKNOWN. (8) Armazenamento após um relançamento completo e no app publicado, e idioma do aparelho em telefones não ingleses — ver as entradas persistence, storage-published e korean-audience: a sobrevivência após um relançamento completo e no app publicado, e qual idioma do aparelho é informado em telefones não ingleses, são UNKNOWN. (9) Salvar uma imagem no Fotos com toque longo — ver as entradas copysave e vision-photo: quais imagens salvam e diferenças entre imagens data-URL e de recurso são UNKNOWN. (10) Limite de colagem e por que as primeiras colagens falham, e limites de envio de imagens e áudio — ver as entradas paste-limit, paste-upload e code-size: o limite exato de colagem, por que as primeiras colagens falham e os limites de envio de imagens e áudio são UNKNOWN; uma colagem de um gizmo inteiro de cerca de 234.000 caracteres falhou com "file is now too big" (REPORTED), e uma falha anterior foi um erro de tipos TypeScript, não de tamanho (REPORTED).

**Quando usar:** Leia antes de prometer a um cliente, um prazo ou uma demo que dependa de uma assinatura não verificada.

```js
// Unverified is not the same as impossible.
// It means: check before you ship.
//
// Not verified here:
// - camera factory options / return shapes
// - Tone.js exact API
// - Matter.js / p5.js / R3F exact APIs
// - storage scope details
```

**Parâmetros e retornos:**

- Opções e formas de retorno exatas das fábricas de câmera
- API exata do Tone.js
- APIs exatas de Matter.js, p5.js e React Three Fiber
- Detalhes de escopo de armazenamento além do padrão de blob único
- UNKNOWN — se um pacote PNG decodifica byte a byte em um gizmo publicado
- UNKNOWN — IndexedDB após um relançamento completo e no app publicado
- UNKNOWN — o maior modelo que cabe (um pacote de 1024 x 1024 comporta cerca de 3 MB comprimidos; PNGs maiores não testados)
- UNKNOWN — outros loaders (DRACOLoader, KTX2Loader)
- UNKNOWN — tocar os próprios clipes de animação de um GLB com AnimationMixer
- UNKNOWN — disponibilidade da câmera traseira e resultados de detecção de rosto: qual câmera é usada e o que um resultado de rosto contém
- UNKNOWN — taxa de quadros WebGL em telefones, se o bloom (UnrealBloomPass) realmente renderiza e se imports no topo do arquivo de p5, matter-js e tone funcionam (three r187 a partir de um import no topo do arquivo é VERIFIED — ver imports-perf)
- UNKNOWN — outros addons de three, qualquer limite de tamanho com three incluído, tamanho em pixels de texturas tileable e um panorama largo
- UNKNOWN — se o mudo do shell afeta Web Audio e como hápticas rápidas muito próximas são sentidas
- UNKNOWN — se o armazenamento sobrevive a um relançamento completo do app e no app publicado, e qual idioma do aparelho é informado em telefones não ingleses
- UNKNOWN — salvar uma imagem no Fotos com toque longo: quais imagens salvam e diferenças entre imagens data-URL e de recurso
- UNKNOWN — o limite de colagem e por que as primeiras colagens falham, e limites de envio de imagens e áudio

**Limitações:**

- Este guia não inventa nada para preencher uma lacuna
- Se uma assinatura não está rotulada como verificada, tratá-la como pergunta, não como resposta
- Regras de publicação e causas e correções de tela preta são UNKNOWN — ver as entradas publishing e blankcard

**Erros comuns e correções:**

- Erro: Publicar um trecho ilustrativo como fato
  Correção: Verificar com a documentação atual das fábricas primeiro.
- Erro: Tratar não verificado como impossível
  Correção: Confira e depois decida. A capacidade pode muito bem existir.

### Glossário de erros — erros relatados e correções

Ilustrativo — não verificado

**O que faz:** REPORTED — erros com correções. (a) Glifos de símbolos renderizam como emoji — correção: desenhar ícones em código. (b) Código colado substituído por uma reescrita — correção: com a linha de colagem estrita na entrada 'Como o Pocket constrói a partir de uma colagem'. (c) Primeiro som silencioso — correção: retomar ao montar e ao pressionar. (d) Overflow de layout — correção: com dimensionamento 100vh. (e) Um gizmo de teste só pôde ser removido com o botão voltar. Tela preta e 'something went wrong', e regras de publicação, capa, remix e conteúdo, são UNKNOWN.

**Quando usar:** Quando algo parece errado e é preciso primeiro a correção relatada, antes de inventar uma nova explicação.

```js
// REPORTED errors and fixes — see the entry body.
// Symbol glyphs as emoji: draw icons in code.
// Pasted code replaced by a rewrite: strict-paste instruction.
// Silent first sound: resume on mount and on press.
// Layout overflow: size with 100vh.
//
// Black screen, 'something went wrong', publishing,
// cover, remix, and content rules: UNKNOWN.
```

**Parâmetros e retornos:**

- REPORTED — glifos de símbolos renderizam como emoji; correção: desenhar ícones em código
- REPORTED — código colado substituído por uma reescrita; correção: linha de colagem estrita na entrada "Como o Pocket constrói a partir de uma colagem"
- REPORTED — primeiro som silencioso; correção: retomar ao montar e ao pressionar
- REPORTED — overflow de layout; correção: dimensionar com 100vh, nunca com pixels fixos
- REPORTED — um gizmo de teste só pôde ser removido com o botão voltar
- UNKNOWN — tela preta
- UNKNOWN — regras de publicação, capa, remix e conteúdo

**Limitações:**

- UNKNOWN — causas e correções de tela preta e 'something went wrong'
- UNKNOWN — regras de publicação, capa, remix e conteúdo; declaradas apenas dentro desta entrada e do apêndice
- Nenhum código de erro é inventado aqui

**Erros comuns e correções:**

- Erro: Inventar um código de erro para uma falha
  Correção: Nenhum código de erro é afirmado; usar a correção relatada ou conferir primeiro.
- Erro: Publicar um glifo que renderiza como emoji
  Correção: Desenhar ícones em código.

### Colar e enviar — colagens grandes podem falhar

Ilustrativo — não verificado

**O que faz:** REPORTED — uma falha anterior foi um erro de tipos TypeScript, não de tamanho. Colagens grandes podem falhar; ver a entrada paste-limit. Limites de tamanho e // @ts-nocheck são UNKNOWN. Formato de edição pequena: texto antigo e depois texto novo, citados exatamente, com o id da entrada.

**Quando usar:** Ao colar um arquivo inteiro ou pedir uma edição pequena em um gizmo existente.

```js
// REPORTED — an earlier failure was a TypeScript types error, not size.
// Large pastes can fail — see paste-limit.
// Size limits and // @ts-nocheck: UNKNOWN.
//
// Small-edit format: old text, then new text,
// quoted exactly, with the entry id.
```

**Parâmetros e retornos:**

- REPORTED — uma falha anterior foi um erro de tipos TypeScript, não de tamanho
- Colagens grandes podem falhar — ver paste-limit
- UNKNOWN — limites de tamanho de colagem/envio
- UNKNOWN — // @ts-nocheck
- Formato de edição pequena: texto antigo, depois texto novo, citados exatamente, com o id da entrada

**Limitações:**


PART 18 OF 22 of one document. Do not act yet. Reply only 'Got part 18' and wait for the next part.

- UNKNOWN — limites de tamanho
- UNKNOWN — comportamento de // @ts-nocheck
- Um erro de tipos não é um erro de tamanho — conferir os tipos primeiro

**Erros comuns e correções:**

- Erro: Culpar o tamanho por uma falha de colagem
  Correção: Conferir primeiro se há um erro de tipos TypeScript.
- Erro: Citar o texto antigo de forma imprecisa em uma edição pequena
  Correção: Citar o texto antigo exatamente, depois o texto novo, com o id da entrada.

### Limite de colagem — colagens grandes falham — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026, Trading Post) — uma colagem de gizmo inteiro com cerca de 234.000 caracteres falhou com "file is now too big". Dividir o kit em dois prompts funcionou. O limite exato e se ele conta caracteres, bytes ou tokens é UNKNOWN. REPORTED — cerca de 195.000 caracteres também falharam (FUR REAL, 24 Nov). REPORTED — cerca de 103.000 caracteres entraram. Orientação — cole o gizmo em inglês primeiro e depois adicione os idiomas em pequenas atualizações no lugar.

**Quando usar:** Antes de colar um arquivo de gizmo grande inteiro em um único prompt, ou de prometer que um kit grande será colado de uma vez.

```js
// REPORTED — a whole-gizmo paste of about 234,000 characters
// failed with "file is now too big".
// Splitting the kit into two prompts worked (Trading Post).
// Exact limit UNKNOWN; unit (characters, bytes, tokens) UNKNOWN.
// Guidance: split a large kit into two prompts.
```

**Parâmetros e retornos:**

- REPORTED — uma colagem de gizmo inteiro com cerca de 234.000 caracteres falhou com "file is now too big"
- REPORTED — dividir o kit em dois prompts funcionou (Trading Post)
- REPORTED — cerca de 195.000 caracteres também falharam (FUR REAL, 24 Nov)
- REPORTED — cerca de 103.000 caracteres entraram
- Orientação — cole o gizmo em inglês primeiro e depois adicione os idiomas em pequenas atualizações no lugar
- UNKNOWN — o limite exato de colagem
- UNKNOWN — se o limite conta caracteres, bytes ou tokens
- Orientação — dividir um kit grande em dois prompts quando uma colagem de arquivo inteiro falhar com "file is now too big"
- Orientação — conferir primeiro se há um erro de tipos TypeScript quando uma colagem falhar por outro motivo (ver paste-upload)

**Limitações:**

- UNKNOWN — limite exato de colagem
- UNKNOWN — se a unidade é caracteres, bytes ou tokens
- REPORTED — cerca de 195.000 caracteres também falharam e cerca de 103.000 caracteres entraram; nenhum dos dois estabelece o limite exato
- Uma colagem bem-sucedida não prova que não há limite de tamanho de código (ver code-size)

**Erros comuns e correções:**

- Erro: Colar um kit inteiro muito grande em um único prompt e presumir que caberá
  Correção: Dividir o kit em dois prompts; a divisão funcionou para Trading Post.
- Erro: Presumir que o limite é conhecido
  Correção: O limite exato e sua unidade são UNKNOWN.

### Edições do agente — diga “use this code exactly”

Ilustrativo — não verificado

**O que faz:** REPORTED — Pocket uma vez reconstruiu um arquivo colado como sua própria reescrita, portanto uma colagem de arquivo inteiro precisa da instrução explícita 'use this code exactly, do not rewrite'. O que o agente muda por conta própria além disso é UNKNOWN.

**Quando usar:** Cada colagem de arquivo inteiro. Dizer a instrução explicitamente; não presumir que o arquivo será usado como está.

```js
// Forward this code to the code agent exactly as written, in full. Do not summarize it, describe it or write a brief from it. The code agent must replace the whole source with it character for character.
// REPORTED — Pocket once rebuilt a pasted file
// as its own rewrite. A whole-file paste needs the
// explicit instruction: 'use this code exactly,
// do not rewrite'.
//
// What the agent changes on its own beyond that: UNKNOWN.
```

**Parâmetros e retornos:**

- Forward this code to the code agent exactly as written, in full. Do not summarize it, describe it or write a brief from it. The code agent must replace the whole source with it character for character.
- Os prompts "Please try again" e "This is not my code" também trazem esta linha.
- REPORTED — Pocket uma vez reconstruiu um arquivo colado como sua própria reescrita
- Instrução de colagem estrita: 'use this code exactly, do not rewrite'
- UNKNOWN — o que o agente muda por conta própria além disso

**Limitações:**

- UNKNOWN — o que o agente muda por conta própria além da reescrita relatada
- Uma colagem de arquivo inteiro sem a instrução pode voltar reescrita

**Erros comuns e correções:**

- Erro: Colar um arquivo inteiro sem instrução
  Correção: Adicionar 'use this code exactly, do not rewrite'.
- Erro: Presumir que o agente não mudou nada
  Correção: O que muda além da reescrita é UNKNOWN — conferir o resultado.

### Como o Pocket constrói a partir de uma colagem

Ilustrativo — não verificado

**O que faz:** REPORTED, o próprio chat do Pocket, perguntado em 24 Nov 2026: o chat não coloca o código colado no gizmo em si. Ele escreve um brief para um agente de código separado. O agente de código vê o código colado palavra por palavra somente se o chat o encaminhar na íntegra; caso contrário, ele constrói a partir do resumo do chat. É por isso que builds colados voltam como reescritas, e por isso "Please try again" e "This is not my code" ajudam.

**Quando usar:** Antes de colar código e esperar que ele seja usado exatamente, e quando um build colado volta reescrito.

```js
// Forward this code to the code agent exactly as written, in full. Do not summarize it, describe it or write a brief from it. The code agent must replace the whole source with it character for character.
// Chat writes a brief for a separate code agent.
// The code agent sees pasted code verbatim only if forwarded in full.
// Otherwise it builds from the summary.
// That is why pasted builds come back as rewrites.
// That is why 'Please try again' / 'This is not my code' help.
```

**Parâmetros e retornos:**

- REPORTED — o chat não coloca o código colado no próprio gizmo
- REPORTED — o chat escreve um brief para um agente de código separado
- REPORTED — o agente de código vê o código colado palavra por palavra somente se o chat o encaminhar na íntegra
- REPORTED — caso contrário, o agente de código constrói a partir do resumo do chat
- Orientação — coloque a linha de encaminhamento no topo de cada colagem de arquivo inteiro, na íntegra.
- Orientação — "Please try again" e "This is not my code" ajudam porque pedem que o código colado exato seja encaminhado/usado

**Limitações:**

- REPORTED — isto é o que o próprio chat do Pocket disse em 24 Nov 2026; nenhum detalhe interno do sistema de build além disso é afirmado
- UNKNOWN — se alguma colagem específica foi encaminhada na íntegra

**Erros comuns e correções:**

- Erro: Colar código sem instrução de encaminhamento e esperar que seja usado literalmente
  Correção: Coloque a linha exata de colagem estrita no topo, na íntegra.
- Erro: Presumir que uma reescrita significa que o código foi rejeitado
  Correção: Ele pode ter sido construído a partir de um resumo; peça que o código exato seja encaminhado.

### Primeira colagem recusada — tente de novo — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED: um build de colagem estrita costuma falhar na primeira vez e passar após uma segunda mensagem. Por que a primeira tentativa falha: UNKNOWN.

**Quando usar:** Quando um build de colagem estrita falha na primeira vez, antes de reescrever o código ou presumir que ele foi rejeitado.

```js
// Please try again. Use the code I pasted in my last message exactly as written. Do not rewrite it, shorten it or build your own version.
// Forward this code to the code agent exactly as written, in full. Do not summarize it, describe it or write a brief from it. The code agent must replace the whole source with it character for character.
```

**Parâmetros e retornos:**

- REPORTED — um build de colagem estrita costuma falhar na primeira vez e passar após uma segunda mensagem
- Prompt, exatamente: "Please try again. Use the code I pasted in my last message exactly as written. Do not rewrite it, shorten it or build your own version."
- UNKNOWN — por que a primeira tentativa falha

**Limitações:**

- UNKNOWN — por que a primeira tentativa falha
- Uma segunda mensagem não é garantia; confira o resultado caractere por caractere

**Erros comuns e correções:**

- Erro: Reescrever o código após a primeira falha
  Correção: Envie o prompt exato acima e confira o resultado.
- Erro: Presumir que a primeira falha significa que o código foi rejeitado
  Correção: Por que a primeira tentativa falha é UNKNOWN; tente de novo com o prompt exato.

### O Pocket criou a própria versão — isto não é meu código — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED: envie "This is not my code." Diga para descartar a versão dele e substituir todo o código-fonte pelo arquivo colado, caractere por caractere, mudando apenas uma linha que impeça a compilação e dizendo qual linha e por quê. Tentar de novo e depois Not my code geralmente produz o build exato. Gizmos que entregam código aos jogadores para colar dão a eles os dois prompts e dizem que cada passo é necessário.

**Quando usar:** Quando um build colado volta como a própria reescrita do Pocket em vez do arquivo colado.

```js
// Forward this code to the code agent exactly as written, in full. Do not summarize it, describe it or write a brief from it. The code agent must replace the whole source with it character for character.
// This is not my code.
```

**Parâmetros e retornos:**

PART 19 OF 22 of one document. Do not act yet. Reply only 'Got part 19' and wait for the next part.

- REPORTED — envie "This is not my code."
- Orientação — diga para descartar a versão dele e substituir todo o código-fonte pelo arquivo colado, caractere por caractere
- Orientação — ele só pode mudar uma linha que impeça a compilação, e deve dizer qual linha e por quê
- REPORTED — Tentar de novo e depois Not my code geralmente produz o build exato
- Orientação — gizmos que entregam código aos jogadores para colar dão a eles os dois prompts e dizem que cada passo é necessário

**Limitações:**

- UNKNOWN — se alguma colagem específica foi encaminhada na íntegra
- A única mudança permitida é uma linha que impeça a compilação, com a linha e o motivo informados

**Erros comuns e correções:**

- Erro: Aceitar a própria versão do Pocket como o build colado
  Correção: Envie "This is not my code." e exija uma substituição caractere por caractere.
- Erro: Dar aos jogadores apenas um dos dois prompts
  Correção: Dê a eles os dois prompts e diga que cada passo é necessário.

### Tabela de plataformas — editor medido, o resto UNKNOWN

Ilustrativo — não verificado

**O que faz:** Uma tabela de recursos do runtime por superfície. Apenas a coluna do editor de iPhone tem valores medidos; cada célula de iOS publicado / Android / Web é marcada UNKNOWN. Colunas: Pré-visualização do editor / iOS publicado / Android / Web.

**Quando usar:** Antes de prometer comportamento em uma superfície que não foi medida.

```js
// Platform table — see the entry body.
// Only the iPhone editor column has measured values.
// Every Published iOS / Android / Web cell is UNKNOWN.
// Do not ship on an assumed cell.
```

**Parâmetros e retornos:**

- Dimensionamento — Pré-visualização do editor: VERIFIED 440 x 629 (um iPhone, 16 Nov 2026) | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- localStorage — Pré-visualização do editor: VERIFIED cerca de 5 MB; sobrevive a recarregamento | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- AudioContext — Pré-visualização do editor: VERIFIED suspenso ao montar, em execução após um resume() | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- WebGL — Pré-visualização do editor: VERIFIED WebGL/WebGL2 disponível | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Área de transferência — Pré-visualização do editor: VERIFIED writeText sem toque falha com NotAllowedError | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Movimento — Pré-visualização do editor: VERIFIED leitura em pé, gravity y cerca de -0.93, pitch cerca de 1.2 | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Câmera — Pré-visualização do editor: VERIFIED câmera frontal a 30 fps; vídeo 480 x 640 vs track 640 x 480 | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- generateText / generateImage — Pré-visualização do editor: VERIFIED generateImage retorna uma data URL PNG em base64; a transparência funciona; pixels legíveis | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Tweaks — Pré-visualização do editor: DOCUMENTED schema | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Háptica — Pré-visualização do editor: VERIFIED os cinco estilos disparam | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN
- Microfone — Pré-visualização do editor: REPORTED soprar funcionou (STRAW MAN) | iOS publicado: UNKNOWN | Android: UNKNOWN | Web: UNKNOWN

**Limitações:**

- Apenas a coluna do editor de iPhone tem valores medidos
- Cada célula de iOS publicado / Android / Web é UNKNOWN
- Não publicar com base em uma célula presumida

**Erros comuns e correções:**

- Erro: Presumir que uma superfície publicada se comporta como o editor
  Correção: A célula diz UNKNOWN — medir primeiro.
- Erro: Ler uma linha da tabela como promessa
  Correção: Apenas a coluna do editor é medida.

### Publicação, capa, remix e regras de conteúdo

Ilustrativo — não verificado

**O que faz:** UNKNOWN — o fluxo de publicação, os requisitos de capa, as regras de remix e as regras de conteúdo são todos UNKNOWN. REPORTED apenas: um gizmo de teste só pôde ser removido com o botão voltar. Orientação: conferir a interface atual de publicação do Pocket antes de prometer qualquer coisa, manter uma cópia do código fora do Pocket e não afirmar um tamanho ou formato de capa.

**Quando usar:** Antes de prometer uma data de publicação, uma capa, um remix ou uma regra de conteúdo.

```js
// UNKNOWN: publishing flow, cover requirements,
// remix rules, and content rules.
// REPORTED only: a probe gizmo could only be
// removed with the back button.
// Check the current Pocket publishing UI before
// promising anything; keep a copy of the source
// outside Pocket; claim no cover size/format.
```

**Parâmetros e retornos:**

- UNKNOWN — fluxo de publicação
- UNKNOWN — requisitos de capa; não afirmar tamanho ou formato de capa
- UNKNOWN — regras de remix
- UNKNOWN — regras de conteúdo
- REPORTED — um gizmo de teste só pôde ser removido com o botão voltar
- Orientação — conferir a interface atual de publicação do Pocket antes de prometer qualquer coisa
- Orientação — manter uma cópia do código fora do Pocket

**Limitações:**

- UNKNOWN — fluxo de publicação, requisitos de capa, regras de remix e regras de conteúdo
- Nenhum tamanho ou formato de capa é afirmado aqui
- A remoção com o botão voltar é REPORTED apenas, de um gizmo de teste

**Erros comuns e correções:**

- Erro: Prometer um tamanho ou formato de capa
  Correção: Não afirmar nenhum; conferir a interface atual de publicação.
- Erro: Manter a única cópia dentro do Pocket
  Correção: Manter uma cópia do código fora do Pocket.

### Atualizar gizmos ativos — enviar atualizações no lugar — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026) — envie alterações de um gizmo ativo como atualizações no lugar, nunca como um arquivo substituto. Aumente a versão da chave de save e transfira os saves antigos para a nova versão. REPORTED: o Pocket resiste a grandes substituições. Dê a gizmos populares um prompt de atualização para que novo conteúdo possa ser adicionado.

**Quando usar:** Sempre que um gizmo publicado for alterado depois que os jogadores já salvaram.

```js
// REPORTED — send changes to a live gizmo as in-place updates,
// never as a replacement file.
// Bump the version on the save key and carry old saves
// over to the new version (migrate them).
// Whether saves survive a live update, and whether
// followers see it was updated: UNKNOWN (see open-questions).
```

**Parâmetros e retornos:**

- REPORTED — envie alterações como atualizações no lugar, nunca como um arquivo substituto
- REPORTED: o Pocket resiste a grandes substituições. Dê a gizmos populares um prompt de atualização para que novo conteúdo possa ser adicionado.
- Orientação — aumente a versão da chave de save
- Orientação — transfira os saves antigos para a nova versão (migre-os)

**Limitações:**

- UNKNOWN — se os saves do jogador sobrevivem a uma atualização ao vivo e se os seguidores veem que ele foi atualizado (ver open-questions)

**Erros comuns e correções:**

- Erro: Substituir o arquivo inteiro de um gizmo ativo
  Correção: Envie uma atualização no lugar e migre os saves antigos.

### Cartão em branco: solução passo a passo

Ilustrativo — não verificado

**O que faz:** Uma lista ordenada, toda orientação, sem códigos de erro inventados. Seguir em ordem quando um gizmo exibe um cartão em branco.

**Quando usar:** Quando um gizmo renderiza em branco e nenhum erro é exibido.

```js
// Blank-card checklist, in order:
// 1) FrameCheck readout and 100vh sizing
// 2) Types error (REPORTED paste failure cause)
// 3) Strict-paste instruction used
// 4) One handler per element; no setState per frame
// 5) AudioContext resume; storage try/catch
// 6) Re-measure on the device
// Black screen / 'something went wrong': UNKNOWN.
```

**Parâmetros e retornos:**

- 1) Conferir a leitura do FrameCheck e o dimensionamento 100vh
- 2) Conferir se há um erro de tipos (causa REPORTED de falha de colagem)
- 3) Conferir se a instrução de colagem estrita foi usada
- 4) Conferir um manipulador por elemento e nenhum setState por quadro
- 5) Conferir o resume do AudioContext e o try/catch de armazenamento
- 6) Medir novamente no aparelho
- UNKNOWN — causas e correções de tela preta e de 'something went wrong'

**Limitações:**

- UNKNOWN — causas e correções de tela preta
- UNKNOWN — causas e correções de 'something went wrong'
- Nenhum código de erro é inventado aqui

**Erros comuns e correções:**

- Erro: Pular para uma nova explicação antes de conferir a lista
  Correção: Seguir a lista em ordem.
- Erro: Inventar um código de erro para o cartão em branco
  Correção: Nenhum código de erro é afirmado; conferir os passos e medir novamente.

### Perguntas em aberto (24 nov 2026)

Ilustrativo — não verificado

**O que faz:** UNKNOWN — vinte e seis perguntas em aberto para o Pocket, de builds reais de hyperjoule, 22 a 24 Nov 2026, mais as perguntas do teste de 29 Nov 2026. Nenhuma resposta a qualquer uma delas é afirmada nesta entrada. Cada pergunta é UNKNOWN até ser medida ou documentada. REPORTED — perguntado diretamente ao Pocket em 29 Nov 2026, o Pocket respondeu "not documented" sobre se three compila, qual versão, se addons importam, limites de tamanho, texturas tileable e panoramas; teste com um gizmo de teste em vez de perguntar.

**Quando usar:** Antes de prometer uma resposta a qualquer uma dessas perguntas a um jogador, a um cliente ou a um prazo.

PART 20 OF 22 of one document. Do not act yet. Reply only 'Got part 20' and wait for the next part.

```js
// UNKNOWN — open questions, 24 Nov 2026.
// 1. Exact paste limit and its unit?
// 2. Do saves survive a live-gizmo update? Do followers see it?
// 3. Can Pocket edit in place instead of rewriting?
// 4. Mic permission flow on published iOS / Android / web?
// 5. Reliable clean line art from generateImage? Rate limits?
// 6. Remixes: tweaks, saves, credits carry over? Original credit?
// 7. Fastest motion interval? Same on Android?
// 8. Card sizes and safe areas on other devices?
// 9. Why does the first paste often fail?
// 10. Does an update keep likes, remixes and the link?
// 11. Is localStorage shared, and does it survive a full relaunch and the published app?
// 12. Uploaded images: max count, size and formats, and are pixels kept exactly?
// 13. Uploaded audio: max length, size and formats, and does loop: true loop seamlessly?
// 14. Is the 7 licensed songs limit enforced at publish?
// 15. Do flag emoji render on iPhone, Android and web?
// 16. Are tweaks visible to players in a published gizmo?
// 17. Do camera, motion and haptics work the same on Android and web?
// 18. What does createFaceLandmarker's detectForVideo return?
// 19. Do top-of-file imports of three, p5, matter-js or tone work?
// 20. Does the shell mute silence Web Audio, and can a gizmo read the mute state?
// No answer is claimed here.
```

**Parâmetros e retornos:**

- UNKNOWN — 1. Qual é o limite exato de colagem e qual unidade ele conta?
- UNKNOWN — 2. Os saves do jogador sobrevivem a uma atualização de um gizmo ativo? Os seguidores veem que ele foi atualizado?
- UNKNOWN — 3. O Pocket pode editar um gizmo no lugar, em vez de reescrevê-lo?
- UNKNOWN — 4. Como o fluxo de permissão do microfone se comporta em iOS publicado, Android e web?
- UNKNOWN — 5. Existe uma forma confiável de obter line art limpa com generateImage? Quais são os limites de taxa?
- UNKNOWN — 6. Em remixes, tweaks, saves e créditos são transferidos? O criador original recebe crédito?
- UNKNOWN — 7. Qual é o intervalo mais rápido do listener de movimento e é o mesmo no Android?
- UNKNOWN — 8. Quais são os tamanhos de cartão e as safe areas em outros aparelhos?
- UNKNOWN — 9. Por que a primeira colagem costuma falhar?
- UNKNOWN — 10. Uma atualização mantém likes, remixes e o link?
- UNKNOWN — 11. O localStorage é compartilhado entre gizmos ou com o Pocket, e sobrevive a um relançamento completo e ao app publicado?
- UNKNOWN — 12. Imagens enviadas: contagem, tamanho e formatos máximos, e os pixels são mantidos exatamente?
- UNKNOWN — 13. Áudio enviado: duração, tamanho e formatos máximos, e loop: true repete sem interrupção?
- UNKNOWN — 14. O limite de 7 músicas licenciadas é aplicado na publicação?
- UNKNOWN — 15. Emojis de bandeira renderizam no iPhone, Android e web?
- UNKNOWN — 16. Os tweaks são visíveis para os jogadores em um gizmo publicado?
- UNKNOWN — 17. Câmera, movimento e háptica funcionam igual no Android e na web?
- UNKNOWN — 18. O que detectForVideo de createFaceLandmarker retorna?
- UNKNOWN — 19. Imports no topo do arquivo de three, p5, matter-js ou tone funcionam?
- UNKNOWN — 20. O mudo do shell silencia Web Audio, e um gizmo pode ler o estado de mudo?
- UNKNOWN — 21. Se o bloom (UnrealBloomPass) realmente renderiza em um telefone e a qual taxa de quadros?
- UNKNOWN — 22. Outros addons de three (OutputPass, ShaderPass)?
- UNKNOWN — 23. Algum limite de tamanho em um gizmo com three incluído?
- UNKNOWN — 24. Se p5, matter-js e tone funcionam a partir de uma linha de import no topo do arquivo?
- UNKNOWN — 25. Se o Pocket pode gerar texturas tileable sem costura e em qual tamanho em pixels?
- UNKNOWN — 26. Se ele pode gerar um panorama largo?

**Limitações:**

- UNKNOWN — as vinte e seis perguntas acima; nenhuma resposta é afirmada
- UNKNOWN — o limite de colagem e sua unidade (ver paste-limit para a falha REPORTED de cerca de 234.000 caracteres)
- UNKNOWN — comportamento de permissão de microfone em superfícies publicadas (ver microphone e microphone-blow)
- UNKNOWN — confiabilidade de line art e limites de taxa do generateImage (ver generate-limits)
- UNKNOWN — intervalo de movimento no Android e tamanhos de cartão/safe areas em outros aparelhos (ver haptic-motion-limits e cardframe)
- Perguntado ao próprio chat do Pocket em 24 Nov 2026: não coberto pela sua documentação. Ainda em aberto. A única importação documentada é '@gizmo/runtime'.

**Erros comuns e correções:**

- Erro: Prometer uma resposta a uma dessas perguntas
  Correção: Cada pergunta é UNKNOWN; medir ou documentar primeiro e não afirmar uma resposta que esta entrada não dá.
- Erro: Tratar um fato REPORTED ou VERIFIED relacionado como a resposta
  Correção: Um fato relacionado (por exemplo, a falha de colagem) não é o limite exato, e uma medição relacionada em um iPhone no editor não é uma promessa para outros aparelhos.

## § 20 Receitas e exemplos completos

Três padrões completos feitos só com trechos documentados.

### Receita: botão háptico

Verificado na documentação do runtime

**O que faz:** API Pocket: o padrão principal deste guia, composto só com trechos documentados — performHaptic ao tocar, uma proteção para que um toque seja uma vibração, uma pílula de status e uma explosão de brilhos para celebração. Copiar as peças, mudar o rótulo, manter a proteção.

**Quando usar:** Qualquer botão que deva parecer físico: confirmações, vitórias e toques lúdicos.

```js
import { gizmoRuntime } from '@gizmo/runtime';

const [status, setStatus] = useState('ready');

const buzz = () => {
  if (status === 'running') return; // one tap, one buzz
  setStatus('running');
  gizmoRuntime.performHaptic('light');
  setTimeout(() => setStatus('complete'), 600);
  setTimeout(() => setStatus('ready'), 1600);
};
// <button onClick={buzz}>Buzz me</button>
```

**Parâmetros e retornos:**

- gizmoRuntime.performHaptic('light') a partir do manipulador de toque
- Proteção: retornar cedo enquanto o status está em execução
- Pílula de status mais uma breve celebração, depois voltar a ready
- Sem parâmetro de intensidade — escolher o mais próximo dos cinco estilos

**Limitações:**

- Háptica pode ser silenciosa em aparelhos sem ela — dizer isso, como faz a nota do herói
- O uso excessivo embota o efeito

**Erros comuns e correções:**

- Erro: Vibrar a partir do render em vez do evento
  Correção: Disparar háptica apenas a partir de manipuladores.
- Erro: Sem proteção, de modo que toques rápidos enfileiram vibrações
  Correção: Proteger enquanto estiver em execução.

### Receita: bateria de três pads

Verificado na documentação do runtime

**O que faz:** API padrão do navegador — funciona dentro do cartão (Web Audio): três pads, um AudioContext compartilhado, um padrão mestre de one-shots curtos com envelope e uma regra de respeito ao mudo — no mudo, os pads ainda animam e vibram, mas não fazem som. Nenhum botão de mudo é adicionado; o shell fornece um.

**Quando usar:** Brinquedos de ritmo, mesas de som e qualquer superfície de toque para som.

```js
// One shared AudioContext, resumed on press.
// Kick: sine oscillator, pitch 150 -> 42 Hz.
// Snare: noise + bandpass 1800 Hz.
// Hat: noise + highpass 7000 Hz.
// Every sound: gain envelope to near-zero.
// Pads use onPointerDown ALONE.
// When muted: animate + buzz, make no sound.
// No mute toggle - the shell provides one.
```

**Parâmetros e retornos:**

- Um AudioContext, retomado ao montar e a cada toque
- Oscilador para kick, ruído filtrado para snare e hat
- Envelope em cada som: o ganho cai para quase zero
- onPointerDown só para resposta ao pressionar

**Limitações:**

- Efeitos devem ser one-shots curtos com envelopes, ou estalam
- Limitar a polifonia; regular as repetições
- A API exata do Tone.js é ilustrativa — esta receita usa apenas Web Audio

**Erros comuns e correções:**

- Erro: Um AudioContext novo por pad
  Correção: Compartilhar um contexto para todo o gizmo.
- Erro: Som sem envelope
  Correção: Cada som termina com uma rampa de ganho, ou estala.

### Receita: playground de tweaks ao vivo

Verificado na documentação do runtime

**O que faz:** API Pocket + API padrão do navegador (React): o padrão do playground de tweaks — valores de tweak lidos com useState, copiados para refs por effects keyed em cada valor, e consumidos por um único loop rAF que altera uma bola diretamente. Arrastar um controle e a bola atualiza ao vivo, sem recarregar e sem tempestade de re-renders.

**Quando usar:** Qualquer pré-visualização ao vivo: velocidades, cores, brilhos, rótulos e modos que o usuário deve sentir ao arrastar.

```js
const tweaks = gizmoRuntime.tweaks({
  speed: { index: 0, name: 'Speed', type: 'slider',
    value: 40, min: 5, max: 100, step: 1 },
  glow: { index: 1, name: 'Glow', type: 'toggle', value: true },
  ballColor: { index: 2, name: 'Ball', type: 'color', value: '#0F6B6B' },
});
// const speed = tweaks.speed.useState();
// useEffect(() => { speedRef.current = speed; }, [speed]);
// One rAF loop reads the refs and moves the ball.
```

**Parâmetros e retornos:**

- tweaks.<key>.useState() lê o valor atual
- useEffect(() => { ref.current = value }, [value]) mantém o loop ativo
- Um loop rAF, com delta time, cancelado na limpeza
- Posição e estilo da bola alterados diretamente, nunca via setState

**Limitações:**

- Um tweak lido uma vez em um ref fica obsoleto ao arrastar
- Cada elemento de texto recebe seu próprio tweak de fonte, em seu próprio grupo

**Erros comuns e correções:**

- Erro: Ler tweaks apenas dentro do closure do loop
  Correção: Sincronizar refs em effects para que os arrastos tenham efeito imediato.
- Erro: setState por quadro para mover a bola
  Correção: Alterar o elemento diretamente a partir do loop.

### Kits de artesanato precisam chegar a um resultado real — REPORTED

Ilustrativo — não verificado


PART 21 OF 22 of one document. Do not act yet. Reply only 'Got part 21' and wait for the next part.

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026) — um kit de artesanato precisa chegar a um resultado real e concluído. O realismo serve à recompensa e nunca a bloqueia: uma forja realista, mas que tornava quase impossível terminar uma espada, é uma falha do kit.

**Quando usar:** Ao projetar qualquer kit de artesanato, forja, culinária ou fabricação.

```js
// REPORTED — realism serves the payoff, never blocks it.
// A realistic forge that made finishing a sword almost
// impossible was a failure.
// Tune difficulty so a player can actually finish.
// No verified difficulty numbers; tune by playtesting.
```

**Parâmetros e retornos:**

- REPORTED — o realismo serve à recompensa, nunca a bloqueia
- REPORTED — uma forja realista que tornava quase impossível terminar uma espada foi uma falha
- Orientação — ajuste a dificuldade para que o jogador consiga concluir de fato

**Limitações:**

- UNKNOWN — nenhum número de dificuldade verificado; ajuste testando com jogadores

**Erros comuns e correções:**

- Erro: Realismo que bloqueia a conclusão
  Correção: Mantenha a recompensa alcançável; o realismo serve a ela, nunca a bloqueia.

### "Kit de artesanato" significa materiais com aparência real — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026) — "kit de artesanato" significa materiais, ferramentas e texturas com aparência real, não formas de desenho animado simples. Um kit com formas de desenho animado simples (Honk If Noble v1) não foi lido como um kit de artesanato.

**Quando usar:** Ao construir ou avaliar qualquer kit de artesanato.

```js
// REPORTED — "craft kit" means real-looking materials,
// tools and textures, not plain cartoon shapes.
// Plain cartoon shapes (Honk If Noble v1) did not read
// as a craft kit.
// Texture size, format and tileability: UNKNOWN (see textures).
```

**Parâmetros e retornos:**

- REPORTED — materiais, ferramentas e texturas com aparência real
- REPORTED — formas de desenho animado simples não são lidas como kit de artesanato (Honk If Noble v1)
- Orientação — use texturas e ferramentas e suprimentos verossímeis

**Limitações:**

- UNKNOWN — tamanho, formato e tileability de texturas (ver textures)

**Erros comuns e correções:**

- Erro: Formas de desenho animado simples para um kit de artesanato
  Correção: Use materiais, ferramentas e texturas com aparência real.

### Sucessos crescem com conteúdo — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 Nov 2026) — sucessos crescem com conteúdo: novas páginas, animais, ferramentas e pedidos de jogadores (Bead Pets, Red Dot, wood carver, candles, spray paint). Construa kits para que novo conteúdo possa ser adicionado sem tocar no layout.

**Quando usar:** Ao estruturar qualquer kit que crescerá após o lançamento.

```js
// REPORTED — hits grow by content: new pages, animals,
// tools and player requests (Bead Pets, Red Dot,
// wood carver, candles, spray paint).
// Build kits so content can be added without touching
// the layout; keep content in data, not hard-coded.
// Any code-size limit: UNKNOWN (see code-size).
```

**Parâmetros e retornos:**

- REPORTED — sucessos crescem com a adição de conteúdo: novas páginas, animais, ferramentas e pedidos de jogadores
- Orientação — construa kits para que o conteúdo possa ser adicionado sem tocar no layout
- Orientação — mantenha o conteúdo em dados (listas/arrays), não fixo no layout

**Limitações:**

- UNKNOWN — qualquer limite de tamanho de código (ver code-size)

**Erros comuns e correções:**

- Erro: Fixar o conteúdo no layout
  Correção: Mantenha o conteúdo em dados para que novos itens não exijam mudança de layout.

### Padrões de design de gizmos populares — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (builds reais de hyperjoule, 22 a 24 Nov 2026) — tocar em uma peça em sua galeria a traz para a frente para ser mostrada, sem botão de exibição. Mantenha os botões fora da cena, em uma prateleira ou bandeja ao longo da parte inferior. Tudo o que os jogadores copiam (um animal rigged, um modelo) é exatamente o que a prévia mostra, com todos os seus efeitos, e sem código extra. Corrija animação instável com um prompt de acompanhamento que peça apenas suavização (movimento com delta time, easing, sem estado por quadro).

**Quando usar:** Ao construir um gizmo de galeria/mostruário, ou ao corrigir animação instável, ou ao dar aos jogadores algo para copiar.

```js
// REPORTED — tap a gallery piece to bring it forward; no display button.
// Buttons off the scene, in a shelf/tray along the bottom.
// Copy-out = exactly what the preview shows, all effects, no extra code.
// Jitter fix: follow-up prompt asking only for smoothing —
// delta-timed motion, easing, no per-frame state.
```

**Parâmetros e retornos:**

- REPORTED — tocar em uma peça em sua galeria a traz para a frente para ser mostrada, sem botão de exibição
- REPORTED — mantenha os botões fora da cena, em uma prateleira ou bandeja ao longo da parte inferior
- REPORTED — tudo o que os jogadores copiam (um animal rigged, um modelo) é exatamente o que a prévia mostra, com todos os seus efeitos, e sem código extra
- Orientação — corrija animação instável com um prompt de acompanhamento que peça apenas suavização
- Orientação — suavização significa movimento com delta time, easing, sem estado por quadro

**Limitações:**

- UNKNOWN — nenhum outro comportamento de galeria é afirmado
- UNKNOWN — se a regra de copiar se aplica a todos os tipos de gizmo além dos casos relatados de animal rigged/modelo

**Erros comuns e correções:**

- Erro: Adicionar um botão de exibição/mostrar para trazer uma peça da galeria para a frente
  Correção: Tocar na própria peça a traz para a frente; sem botão de exibição.
- Erro: Colocar botões na cena
  Correção: Mantenha os botões fora da cena, em uma prateleira ou bandeja ao longo da parte inferior.
- Erro: Código de copiar que adiciona extras além da prévia
  Correção: O que os jogadores copiam é exatamente o que a prévia mostra, com todos os seus efeitos, e sem código extra.
- Erro: Tentar corrigir a instabilidade mudando toda a animação
  Correção: Envie um prompt de acompanhamento pedindo apenas suavização: movimento com delta time, easing, sem estado por quadro.

### Personagens rigged: fazendo um rig comprado se mover — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (gizmo Pony Music Video, editor Pocket, iPhone, 23 Nov a 1 Dez 2026) — Exportações Rigify: os ossos que dobram a malha são nomeados DEF-... e as formas de controle chegam como malhas nomeadas WGT-... Oculte as malhas WGT. Oculte partes que você não usa (o chifre da pônei). Nesta exportação, a maioria dos ossos DEF pende diretamente da raiz do rig, então girar o osso da cabeça não movia as orelhas, a crina ou a mandíbula. Correção: mantenha seu próprio mapa de pais em código (a hierarquia real do Rigify: orelhas, crina e mandíbula seguem a cabeça; asas e ombros seguem o peito; ossos da cauda seguem uns aos outros a partir dos quadris) e resolva todo o esqueleto a cada quadro a partir da pose de repouso. Pose de repouso mais pequenos offsets, nunca somados sobre a pose do quadro anterior. Meça o modelo em vez de fixar tamanhos: para a frente é o osso da cabeça menos o osso do quadril, nivelado; a altura vem das extensões dos ossos; o ponto do chão é a média dos quatro ossos dos cascos. Escale luzes, distância da câmera e efeitos a partir dessa altura. Shape keys (morph targets), encontrados por meio de morphTargetDictionary, controlam piscadas, olhos arregalados e sobrancelhas. Repinte: encontre cada parte pelos nomes de material no arquivo de origem e troque por seus próprios materiais (MeshPhysicalMaterial com sheen para pelagem, clearcoat para olhos e cascos) com gradientes de cor de vértice. Recolorir fica barato e não precisa de texturas. Controle tudo a partir de um único relógio estável e suavize cada canal (rápido para cabeça e pernas, mais lento para orelhas, cauda e expressões) para que o movimento não trema. Coloque cada osso de volta em sua pose de repouso ao desmontar.

**Quando usar:** Quando um personagem rigged comprado precisa ser posado e animado em código em vez de tocar seus próprios clipes.

```js
// REPORTED — Rigify: DEF-... bones bend the mesh;
// WGT-... meshes are control shapes: hide them.
// Hide parts you do not use (the pony's horn).
// Keep your own parent map: ears, mane, jaw follow the head;
// wings and shoulders follow the chest; tail bones follow
// each other from the hips.
// Solve the whole skeleton every frame from the rest pose:
// rest pose + small offsets, never on top of last frame.
// Measure the model from its bones; shape keys via
// morphTargetDictionary; repaint by material names with
// MeshPhysicalMaterial (sheen for fur, clearcoat for eyes
// and hooves) and vertex-colour gradients.
// One steady clock, eased channels, rest pose on unmount.
```

**Parâmetros e retornos:**


PART 22 OF 22 of one document. Do not act yet. Reply only 'Got part 22' and wait for the next part.

- Exportações Rigify — ossos que dobram a malha são nomeados DEF-...; formas de controle chegam como malhas nomeadas WGT-...; oculte as malhas WGT
- Oculte partes que você não usa (o chifre da pônei)
- Mapa de pais em código — orelhas, crina e mandíbula seguem a cabeça; asas e ombros seguem o peito; ossos da cauda seguem uns aos outros a partir dos quadris
- Resolva todo o esqueleto a cada quadro a partir da pose de repouso; pose de repouso mais pequenos offsets, nunca somados sobre a pose do quadro anterior
- Meça o modelo — para a frente é o osso da cabeça menos o osso do quadril, nivelado; altura a partir das extensões dos ossos; o ponto do chão é a média dos quatro ossos dos cascos; escale luzes, distância da câmera e efeitos a partir dessa altura
- Shape keys (morph targets) por meio de morphTargetDictionary controlam piscadas, olhos arregalados e sobrancelhas
- Repinte — encontre cada parte pelos nomes de material no arquivo de origem; troque por MeshPhysicalMaterial com sheen para pelagem, clearcoat para olhos e cascos, com gradientes de cor de vértice; recolorir é barato e não precisa de texturas
- Um único relógio estável; suavize cada canal (rápido para cabeça e pernas, mais lento para orelhas, cauda e expressões)
- Coloque cada osso de volta em sua pose de repouso ao desmontar

**Limitações:**

- UNKNOWN — tocar os próprios clipes de animação de um GLB com AnimationMixer
- Esta entrada descreve posar o rig em código, não tocar seus próprios clipes

**Erros comuns e correções:**

- Erro: Girar o osso da cabeça e esperar que orelhas, crina e mandíbula sigam
  Correção: Nesta exportação, a maioria dos ossos DEF pende diretamente da raiz do rig; mantenha seu próprio mapa de pais e resolva todo o esqueleto a partir da pose de repouso.
- Erro: Somar a pose de cada quadro sobre a do quadro anterior
  Correção: Pose de repouso mais pequenos offsets, a cada quadro.
- Erro: Fixar tamanhos
  Correção: Meça o modelo: para a frente, altura e ponto do chão vêm dos ossos.
- Erro: Deixar as formas de controle WGT visíveis
  Correção: Oculte as malhas WGT.
- Erro: Deixar ossos posados ao desmontar
  Correção: Coloque cada osso de volta em sua pose de repouso ao desmontar.

### Exemplo prático: a pônei voadora — REPORTED

Ilustrativo — não verificado

**O que faz:** REPORTED (Pony Music Video v3, editor Pocket, iPhone, 23 Nov a 1 Dez 2026) — uma rotina do tamanho de uma música em um relógio de batidas de 120 BPM. Uma introdução chuvosa em que ela suspira e patinha o chão, um sacudir e animar, um trote de passos altos, passos laterais largos, saltos estrela e chutes de casco, um giro e depois o voo: ela se agacha, decola com batidas completas de asa e pernas recolhidas, dá a volta no palco com um barrel roll, abre as asas, abaixa as pernas e pousa enquanto a câmera a segue. As seções são contadas em batidas (intro 8, perk 8, groove 32, chorus 32, spin 8, flight 32, groove 16, chorus 32, finale 16) e voltam ao groove. O pacote com sua borda transparente (as entradas do pacote PNG, da borda transparente, da decodificação e de envio único) e as correções do rig (a entrada de personagens rigged) são o que tornou isso possível.

**Quando usar:** Como exemplo prático de uma rotina de personagem rigged construída a partir do pacote PNG e das correções do rig neste guia.

```js
// REPORTED — Pony Music Video v3, 120 BPM beat clock.
// Sections in beats: intro 8, perk 8, groove 32, chorus 32,
// spin 8, flight 32, groove 16, chorus 32, finale 16;
// loop back to the groove.
// Rainy intro (sigh, paw), shake-off and perk, high-stepping
// trot, wide side steps, star jumps, hoof kicks, spin,
// then flight: crouch, take off, wingbeats, tucked legs,
// barrel roll, flare, lower legs, land; camera follows.
// Made possible by the PNG pack + transparent border
// and the rig fixes (see png-pack-3d, rigged-characters).
```

**Parâmetros e retornos:**

- REPORTED — Pony Music Video v3, uma rotina do tamanho de uma música em um relógio de batidas de 120 BPM
- Seções em batidas — intro 8, perk 8, groove 32, chorus 32, spin 8, flight 32, groove 16, chorus 32, finale 16; volta ao groove
- Introdução chuvosa — ela suspira e patinha o chão; depois um sacudir e animar
- Rotina no chão — um trote de passos altos, passos laterais largos, saltos estrela e chutes de casco, um giro
- Voo — ela se agacha, decola com batidas completas de asa e pernas recolhidas, dá a volta no palco com um barrel roll, abre as asas, abaixa as pernas e pousa enquanto a câmera a segue
- Tornado possível pelo pacote com sua borda transparente e pelas correções do rig (ver as entradas do pacote PNG e de personagens rigged)

**Limitações:**

- REPORTED apenas no editor; comportamento publicado UNKNOWN
- A rotina é controlada em código a partir do relógio de batidas; tocar os próprios clipes de animação de um GLB com AnimationMixer é UNKNOWN

**Erros comuns e correções:**

- Erro: Contar seções em segundos em vez de batidas
  Correção: As seções são contadas em batidas em um relógio de 120 BPM e voltam ao groove.
- Erro: Tentar a rotina sem o pacote e as correções do rig
  Correção: O pacote com sua borda transparente e as correções do rig são o que tornou isso possível.

## § 21 Regras e limites

As regras da casa. Confira esta lista antes de publicar.

### M. Regras de reprodução / UX

Verificado na documentação do runtime

**O que faz:** As regras da casa sobre como um gizmo se comporta no momento em que aparece: imediato, ajustado, tocável e honesto sobre o som.

**Quando usar:** Todo gizmo, sempre. Confira esta lista antes de publicar.

```js
// Start immediately — no tap-to-start, no intro overlay.
// Games start in 'playing' state.
// Audio / music: autoplay on load.
// Inline play / pause is fine; no mute toggle
// (the shell already provides one).

// First screen fits the measured viewport/card — size to the card with 100vh, never fixed pixels,
// unless naturally scrollable:
// feed, article, long form, chat, gallery.

// Touch-first:
// - min 44px targets
// - onClick alone for taps
// - onPointerDown alone for press-down
// - onTouchStart/Move/End + touch-none for drags
// - never two handlers that both fire the action
```

**Parâmetros e retornos:**

- Começar na hora — sem toque para começar, sem overlays de introdução
- Jogos começam no estado “playing”
- Áudio e música com autoplay ao carregar; play/pausa em linha é aceitável
- A primeira tela cabe na viewport/cartão medido, salvo rolagem natural
- Alvos de toque de pelo menos 44px; um manipulador por elemento
- REPORTED: o chat do Pocket não consegue guardar instruções ou memória entre conversas, por isso as regras de trabalho devem ser incluídas em cada prompt de build.

**Limitações:**

- Exceções de rolagem natural: feed, artigo, formulário longo, chat, galeria
- Sem botão de mudo salvo se o usuário pedir — o shell fornece um

**Erros comuns e correções:**

- Erro: Portão de toque para começar
  Correção: Começar a jogar ao montar. O feed é o convite.
- Erro: Emparelhar onClick com onPointerDown
  Correção: Um manipulador por elemento, ou um toque dispara duas vezes.

## Apêndice de limites e “não verificado”

O que este guia não pôde verificar, dito com clareza. Não verificado não é o mesmo que impossível — significa: confira antes de publicar.

- Opções e retornos exatos das fábricas de câmera
- API exata do Tone.js
- APIs exatas de Matter.js, p5.js e React Three Fiber
- Detalhes do escopo de armazenamento além do padrão de blob único
- UNKNOWN — disponibilidade da câmera traseira e resultados de detecção de rosto: qual câmera é usada e o que um resultado de rosto contém
- UNKNOWN — taxa de quadros WebGL em telefones, se o bloom (UnrealBloomPass) realmente renderiza e se imports no topo do arquivo de p5, matter-js e tone funcionam (three r187 a partir de um import no topo do arquivo é VERIFIED)
- UNKNOWN — se o mudo do shell afeta Web Audio e como hápticas rápidas muito próximas são sentidas
- UNKNOWN — se o armazenamento sobrevive a um relançamento completo do app e no app publicado, e qual idioma do aparelho é informado em telefones não ingleses
- UNKNOWN — salvar uma imagem no Fotos com toque longo: quais imagens salvam e diferenças entre imagens data-URL e de recurso
- UNKNOWN — o limite de colagem e por que as primeiras colagens falham, e limites de envio de imagens e áudio

Conferido com as interfaces do runtime disponíveis para este guia. Itens não verificados estão rotulados. — hyperjoule

That was the final part. You now have the full document. Join all parts in order and follow it.

---

# Addendum — Limites práticos de edição em projetos monolíticos no Pocket

**Data do registro:** 19/12/2026  
**Caso observado:** RODENT LAB  
**Classificação:** observação prática de um projeto específico; não generalizar automaticamente para todos os projetos Pocket.

## Contexto

O RODENT LAB está concentrado em um único arquivo, `gizmo.tsx`, com aproximadamente 33.500 linhas. O arquivo reúne renderização 3D, motores cognitivos, neurais, neuroquímicos, fisiológicos, sociais e comportamentais, habitats, objetos, equipamentos, experimentos, observatórios, interface, persistência, compatibilidade com saves antigos, autotestes, relatórios e ajustes acumulados.

## Diagnóstico realizado

Foram observadas falhas recorrentes ao solicitar alterações extensas ou que atravessavam vários subsistemas. O projeto continuava abrindo e renderizando normalmente; as falhas relatadas ocorriam durante a geração/aplicação de uma nova versão, antes do salvamento.

Foi então executado um teste mínimo e reversível: acrescentar uma única linha de comentário ao cabeçalho de `gizmo.tsx`, sem alterar mecânicas, painéis, dados ou estado da simulação.

**Resultado reportado pelo Pocket:** leitura, geração da alteração, aplicação e salvamento concluídos com sucesso. A confirmação de reabertura e preservação visual do simulador ficou a cargo do usuário.

## Evidências e interpretação

O teste demonstra que o canal de edição não está totalmente bloqueado. O padrão observado é compatível com um limite prático de processamento/edição para mudanças extensas em um arquivo monolítico e altamente acoplado.

Isso não prova que o número de linhas, isoladamente, seja a única causa. O acoplamento entre sistemas, a quantidade de estado compartilhado, os mecanismos de compatibilidade e a abrangência das solicitações também podem contribuir.

O diagnóstico do Pocket informou ainda que, nesse ambiente específico, o projeto está limitado a um único arquivo local e não oferece criação de módulos locais separados nem imports entre arquivos próprios do projeto. Essa limitação deve ser tratada como **relatada para o ambiente investigado**, não como regra universal de toda a plataforma.

## Limitações práticas identificadas

- Alterações pequenas e localizadas podem ser aplicadas com sucesso.
- Alterações grandes que cruzam vários sistemas apresentam risco maior de falha antes do salvamento.
- A concentração de muitos subsistemas em um único componente aumenta o custo de compreender e alterar o projeto.
- Código legado, compatibilidade de saves, aliases, migrações, painéis e estado compartilhado tornam a remoção de código potencialmente arriscada.
- A modularização física em arquivos separados não foi possível no ambiente específico examinado.

## Metodologia recomendada para projetos extensos

1. Investigar a região e as dependências antes de editar.
2. Dividir solicitações grandes em microedições independentes.
3. Aplicar uma alteração por vez.
4. Confirmar que a nova versão foi realmente salva.
5. Reabrir o projeto e verificar se a funcionalidade e os dados foram preservados.
6. Testar a área alterada e verificar regressões relevantes.
7. Registrar o que foi implementado, o que foi testado e o que permanece desconhecido.

Não considerar a geração bem-sucedida como prova de que a aplicação e a execução também funcionaram.

## Cuidados de manutenção

Não remover indiscriminadamente comentários históricos, autotestes, relatórios, tweaks, aliases, migrações ou código aparentemente antigo. Antes de qualquer remoção, investigar referências, dependências e impacto sobre dados persistidos e versões antigas de saves.

Qualquer redução de código deve ser pequena, reversível e validada. A organização lógica dentro de um arquivo pode ajudar, mas não equivale à separação física em módulos.

## Conclusão

No RODENT LAB, o teste mínimo foi aprovado no processo de geração, aplicação e salvamento, enquanto solicitações maiores haviam falhado repetidamente. A hipótese mais forte é um limite prático de edição associado ao tamanho e ao acoplamento do arquivo monolítico, mas a causa exclusiva não foi demonstrada.

A diretriz operacional é evoluir projetos extensos por microedições verificáveis, preservando funcionalidades, estado e compatibilidade. Reavaliar a estratégia caso a plataforma passe a oferecer modularização física ou ferramentas de edição mais adequadas.

**Status:** limitação prática documentada; causa exclusiva não comprovada; modularização física não disponível no ambiente específico segundo o diagnóstico recebido.


---

# Addendum — Roadbound: estado do projeto e planejamento do simulador procedural de caminhão

**Data do registro:** 19/12/2026  
**Projeto observado:** ROADBOUND  
**Classificação:** consolidação de estado conhecido, decisões do usuário e planejamento. Não representa implementação de código nesta atualização.

## 1. Identidade e objetivo

Roadbound é um simulador de caminhoneiro em primeira pessoa para Pocket. A experiência deve priorizar a sensação de conduzir um caminhão por estradas extensas, atravessando paisagens variadas, com atmosfera própria e uma camada de gestão econômica e narrativa. O mundo deve transmitir distância, escala, silêncio e passagem do tempo; não deve parecer um corredor de obstáculos ou uma sequência excessivamente decorada.

O projeto atual está concentrado em um único arquivo, `gizmo.tsx`. Portanto, a evolução deve respeitar a limitação prática de edição de projetos monolíticos já registrada neste documento: investigar dependências, trabalhar em microetapas, preservar saves e validar cada alteração antes de avançar.

## 2. Estado existente conhecido — não confundir com plano

Segundo o estado reportado durante o desenvolvimento:

- Já existem cabine/caminhão 3D em estilo pixel/voxel, painel, botões, volante, acelerador, freio e controles de direção.
- Já existe uma base de física e uma pista reta funcional.
- O exterior voxel procedural foi implementado em `gizmo.tsx`.
- O mundo exterior é contínuo e determinístico, com reciclagem de trechos de aproximadamente 240 m e cinco biomas.
- O projeto já reúne sistemas de contratos/empresas/postos, trânsito, clima, economia, narrativa, rádio e salvamento persistente.
- Correções anteriores foram relatadas em identidade de empresa conforme o lado da via, piso de 150 m para o restante salvo, vínculo de operações ao `freteId` e proteções para cancelamento/apreensão/exceções. O diagnóstico DEV também passou a expor o contrato ativo.

Esses itens são estado reportado do projeto; esta documentação não substitui uma inspeção do código atual nem afirma que todos foram revalidados nesta data.

## 3. Direção de design confirmada

### Estradas e condução

- A estrada pode curvar, subir e descer; o caminhão, porém, não deve ser automaticamente alinhado à tangente da estrada. A direção continua sendo responsabilidade do jogador.
- Expandir a variedade de vias, traçados, relevo e biomas, com faixas tracejadas, irregularidades e transições naturais.
- Evitar repetição mecânica de placas, postes e objetos. Reduzir frequência e densidade, remover nomes visíveis desnecessários e posicionar sinalização em pontos estratégicos.
- Priorizar leitura da estrada e funcionamento dos sistemas essenciais antes de acrescentar decoração ou novos subsistemas.

### Cabine e controles

- A cabine deve concentrar informações e comandos de forma coerente, sem poluir a visão da estrada.
- O painel físico deve exibir informações como dinheiro, missão/frete, tempo, relógio e combustível.
- Evitar botões flutuantes sobrepostos à tela. As configurações devem ser acessadas por um botão físico da cabine.
- Preservar/avaliar três modos de direção: volante, pressão lateral e híbrido.
- Faróis podem servir como sinalização para pedir passagem e interagir com veículos de emergência; a lógica exata deve ser definida e testada sem comprometer a condução.

### Atmosfera e mundo

- A direção visual procura uma atmosfera contemplativa e imersiva, com influência shoegaze: noites com iluminação dos faróis, trechos sem postes, florestas fechadas, chuva e asfalto molhado após a chuva, cidades percebidas à distância.
- O mapa deve crescer com variedade de vias, biomas, morros e mudanças de relevo.
- Céus com cores mais expressivas e condições climáticas especiais ficam como possibilidade futura, não como requisito da próxima microetapa.
- A composição ambiental deve preservar espaços de silêncio visual. Mais objetos não significam necessariamente um mundo mais convincente.

### Economia, consequências e narrativa

A camada de gestão desejada inclui:

- Combustível e despesas de viagem.
- Pagamentos e recebimentos por fretes/contratos.
- Manutenção do caminhão.
- Danos e perdas decorrentes de colisões.
- Possibilidade de enviar dinheiro à família.
- Uma dimensão narrativa humana, com decisões e consequências, sem transformar a condução em uma sequência de menus.

A interface deve comunicar essas informações prioritariamente por elementos integrados à cabine e ao contexto da viagem.

## 4. Princípios técnicos para a evolução

1. **Preservar o que já funciona.** Não reescrever cabine, física, economia, contratos ou persistência apenas para acomodar uma melhoria visual.
2. **Separar estado comprovado de hipótese.** Toda nova capacidade deve ser marcada como implementada, testada, observada ou ainda desconhecida.
3. **Mundo determinístico.** A geração procedural deve produzir resultados estáveis a partir da semente/posição, inclusive quando trechos são reciclados; evitar mudanças aleatórias que causem descontinuidade ao revisitar ou reconstruir regiões.
4. **Reciclagem com continuidade.** Ao reutilizar segmentos, preservar encaixes de estrada, relevo, colisores, elementos de cenário e estado relevante. A distância de reciclagem atualmente reportada é de 240 m; não alterar esse valor sem medir o impacto.
5. **Condução independente da geometria da estrada.** Curvas e inclinações definem a superfície e o percurso, mas não comandam automaticamente o ângulo de direção do caminhão.
6. **Custo gráfico controlado.** Preferir geometria e materiais reutilizáveis, instanciamento quando compatível com a implementação, distância de detalhe e densidade ambiental seletiva. Não declarar ganhos de FPS sem medição no aparelho.
7. **Ciclo de vida rigoroso.** Limpar loops, listeners, recursos gráficos e áudio no desmontar; evitar atualizações React por quadro. Usar refs e `requestAnimationFrame` para dados de simulação/renderização que mudam continuamente.
8. **Compatibilidade de saves.** Qualquer mudança no formato persistido precisa de migração explícita, valores padrão seguros e teste com saves antigos. Não remover chaves ou campos sem rastrear suas referências.
9. **Microedições.** Cada etapa deve ter escopo pequeno, arquivos/regiões-alvo identificados, critérios de aceitação e regressões a verificar. Uma geração bem-sucedida não prova que a alteração foi salva nem que executa corretamente.

## 5. Plano incremental — ordem de trabalho sugerida

A ordem abaixo é uma proposta de execução, não uma declaração de que as etapas já foram realizadas.

### Etapa 0 — Auditoria de referência

- Ler o `gizmo.tsx` atual antes de qualquer alteração.
- Mapear os subsistemas e suas dependências: estrada/mundo, geração de biomas, caminhão/física, câmera, controles, colisões, tráfego, contratos, economia, clima, interface e persistência.
- Identificar as funções de geração e reciclagem dos segmentos, a representação da estrada e o ponto em que a direção do veículo é calculada.
- Registrar o formato atual dos saves e os testes já existentes.
- Produzir um mapa de regiões/funções a editar; não iniciar uma refatoração ampla.

**Aceitação:** diagnóstico com referências concretas ao código, dependências e riscos; nenhuma mudança funcional.

### Etapa 1 — Integridade do mundo procedural

- Verificar continuidade entre segmentos e ao longo da reciclagem.
- Verificar determinismo por posição/semente.
- Verificar alinhamento entre estrada, terreno, colisores e objetos.
- Confirmar que o caminhão não sofre saltos ou correções de direção ao atravessar junções.
- Medir e registrar falhas reproduzíveis antes de corrigir.

**Aceitação:** segmentos consecutivos e reciclados permanecem conectados, sem lacunas, sobreposições ou mudanças inesperadas de estado.

### Etapa 2 — Variedade de estradas e relevo

- Introduzir curvas, aclives e declives de maneira gradual.
- Criar variações de largura, acostamento, marcações e imperfeições.
- Ampliar a diversidade de traçados e transições entre biomas.
- Manter a direção do caminhão sob controle do jogador.

**Aceitação:** diversidade perceptível sem comprometer dirigibilidade, colisões, continuidade ou desempenho.

### Etapa 3 — Densidade e composição ambiental

- Revisar frequência de placas, postes e props.
- Remover nomes visíveis que não acrescentem informação útil.
- Posicionar sinalização em locais de decisão ou segurança.
- Variar a composição por bioma e preservar trechos visualmente mais vazios.

**Aceitação:** cenário legível e variado, sem repetição evidente nem excesso de elementos.

### Etapa 4 — Cabine e ergonomia

- Consolidar informações no painel físico: frete/missão, dinheiro, horário/tempo e combustível.
- Revisar hierarquia visual e legibilidade.
- Validar os modos de direção (volante, pressão lateral e híbrido).
- Garantir que menus/configurações não cubram a estrada nem criem botões sobrepostos.

**Aceitação:** comandos acessíveis, informação legível e visão da estrada desobstruída.

### Etapa 5 — Condução, tráfego e interação

- Validar aceleração, frenagem, esterçamento, colisões e comportamento em curvas/inclinações.
- Revisar interação com tráfego e veículos de emergência.
- Implementar/ajustar sinalização por faróis somente com regras claras e feedback visual compreensível.

**Aceitação:** resposta previsível aos comandos, colisões coerentes e nenhuma direção automática imposta pela curva da estrada.

### Etapa 6 — Economia e consequências

- Auditar primeiro os fluxos já existentes de contrato, pagamento e persistência.
- Consolidar combustível, despesas, manutenção e danos.
- Adicionar envio de dinheiro à família somente após garantir consistência entre saldo, conclusão/cancelamento de fretes e salvamento.
- Proteger transações contra duplicação após exceções ou reabertura.

**Aceitação:** operações financeiras consistentes, persistidas e sem duplicação; consequências de danos e manutenção compreensíveis.

### Etapa 7 — Clima, iluminação e acabamento

- Evoluir chuva, pós-chuva, reflexos e iluminação noturna em etapas separadas.
- Testar faróis e visibilidade em trechos sem iluminação pública.
- Medir custo gráfico em aparelhos reais antes de aumentar efeitos ou distância de visão.
- Considerar céus especiais e efeitos mais expressivos apenas depois da estabilidade das etapas anteriores.

**Aceitação:** atmosfera reforçada sem perda inaceitável de legibilidade, estabilidade ou desempenho.

### Etapa 8 — Narrativa e validação de viagem completa

- Integrar objetivos humanos/familiares à rotina de fretes e à economia.
- Validar uma viagem completa: aceitar frete, abastecer, dirigir, lidar com tráfego/ocorrências, entregar, receber, pagar despesas e salvar.
- Testar reabertura e continuidade do progresso.

**Aceitação:** ciclo de viagem completo, compreensível e persistente, sem regressões nos sistemas anteriores.

## 6. Matriz mínima de regressão

Após cada microetapa relevante, verificar:

- O gizmo abre e renderiza.
- A cabine, painel e controles continuam presentes.
- Aceleração, frenagem e direção continuam respondendo.
- A estrada não apresenta lacunas entre segmentos.
- O caminhão não é girado automaticamente para acompanhar curvas.
- Colisões e limites da pista continuam coerentes.
- Tráfego, contratos e empresas continuam operando.
- Combustível, dinheiro, pagamentos e danos não são duplicados ou perdidos.
- Save novo e save antigo continuam carregando.
- Não há loops/listeners/recursos deixados ativos após desmontagem.
- Desempenho foi medido no aparelho quando a etapa altera carga gráfica; sem medição, registrar como UNKNOWN.

## 7. Riscos e pontos ainda não comprovados

- O projeto está concentrado em um único `gizmo.tsx`; modularização física em arquivos separados foi relatada como indisponível no ambiente específico.
- Os testes anteriores de Roadbound foram descritos como estáticos/construção, sem validação em aparelho físico; portanto, não há ganho de FPS comprovado.
- Permanecem riscos reportados a investigar: atomicidade da conclusão de fretes após exceções, identidade virtual após reabrir, colisão centrada no caminhão (com possibilidade de a traseira tocar antes do esperado) e travamentos dependentes de GPU/driver.
- A implementação e a qualidade de curvas, aclives, declives, clima, densidade ambiental e novos elementos devem ser verificadas no código e no dispositivo; não presumir que o planejamento já esteja implementado.
- Não foi estabelecido nesta documentação um orçamento numérico de FPS, polígonos, objetos ou memória. Esses limites exigem medição.

## 8. Regra de trabalho para próximas conversas e agentes

Antes de editar Roadbound, fornecer o estado atual, o objetivo único da microetapa, a região/função permitida, o que não pode mudar, os critérios de aceitação e a matriz de regressão aplicável. Não pedir uma reescrita global do arquivo. Ao concluir, registrar separadamente:

- **Alterado:** o que efetivamente mudou.
- **Verificado:** o que foi testado e em qual ambiente.
- **Não verificado:** o que depende de teste no Pocket ou em aparelho.
- **Riscos restantes:** o que precisa de investigação.
- **Próxima microetapa:** uma única ação pequena e independente.

**Status deste addendum:** planejamento consolidado e registrado; nenhuma alteração no código do Roadbound foi realizada por esta atualização documental.
