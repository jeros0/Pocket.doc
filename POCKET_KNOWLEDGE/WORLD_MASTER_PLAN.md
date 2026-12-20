# WORLD MASTER PLAN — Pocket Games

> Documento mestre de planejamento territorial e identidade procedural do mundo.
> Escopo: orientar a evolução da cidade por regiões especializadas, preservando coerência global, determinismo e desempenho.

## 1. Objetivo

Construir uma cidade procedural com regiões que tenham identidade urbana, arquitetônica, ambiental e funcional próprias. O desenvolvimento deve ocorrer **uma região e um ciclo de especialização por vez**, sem tentar implementar todas as camadas simultaneamente.

Este documento é o mapa de longo prazo. Ele não substitui o painel **Status**, que continua sendo o registro de auditorias, decisões, implementações e validações efetivamente realizadas.

## 2. Princípios permanentes

1. **Auditar antes de implementar.** Identificar sistemas, dados e geradores existentes antes de propor mudanças.
2. **Uma região por ciclo.** Especializar uma área, validar e só então avançar.
3. **Uma camada principal por ciclo.** Evitar misturar arquitetura, vegetação, vias, mobiliário e simulação numa única alteração ampla.
4. **Reutilizar antes de duplicar.** Estender geradores, arquétipos, materiais e regras existentes sempre que possível.
5. **Identidade sem repetição mecânica.** Variar composição e detalhes de modo coerente, não por aleatoriedade irrestrita.
6. **Determinismo.** A mesma seed deve produzir o mesmo resultado, independentemente da ordem de geração ou carregamento dos chunks.
7. **Continuidade entre chunks.** Regras espaciais e elementos que cruzam fronteiras não podem produzir emendas visíveis.
8. **Desempenho mensurável.** Preservar instancing, geometria mesclada, materiais compartilhados, LOD e streaming. Medir antes/depois; não presumir ganhos.
9. **Validar visual e tecnicamente.** Comparar imagens, métricas, seed e comportamento antes de aprovar um ciclo.
10. **Registrar no Status.** Distinguir claramente auditoria, implementação, validação e pendências.

## 3. Mapa de regiões

As regiões abaixo são alvos de especialização. Sua existência como categoria neste plano **não significa que já estejam implementadas**.

### 3.1 Centro Denso
- Centro comercial e de serviços.
- Torres, edifícios de uso misto e residenciais de média/alta altura.
- Térreos comerciais, vitrines, letreiros, marquises e acessos.
- Calçadas legíveis, travessias, mobiliário urbano, pequenas praças e áreas de encontro.
- Variação de fachadas, volumetria, alturas, conservação e ocupação dos lotes.

### 3.2 Residencial de Classe Média
- Casas geminadas e isoladas, sobrados e pequenos edifícios.
- Ruas locais, calçadas, garagens, muros baixos, jardins e arborização de rua.
- Variação de lotes, recuos, fachadas e conservação.
- Pequenos comércios de bairro em eixos apropriados.

### 3.3 Alto Padrão
- Casas amplas, condomínios, edifícios residenciais diferenciados.
- Recuos maiores, jardins planejados, muros e acessos controlados.
- Materiais, paisagismo, iluminação e mobiliário de maior qualidade visual.
- Menor densidade e composição espacial mais aberta.

### 3.4 Popular / Baixa Renda
- Casas compactas, autoconstrução, ampliações incrementais e ocupação densa.
- Becos, vielas, escadarias e caminhos orgânicos onde a topografia justificar.
- Comércio informal e de proximidade, pequenos serviços e sinais de uso.
- Variação de conservação e materiais sem transformar a região em caricatura.

### 3.5 Industrial / Logística
- Galpões, armazéns, oficinas, pátios e instalações técnicas.
- Vias de serviço, docas, estacionamentos e áreas de carga.
- Cercas, muros, tubulações, tanques e infraestrutura compatível.
- Menos vegetação ornamental; vegetação concentrada em bordas e áreas residuais.

### 3.6 Rural / Periurbana
- Sítios, chácaras, fazendas, pequenas propriedades e estradas secundárias.
- Vegetação, campos, cercas, cursos d'água e relevo com transições graduais.
- Edificações esparsas e usos do solo compatíveis.
- Transição progressiva para áreas suburbanas.

### 3.7 Comercial de Baixa Densidade
- Lojas térreas, mercados, oficinas, postos e pequenos centros comerciais.
- Estacionamentos, recuos, acessos de veículos e fachadas voltadas à rua.
- Altura moderada e lotes maiores que os do centro denso.

