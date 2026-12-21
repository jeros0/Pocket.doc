# Pocket Engineering & Creation Guide
## Guia de estudo, referência e workflow para criar Gizmos no Meta Pocket

**Status:** DRAFT / LIVING GUIDE  
**Escopo:** orientação técnica e prática para criação, melhoria, diagnóstico e otimização de Gizmos no Meta Pocket.  
**Última revisão:** 2026-12-21

Este documento funciona como um guia de consulta — quase uma skill operacional. A ideia é manter aqui os caminhos de estudo, referências externas, hipóteses técnicas e um método de trabalho reutilizável. Não é necessário clonar repositórios ou baixar pastas para começar: os links levam diretamente às fontes.

> **Regra de confiança:** o Pocket não oferece documentação pública completa de toda a implementação interna. Artigos de engenharia reversa são evidência útil, mas não equivalem a uma especificação oficial. Sempre separar o que foi testado no Pocket real do que foi apenas relatado ou inferido.

---

## 1. Biblioteca de referências

### A. Documentação oficial

**Meta Help Center — About Meta Pocket**  
https://www.meta.com/help/pocket/4433460963602094/

Ponto de partida oficial para entender o produto, os tipos de interação e os recursos que a Meta apresenta ao usuário. Consultar para:
- entender o conceito de Gizmos e a experiência de criação/compartilhamento;
- conferir interações oficialmente descritas, como toque, arraste, inclinação, áudio e permissões de câmera/microfone;
- revisar orientações oficiais de criação e privacidade.

**Como interpretar:** fonte primária para comportamento e políticas do produto, mas não deve ser tratada como documentação completa das APIs internas ou do motor gráfico.

### B. Engenharia reversa e análise técnica independente

**Caio Campos — Guia de engenharia do Meta Pocket (22 ago. 2026)**  
https://caiocampos.com.br/blog/meta-pocket-guia/

Guia prático em português, baseado em experimentos e engenharia reversa. É especialmente útil como mapa inicial de:
- estrutura React/JavaScript e ambiente de execução;
- runtime e possíveis APIs;
- sistema de Tweaks;
- áudio, haptics, armazenamento local e uploads;
- limitações de rede e estratégias de desenvolvimento.

**Cuidado:** o próprio material reconhece que parte das conclusões é experimental e que nem tudo foi verificado diretamente. Tratar detalhes de APIs e restrições como **REPORTED** até reproduzir no ambiente e versão que estamos usando.

**André Frélicot — Pocket Meta: The TikTok of Vibe Coding (out. 2026)**  
https://andrefrelicot.dev/en/2026/10/pocket-meta-the-tiktok-of-vibe-coding/

Análise independente de Gizmos públicos, com inspeção do viewer web, mensagens e código servido. É importante para:
- observar como diferentes Gizmos implementam experiências distintas;
- entender o uso de React, Canvas e Three.js em exemplos reais;
- estudar o sandbox e a comunicação com o runtime;
- conhecer APIs observadas, como Tweaks, haptics, movimento e áudio;
- pensar em tamanho de bundle e custo de assets.

**Cuidado:** a investigação foi limitada a alguns Gizmos e ao viewer web; não examinou todas as versões do app nativo. Os resultados não garantem que a mesma API ou comportamento esteja disponível em todos os contextos.

### C. Jornalismo e análise da experiência de criação

**Ars Technica — Meta’s Pocket turns prompts into interactive gizmos (31 ago. 2026)**  
https://arstechnica.com/gaming/2026/08/metas-pocket-turns-prompts-into-interactive-gizmos/

Leitura complementar sobre a experiência de criação por prompts e suas limitações práticas. Ajuda a entender por que precisamos de:
- ciclos curtos de alteração e validação;
- documentação externa do projeto;
- testes explícitos em vez de confiar apenas na aparência do preview;
- controle de escopo para evitar reconstruções grandes e regressões.

---

## 2. Como classificar o conhecimento

Use estes rótulos em qualquer nova anotação:

| Estado | Significado |
|---|---|
| **VERIFIED** | Testado diretamente no Pocket, com resultado reproduzível e contexto registrado. |
| **REPORTED** | Descrito por fonte independente ou relato, mas ainda não reproduzido por nós. |
| **DOCUMENTED** | Descrito em documentação oficial ou referência técnica confiável; disponibilidade no Pocket ainda pode exigir teste. |
| **HYPOTHESIS** | Explicação ou possibilidade técnica ainda não demonstrada. |
| **UNKNOWN** | Não sabemos se funciona ou quais são as condições. |
| **UNSUPPORTED** | Indisponibilidade confirmada no contexto testado. |
| **WORKAROUND** | Solução alternativa que contorna uma limitação conhecida. |

Ao registrar um teste, anotar: data, dispositivo, versão/contexto (app ou viewer web), Gizmo/arquivo, procedimento, resultado, limitações e evidência (captura, trecho de código ou log, se disponível).

Não transformar uma observação isolada em regra universal.

---

## 3. Contradições que exigem teste

As análises independentes não são totalmente concordantes sobre o ambiente gráfico e as restrições:

- O guia de agosto descreve WebGL 1.0 e restrições fortes a imports externos e rede.
- A análise de outubro encontrou pelo menos um Gizmo 3D público usando Three.js (revision 186), além de outros exemplos baseados em DOM ou Canvas 2D.
- As análises podem ter observado versões, superfícies ou contextos de execução diferentes.

**Conclusão operacional:** não assumir que Three.js, uma revisão específica, imports, WebGL 2, bibliotecas externas ou APIs nativas estão sempre disponíveis. Criar um pequeno teste de compatibilidade dentro do próprio Pocket antes de basear uma arquitetura inteira nesses recursos.

---

## 4. Workflow recomendado — da ideia ao Gizmo estável

### Etapa 1 — Definir o resultado e os limites
Antes de pedir implementação, registrar:
- objetivo da experiência;
- plataforma e orientação (portrait/landscape);
- controles e interações;
- requisitos visuais e sonoros;
- desempenho esperado;
- o que está explicitamente fora do escopo.

Separar **requisito obrigatório**, **melhoria desejável** e **experimento**.

### Etapa 2 — Auditar o estado atual
Pedir ao Pocket uma leitura do Gizmo existente antes de alterar:
- estrutura geral e componentes;
- recursos e APIs já usados;
- controles que funcionam;
- limitações conhecidas;
- erros e regressões;
- partes que não devem ser modificadas.

Preservar o que já funciona. Não reconstruir tudo quando uma alteração localizada resolve.

### Etapa 3 — Fazer uma prova de compatibilidade
Para qualquer tecnologia essencial, criar um teste mínimo e independente. Exemplos:
- renderizar uma geometria 3D simples;
- carregar uma textura pequena;
- testar material emissivo e transparência;
- testar áudio e resposta a interação;
- testar movimento/inclinação, se necessário;
- testar persistência após fechar e reabrir;
- testar comportamento em diferentes tamanhos de tela.

Registrar o resultado como VERIFIED, REPORTED ou UNKNOWN. Não confundir “o modelo disse que implementou” com “foi testado e funcionou”.

### Etapa 4 — Construir em incrementos pequenos
Ordem sugerida:
1. estrutura e layout responsivo;
2. interação principal;
3. estado e progressão;
4. identidade visual;
5. áudio e feedback;
6. efeitos e polimento;
7. otimização e regressão.

Cada incremento deve ter um critério de aceitação observável. Evitar pedir simultaneamente uma grande mudança visual, nova mecânica, refatoração e otimização.

### Etapa 5 — Validar no dispositivo real
O preview web e o app podem se comportar de maneira diferente. Testar no contexto real de publicação, especialmente:
- controles por toque;
- safe areas e dimensões;
- desempenho sustentado;
- áudio e permissões;
- haptics e sensores;
- persistência;
- comportamento ao retomar a experiência.

### Etapa 6 — Registrar e preservar
Manter fora do Pocket:
- decisões de arquitetura;
- prompts importantes;
- versões estáveis e alterações;
- resultados de testes;
- bugs conhecidos;
- próximos passos.

O GitHub é a memória técnica do projeto; o Pocket é o ambiente de criação e validação. Não depender apenas do histórico de prompts.

---

## 5. Regras práticas de engenharia

### Layout e responsividade
- Dimensionar a interface a partir do espaço real disponível, não presumir uma resolução fixa.
- Testar portrait e landscape quando fizer sentido.
- Considerar safe areas, barras do sistema e recortes de tela.
- Evitar que HUDs e controles cubram o conteúdo principal.
- Se houver canvas ou viewport 3D, redimensioná-lo quando o contêiner mudar.