### 3.8 Áreas de Transição
- Bordas entre regiões com mistura gradual de densidade, tipologia e paisagem.
- Evitar fronteiras abruptas e mudanças artificiais de uma quadra para outra.
- Usar campos contínuos de composição e regras de vizinhança.

## 4. Camadas transversais do mundo

Estas camadas devem ser consideradas em cada região, mas implementadas somente quando fizerem parte do ciclo aprovado.

### 4.1 Biomas e natureza
- Árvores por espécie, porte, idade e densidade.
- Arbustos, gramíneas, vegetação rasteira e cobertura do solo.
- Canteiros, jardins, praças, parques e vegetação espontânea.
- Margens de rios, áreas úmidas, encostas e vegetação de transição.
- Distribuição coerente com clima, relevo, uso do solo e densidade construída.

### 4.2 Geografia e terreno
- Colinas, vales, planícies, encostas e depressões.
- Rios, córregos, lagos e drenagem.
- Cortes, aterros, contenções e muros de arrimo quando necessários.
- Transições suaves entre terreno natural e áreas urbanizadas.
- Preservar acessibilidade, navegação e continuidade entre chunks.

### 4.3 Infraestrutura urbana
- Hierarquia viária: avenidas, coletoras, locais, serviço, becos e vielas.
- Calçadas, meio-fio, travessias, faixas e rampas.
- Praças, parques, estacionamentos, pontos de ônibus e terminais.
- Iluminação pública, semáforos, sinalização e placas.
- Redes e elementos técnicos apenas quando justificarem custo e legibilidade.

### 4.4 Vida e atividade
- Comércio formal e informal, serviços, oficinas e equipamentos públicos.
- Pontos de encontro, áreas de permanência e circulação de pedestres.
- Marcas de uso: toldos, mobiliário, objetos de fachada e manutenção desigual.
- Preparação para integração futura com NPCs, tráfego e simulação, sem antecipar sistemas não existentes.

### 4.5 Atmosfera e identidade visual
- Paletas por região e subárea.
- Materiais, desgaste, sujeira, conservação e sinais de exposição ao clima.
- Variação de iluminação e atmosfera sem depender de luz dinâmica excessiva.
- Identidade legível à distância e detalhes que recompensem observação próxima.

## 5. Sistemas técnicos e restrições

Toda especialização deve respeitar e validar:

- Seed e hash determinísticos.
- Geração independente da ordem de carregamento dos chunks.
- Continuidade nas bordas e nas estruturas que atravessam chunks.
- Streaming, descarregamento e regeneração.
- Limites de entidades por chunk e políticas de densidade.
- Instancing, geometria mesclada e compartilhamento de materiais.
- LOD de geometria e de simulação.
- Orçamento de vértices, draw calls, memória e tempo de geração.
- Compatibilidade com circulação e jogabilidade futura.
- Ausência de regressões em regiões já validadas.

Não alterar limites, parâmetros globais ou sistemas compartilhados sem justificar, medir e registrar o impacto.

## 6. Estado inicial conhecido — Centro Denso

**Referência:** auditoria `WORLD_MASTER_PLAN · CENTRO_DENSO · AUDITORIA_01`.

### 6.1 Situação estrutural observada
- Centro Denso ainda não é uma região independente; é aproximado por sobreposição de `compositionAt`.
- Limiar provisório de densidade: 0,70.
- Centralidade aproximada na origem, com alcance de 240u.
- Distritos comercial e misto participam da classificação.
- `centerFactor` influencia altura e achatamento do terreno.
- A malha viária e os sistemas existentes já fornecem base funcional para especialização.

### 6.2 Sistemas existentes identificados
- Terreno e distritos.
- Ruas, quadras e edifícios.
- Vegetação e mobiliário urbano.
- Chunks e streaming.
- Materiais, atmosfera e qualidade.
- Campo `compositionAt` disponível para consulta, ainda sem integração completa a todos os geradores.

### 6.3 Limitações visuais identificadas
- Footprints predominantemente alinhados aos eixos (0°/90°) e grade regular.
- Gramática de fachadas e janelas muito semelhante.
- Poucas paletas e variação de conservação restrita principalmente ao tom.
- Vizinhos podem repetir arquétipos sem regra de anti-repetição.
- Térreos comerciais pouco diferenciados; letreiros sem conteúdo textual.
- Quadras retangulares e poucas variações de espaços públicos.
- Vegetação pontual/ornamental, sem canteiros ou identidade de bioma.
- Faltam alguns elementos de uso urbano, como faixas, toldos, marquises, gradis e sinais de atividade.