### Renderização 2D/3D
- Escolher a solução mais simples que entregue o resultado: DOM/CSS para interface, Canvas para desenho 2D e 3D apenas quando a experiência realmente precisar.
- Antes de adotar Three.js ou outra biblioteca, testar se ela pode ser usada no runtime atual.
- Preferir geometrias reutilizadas, materiais compartilhados e instancing quando suportados.
- Evitar criar objetos, materiais e geometrias novos a cada frame.
- Reduzir draw calls, transparências sobrepostas, partículas e pós-processamento caros.
- Usar níveis de detalhe e distância de desenho quando aplicável.
- Não presumir que sombras em tempo real, reflexos dinâmicos ou shaders avançados serão baratos em mobile.

### Materiais e iluminação
- Construir a leitura visual com composição, contraste, materiais e emissivos antes de adicionar muitas luzes dinâmicas.
- Simular glow, luzes decorativas e reflexos quando isso produzir resultado semelhante com menor custo.
- Usar transparência com moderação: vidro e camadas translúcidas podem aumentar bastante o custo e gerar problemas de ordenação.
- Criar presets de qualidade e permitir desligar efeitos pesados durante testes.

### Áudio e interação
- Áudio deve responder a ações claras e respeitar o contexto de ativação do dispositivo.
- Evitar iniciar sons inesperadamente.
- Fornecer feedback visual e/ou háptico somente quando o recurso estiver disponível e autorizado.
- Tratar permissões de câmera, microfone e sensores como capacidades condicionais, não garantidas.

### Estado e salvamento
- Não presumir sincronização em nuvem, conta de usuário, multiplayer ou backend.
- Se o armazenamento local for usado, explicar que pode ser local ao dispositivo/contexto e testar fechamento, reabertura e limpeza de dados.
- Salvar por IDs estáveis e em eventos importantes, não apenas em intervalos arbitrários.
- Distinguir estado temporário de sessão e progresso persistente.

### Debug e Developer Panel
- Manter controles de debug agrupados e discretos.
- Cada controle precisa alterar um parâmetro real e mostrar seu valor atual.
- Incluir reset de valores e presets seguros.
- Separar ferramentas de desenvolvimento da experiência publicada.
- Usar logs/indicadores visuais para mostrar estados que, de outra forma, seriam invisíveis.

---

## 6. Aplicação imediata — THE HUMAN FREQUENCY

Estas recomendações são direcionadas ao nosso projeto, mas ainda não substituem testes no Pocket.

### Direção visual
A direção aprovada é **Cinematic Stylized PBR — Futuristic Brutalist Architecture**:
- arquitetura brutalista futurista, monumental e geométrica;
- concreto escuro, metal escovado e superfícies polidas;
- materiais convincentes, emissivos e luz cinematográfica;
- névoa e partículas controladas;
- qualidade visual mobile-first.

**Estratégia:** obter profundidade com composição, escala, contraste, materiais e luzes emissivas. Não depender de muitas luzes com sombras dinâmicas ou reflexos em tempo real.

### Sala benchmark antes das seis salas
Construir e validar uma sala de referência antes de replicar a direção visual:
1. geometria arquitetônica modular e repetível;
2. material de concreto e metal com variação sutil;
3. núcleo emissivo como ponto focal;
4. iluminação simulada/otimizada;
5. névoa e partículas em quantidade controlada;
6. controles de câmera e movimento;
7. medição/observação de desempenho no aparelho real.

A sala benchmark é um laboratório de validação, não autorização para declarar todas as salas definitivas.

### Developer Panel
Manter o painel pequeno, recolhível e fora do foco visual. Organizar por grupos:
- Camera & Movement — velocidade, aceleração, sensibilidade, FOV;
- Lighting & Materials — intensidade emissiva, exposição, presets;
- VFX — névoa, partículas, bloom/glow simulado;
- Audio & Frequency — volume, frequência, filtros e estados de áudio;
- Gameplay — estados de puzzle e gatilhos de teste;
- Performance — qualidade, contagem/indicadores disponíveis e modo econômico;
- Debug — reset, logs e visualização de colisões/zonas, se implementadas.