### 6.4 Restrições de desempenho observadas
- Tetos por chunk relatados na auditoria: 90 edifícios, 220 plantas e 140 mobiliários.
- Uso de geometria mesclada, instancing, materiais compartilhados e LOD por chunk.
- Evitar luz dinâmica individual por lâmpada.
- Mais detalhes podem elevar vértices no LOD próximo, custo de geração e pressão sobre os tetos. Medir antes/depois.

## 7. Sequência de ciclos — Centro Denso

A sequência é uma orientação de prioridade, não uma autorização para executar todos os ciclos de uma vez.

| Ordem | Ciclo | Escopo principal | Estado |
|---|---|---|---|
| 01 | `ARCHITECTURAL_DIVERSITY_01` | Anti-repetição entre vizinhos; famílias e variações de fachadas, volumes, alturas e paletas nos arquétipos existentes | Em validação / execução conforme painel Status |
| 02 | `COMMERCIAL_GROUND_FLOOR_01` | Térreos comerciais, vitrines, entradas, letreiros e marquises | Pendente |
| 03 | `STREET_READABILITY_01` | Calçadas, meio-fio, travessias e leitura da rua | Pendente |
| 04 | `URBAN_GREENING_01` | Pocket parks, canteiros e vegetação urbana | Pendente |
| 05 | `URBAN_FURNITURE_01` | Mobiliário comercial, sinais de uso, toldos e elementos de permanência | Pendente |
| 06 | `URBAN_WEAR_01` | Conservação, desgaste, materiais e variações de idade | Pendente |

### 7.1 Regras do Ciclo 01
- Trabalhar com os seis arquétipos existentes antes de criar novos.
- Introduzir anti-repetição espacial coerente, sem aleatoriedade irrestrita.
- Variar fachadas, volumes secundários, alturas e paletas de forma determinística.
- Usar `compositionAt` e `centerFactor` sem alterar a centralidade global.
- Respeitar o limite conhecido de até 16 pavimentos.
- Garantir consistência entre chunks e independência da ordem de geração.
- Não alterar vegetação, biomas, pocket parks, malha viária ou outras regiões neste ciclo.
- Preservar instancing, geometria mesclada, materiais compartilhados, LOD, streaming e tetos por chunk.
- Comparar a mesma seed antes/depois, coletar métricas reais e registrar imagens.

## 8. Checklist global de planejamento

### Regiões
- [ ] Centro Denso
- [ ] Residencial de Classe Média
- [ ] Alto Padrão
- [ ] Popular / Baixa Renda
- [ ] Industrial / Logística
- [ ] Rural / Periurbana
- [ ] Comercial de Baixa Densidade
- [ ] Áreas de Transição

### Camadas transversais
- [ ] Biomas e natureza
- [ ] Geografia, relevo e drenagem
- [ ] Hierarquia viária e mobilidade
- [ ] Calçadas, travessias e acessibilidade
- [ ] Infraestrutura e serviços urbanos
- [ ] Comércio, serviços e equipamentos públicos
- [ ] Vida urbana e sinais de uso
- [ ] Atmosfera, materiais e identidade visual
- [ ] Integração futura com NPCs e simulação

### Qualidade técnica
- [ ] Determinismo por seed/hash
- [ ] Continuidade entre chunks
- [ ] Streaming e persistência
- [ ] LOD e instancing
- [ ] Orçamento de geometria e memória
- [ ] Métricas antes/depois
- [ ] Testes de regressão em regiões já validadas
- [ ] Evidência visual comparativa

## 9. Protocolo obrigatório de cada ciclo

1. Definir região, camada e objetivo mensurável.
2. Auditar sistemas, dados, geradores e limites existentes.
3. Registrar explicitamente o que pode e o que não pode mudar.
4. Implementar o menor conjunto coerente de alterações.
5. Testar a mesma seed e os mesmos cenários antes/depois.
6. Verificar chunks, fronteiras, regeneração e ordem de carregamento.
7. Comparar imagens e métricas reais de desempenho.
8. Corrigir regressões antes de aprovar.
9. Registrar no painel Status: identificador, escopo, arquivos/sistemas tocados, evidências, métricas, resultado e pendências.
10. Só então selecionar o próximo ciclo.

## 10. Separação dos registros

- **WORLD_MASTER_PLAN.md:** visão global, regiões, camadas, prioridades e checklist de longo prazo.
- **Painel Status:** histórico factual de auditorias, implementações, testes e validações.
- **Documentos técnicos especializados:** detalhes de arquitetura, algoritmos e decisões de cada sistema.
- **Conversas e prompts:** discussão e instruções de trabalho; não substituem os registros permanentes.

---

**Regra final:** enriquecer o mundo sem perder coerência, determinismo, legibilidade ou desempenho. Uma região bem resolvida vale mais do que muitas regiões parcialmente implementadas.