**Regra:** não criar sliders decorativos. Cada controle deve estar conectado ao parâmetro correspondente, ter limites seguros e atualizar a experiência imediatamente. O painel deve poder ser ocultado e ficar desativado na versão publicada, salvo decisão explícita.

### Movimento e câmera
- Separar velocidade de deslocamento, aceleração e sensibilidade de olhar.
- Evitar aceleração abrupta e rotação excessiva.
- Oferecer valores padrão confortáveis e um reset.
- Testar o controle no telefone, não apenas com mouse.
- Ajustar FOV e enquadramento para compensar o viewport portrait, preservando a sensação monumental.

### Áudio e identidade
- Usar som como parte da arquitetura: hums, pulsos, sinais, ruído controlado e transições.
- Fazer cada sala ter uma assinatura sonora, sem sobrecarregar a mixagem.
- Usar silêncio e contraste como recursos de composição.
- Sincronizar feedback visual e sonoro com eventos reais do puzzle.

### Escopo e validação
- Primeiro validar a sala benchmark e o conjunto de controles.
- Em seguida consolidar uma fatia vertical pequena e jogável.
- Só depois replicar módulos e expandir para as seis salas do lançamento inicial.
- Registrar problemas e evidências antes de alterar a arquitetura.

---

## 7. Modelos de prompt reutilizáveis

### A. Auditoria sem alterações
“Analise o Gizmo atual antes de modificar qualquer coisa. Descreva sua estrutura, componentes, recursos utilizados, interações funcionais, limitações e riscos. Não implemente mudanças. Separe fatos observados de hipóteses e indique quais pontos precisam de teste no dispositivo real.”

### B. Teste isolado de compatibilidade
“Crie um experimento mínimo e isolado para verificar [RECURSO]. Não altere outras partes do projeto. Inclua um modo visível de confirmar se funcionou, um fallback caso não esteja disponível e uma lista curta dos testes necessários no app real. Não declare compatibilidade sem evidência.”

### C. Alteração localizada
“Implemente somente [MUDANÇA]. Preserve integralmente os recursos existentes que não estejam diretamente envolvidos. Antes de concluir, verifique os fluxos relacionados, a responsividade e possíveis regressões. Informe o que foi alterado, o que foi testado e o que continua pendente.”

### D. Revisão de desempenho
“Revise o Gizmo com foco em desempenho mobile. Identifique custos de renderização, objetos e efeitos redundantes, alocações por frame, transparências, partículas e operações desnecessárias. Não remova qualidade visual sem propor uma alternativa. Separe problemas medidos de suspeitas e implemente otimizações em etapas pequenas.”

### E. Developer Panel funcional
“Crie ou revise um Developer Panel discreto e recolhível. Cada controle deve estar ligado a um parâmetro real, mostrar o valor atual, respeitar limites e oferecer reset. Agrupe controles por sistema. Não inclua controles sem efeito. Garanta que o painel possa ser ocultado e desativado na experiência publicada.”

---

## 8. Checklist rápido antes de considerar um Gizmo pronto

- [ ] O objetivo e o escopo estão claros.
- [ ] O estado anterior foi auditado e preservado.
- [ ] As tecnologias essenciais foram testadas no runtime atual.
- [ ] A interface responde ao tamanho real do contêiner.
- [ ] Os controles funcionam por toque no telefone.
- [ ] Áudio, sensores e permissões foram testados quando aplicáveis.
- [ ] Persistência foi testada sem presumir nuvem.
- [ ] O desempenho foi observado no dispositivo real.
- [ ] O Developer Panel não contém controles decorativos.
- [ ] A experiência continua compreensível sem ferramentas de debug.
- [ ] Alterações, limitações e resultados foram registrados.

---

## 9. Como usar este guia nas próximas conversas

Quando surgir uma dúvida:
1. identificar o tema (runtime, renderização, áudio, input, persistência, performance ou workflow);
2. consultar primeiro as referências relevantes deste documento;
3. verificar se a informação é oficial, relatada ou hipótese;
4. formular um teste pequeno no Pocket;
5. registrar o resultado aqui ou em um documento técnico específico;
6. só então incorporar a solução ao projeto.

**Princípio central:** estudar fora, testar dentro, registrar no GitHub. O objetivo não é acumular teoria nem construir a arquitetura mais complexa; é transformar cada descoberta em capacidade prática e reproduzível.
