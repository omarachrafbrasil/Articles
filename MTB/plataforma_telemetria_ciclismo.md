<!--
File:        plataforma_telemetria_ciclismo.md
Author:      Omar Achraf / omarachraf@gmail.com | omar@uvsbr.com.br
Date:        Created: 2026-11-24   Updated: 2026-11-26
Version:     1.0
Description: Strategic and technical concept document for the UVSBR cycling
             telemetry, benchmarking and intelligence platform (MTB Downhill and
             Enduro first). Covers vision, product modules, 3D replay and digital
             twin (desktop, mobile, VR and AR), telemetry acquisition and session
             data format, data quality per device, terrain and land cover data,
             real-time telemetry, distributed processing, trail difficulty
             classification, architecture, data model, LGPD and legal aspects,
             security, business model, costs and licensing, current
             implementation status, roadmap, risks, glossary and references.
             Markdown anchors follow the Markdown Preview Enhanced (MPE) rules.
-->

# Plataforma de Telemetria, Benchmarking e Inteligência para Ciclismo

> **Documento de concepção estratégica e técnica** | **Versão:** `1.0` | **Data:** `2026-11-26` | **Status:** documento de trabalho, sujeito a validação técnica, comercial e jurídica

**Responsável:** Omar Achraf, Engenheiro de Computação
**Contato:** <omarachraf@gmail.com> | <omar@uvsbr.com.br>
**Organização:** **UVSBR – Unmanned Vehicle Systems do Brasil** — <https://uvsbr.com.br>

---

## Sumário

**Parte I: Visão e Estratégia**

1. [Resumo Executivo](#resumo-executivo)
2. [Visão, Propósito e Posicionamento](#visão-propósito-e-posicionamento)
   * [Princípios](#princípios)
3. [Problema e Oportunidade](#problema-e-oportunidade)
4. [Públicos, Usuários e Clientes](#públicos-usuários-e-clientes)
   * [Modalidades](#modalidades)

**Parte II: Produto**

5. [Produto e Módulos Funcionais](#produto-e-módulos-funcionais)
6. [Perfil do Atleta, Bicicletas e Equipamentos](#perfil-do-atleta-bicicletas-e-equipamentos)
   * [Cadastro Progressivo](#cadastro-progressivo)
   * [Snapshot de Configuração por Sessão](#snapshot-de-configuração-por-sessão)
7. [Replay 3D e Gêmeo Digital](#replay-3d-e-gêmeo-digital)
   * [Modos de Visualização](#modos-de-visualização)
   * [Realidade Virtual e Maquete em Realidade Mista](#realidade-virtual-e-maquete-em-realidade-mista)
   * [Gráficos da Sessão](#gráficos-da-sessão)
   * [Sessões sem GNSS](#sessões-sem-gnss)
8. [Segmentos Repetíveis e Benchmarking](#segmentos-repetíveis-e-benchmarking)
   * [Alinhamento entre Passagens](#alinhamento-entre-passagens)
   * [Condições do Ensaio](#condições-do-ensaio)
9. [Classificação de Dificuldade de Trechos](#classificação-de-dificuldade-de-trechos)
   * [Referência IMBA TDRS](#referência-imba-tdrs)
   * [Métricas Mensuráveis pela Telemetria](#métricas-mensuráveis-pela-telemetria)
   * [Classificação da Comunidade](#classificação-da-comunidade)

**Parte III: Engenharia**

10. [Telemetria, Sensores e Aquisição](#telemetria-sensores-e-aquisição)
    * [Smartphone como Primeiro Coletor](#smartphone-como-primeiro-coletor)
    * [Fusão de Atitude e Montagem](#fusão-de-atitude-e-montagem)
    * [Taxa de Amostragem e Decimação](#taxa-de-amostragem-e-decimação)
    * [Sensores Externos](#sensores-externos)
11. [Formato de Dados da Sessão](#formato-de-dados-da-sessão)
    * [Arquivo CSV da Sessão](#arquivo-csv-da-sessão)
    * [Arquivo de Metadados](#arquivo-de-metadados)
    * [Processamento no Replay](#processamento-no-replay)
12. [Qualidade de Dados e Perfil de Dispositivo](#qualidade-de-dados-e-perfil-de-dispositivo)
13. [Relevo, Cobertura do Solo e Mundo 3D](#relevo-cobertura-do-solo-e-mundo-3d)
    * [Fontes de Elevação](#fontes-de-elevação)
    * [Fontes de Cobertura do Solo](#fontes-de-cobertura-do-solo)
    * [Pacote de Mundo Pré-Montado](#pacote-de-mundo-pré-montado)
14. [Telemetria em Tempo Real e Gêmeo ao Vivo](#telemetria-em-tempo-real-e-gêmeo-ao-vivo)
    * [Enlace de Rádio LoRa](#enlace-de-rádio-lora)
    * [Orçamento de Latência e Banda](#orçamento-de-latência-e-banda)
15. [Arquitetura Tecnológica](#arquitetura-tecnológica)
    * [Camadas do Aplicativo Móvel](#camadas-do-aplicativo-móvel)
    * [Infraestrutura Inicial](#infraestrutura-inicial)
    * [Sincronização Offline](#sincronização-offline)
16. [Processamento Distribuído e Reprocessamento](#processamento-distribuído-e-reprocessamento)
17. [Dados, IA e Inteligência Técnica](#dados-ia-e-inteligência-técnica)
18. [Modelo de Dados e Rastreabilidade](#modelo-de-dados-e-rastreabilidade)
    * [Tabelas Iniciais](#tabelas-iniciais)

**Parte IV: Governança**

19. [Privacidade, LGPD e Governança](#privacidade-lgpd-e-governança)
20. [Outros Aspectos Jurídicos e Regulatórios](#outros-aspectos-jurídicos-e-regulatórios)
21. [Segurança da Informação e Continuidade](#segurança-da-informação-e-continuidade)

**Parte V: Negócio**

22. [Modelo de Negócios e Monetização](#modelo-de-negócios-e-monetização)
23. [Estratégia Comercial e Aquisição de Usuários](#estratégia-comercial-e-aquisição-de-usuários)
24. [Custos e Licenciamento da Plataforma](#custos-e-licenciamento-da-plataforma)

**Parte VI: Execução**

25. [Operação, Suporte e Qualidade](#operação-suporte-e-qualidade)
26. [Estado Atual da Implementação](#estado-atual-da-implementação)
27. [Roadmap Incremental](#roadmap-incremental)
28. [Métricas de Sucesso](#métricas-de-sucesso)
29. [Riscos, Limitações e Mitigação](#riscos-limitações-e-mitigação)
30. [Decisões Recomendadas para a Primeira Versão](#decisões-recomendadas-para-a-primeira-versão)

**Anexos**

31. [Glossário](#glossário)
32. [Referências](#referências)
33. [Apêndice A: Entidades Conceituais](#apêndice-a-entidades-conceituais)
34. [Apêndice B: Checklist de Conformidade](#apêndice-b-checklist-de-conformidade)
35. [Apêndice C: Convenção de Eixos e Atitude](#apêndice-c-convenção-de-eixos-e-atitude)
36. [Histórico de Revisões](#histórico-de-revisões)
37. [Encerramento](#encerramento)

---

# Parte I: Visão e Estratégia

## Resumo Executivo

A proposta é desenvolver uma plataforma digital de **telemetria, replay 3D, análise comparativa e inteligência de uso real para ciclismo**, começando por Mountain Bike (MTB), especialmente **Downhill (DH)** e **Enduro**.

A plataforma não deve ser apenas mais um aplicativo de GPS ou registro de atividades. Seu diferencial é correlacionar:

* dados objetivos de sensores e localização;
* características do atleta;
* bicicleta, componentes e configurações efetivamente utilizados;
* características do percurso, do relevo, da vegetação e das condições ambientais;
* relatos subjetivos do piloto;
* eventos detectados durante a atividade (saltos, impactos, curvas);
* comparações repetíveis entre sessões e pilotos;
* análises e relatórios úteis para atletas, oficinas, equipes, organizadores, bike parks e fabricantes.

O conceito central é **transformar uma sessão esportiva em um ensaio de campo documentado e comparável**. Um mesmo segmento percorrido diversas vezes permite observar diferenças de tempo, velocidade, trajetória, impactos, aceleração, comportamento da suspensão e consistência. Para que essas diferenças sejam confiáveis, é preciso registrar as condições do teste, a qualidade dos sensores e a incerteza das medições.

A plataforma começa com o **smartphone** como coletor de GNSS, acelerômetro, giroscópio e barômetro, e evolui para sensores externos Bluetooth Low Energy (BLE) e ANT+, sensores de curso de suspensão, velocidade de roda, cadência, frequência cardíaca, potência e pressão.

**O que já existe (novembro de 2026):**

* aplicativo multiplataforma em **.NET MAUI (C#)** para Android e iOS, com fusão de atitude, detecção de montagem, amostragem estável a 100 Hz e gravação da sessão em CSV com metadados do aparelho;
* **replay 3D em WebGL (three.js)** que roda no navegador, dentro do aplicativo e em óculos de realidade virtual (Meta Quest 3), com terreno procedural, gráficos da sessão, modo sem GNSS, VR estéreo e maquete em realidade mista.

A monetização pode combinar assinaturas de atletas, serviços para oficinas e equipes, soluções para eventos e bike parks, estudos técnicos para fabricantes, patrocínios e relatórios agregados. **A independência técnica é essencial:** patrocinadores e clientes podem financiar estudos e exposição, mas não controlam metodologia nem conclusões.

**Recomendação principal:** validar primeiro um fluxo completo de MTB com um pequeno grupo de pilotos: cadastrar atleta e bicicleta, registrar sessão, associar equipamento e setup, definir segmento, repetir a descida, visualizar o replay e produzir uma comparação compreensível.

---

## Visão, Propósito e Posicionamento

**Visão:** construir uma plataforma internacional de inteligência de ciclismo baseada em dados reais de campo, conectando atletas, equipamentos, percursos, oficinas, equipes, organizadores, bike parks e fabricantes.

**Propósito:** ajudar atletas a compreender melhor sua pilotagem e seu equipamento; permitir que profissionais comparem configurações e intervenções; oferecer à indústria evidências de uso real em diferentes terrenos, modalidades e perfis de piloto.

**Posicionamento conceitual:**

* *Real-World Cycling Telemetry & Intelligence*
* *Field Testing as a Service for MTB*

A marca deve ser ampla o suficiente para expansão futura além do MTB, sem perder o foco inicial.

### Princípios

| Princípio | Significado prático |
|---|---|
| Evidência antes de opinião | Distinguir medição, inferência, relato e estimativa em todo dado exibido |
| Repetibilidade | Comparar apenas condições equivalentes (segmento, setup, clima, versão da trilha) |
| Rastreabilidade | Registrar equipamento, configuração, sensor, calibração, versão de software e versão do algoritmo |
| Transparência | Mostrar limitações, qualidade e incerteza ao lado do resultado |
| Privacidade por concepção | Minimização, consentimento granular e segregação desde o primeiro protótipo |
| Independência técnica | Estudos patrocinados com metodologia e conclusões protegidas por contrato |
| Evolução incremental | Cada fase validada com uso real antes da seguinte |
| Dado bruto imutável | O bruto nunca é alterado; todo derivado é reprocessável a partir dele |

---

## Problema e Oportunidade

Atletas registram distância, velocidade, elevação e tempo, mas não dispõem de uma forma integrada de relacionar esses dados com setup, componentes, comportamento dinâmico e percepção subjetiva. Oficinas e preparadores recebem feedback pouco estruturado. Fabricantes precisam compreender como produtos se comportam fora de ambientes controlados, em diferentes terrenos e com pilotos de níveis distintos.

**Problemas a resolver:**

* dados de atividade dispersos em vários aplicativos;
* ausência de histórico preciso do setup por sessão;
* dificuldade para repetir e comparar o mesmo trecho;
* relatos subjetivos sem referência temporal ou espacial;
* falta de dados instrumentados sobre suspensão e impactos;
* ausência de um formato comum de ensaio de campo;
* classificação de dificuldade de trilhas subjetiva e inconsistente entre regiões;
* dificuldade para transformar dados brutos em informação acionável.

**Hipótese de valor:** se a plataforma tornar simples registrar sessões, associar equipamento e setup, repetir segmentos e interpretar diferenças, atletas e profissionais tomarão decisões melhores sobre pilotagem, manutenção e configuração. **Essa hipótese precisa ser validada** com entrevistas, protótipos e uso real.

---

## Públicos, Usuários e Clientes

| Público | Necessidade principal | Oferta | Receita potencial |
|---|---|---|---|
| Ciclista amador | Evolução, histórico, comparação, diversão | App, replay 3D, comparação | Gratuito ou Premium |
| Piloto experiente ou profissional | Análise detalhada, consistência, setup | Comparação de segmentos, relatórios | Premium, equipe, patrocínio |
| Oficina | Histórico de manutenção, validação pós-serviço | Painel de clientes, snapshot, antes/depois | Plano profissional |
| Preparador de suspensão | Comparar regulagens e comportamento | Ferramenta profissional, vibração por trecho | Plano profissional |
| Equipe e treinador | Comparar pilotos, treinos e equipamentos | Painel de equipe | Plano de equipe |
| Organizador de evento | Experiência digital, análise do percurso | Replay, gêmeo ao vivo, estatísticas | Licença por evento |
| Bike park | Uso e manutenção das trilhas | Mapa de desgaste, classificação de trechos | Painel de operação |
| Fabricante | Evidência de uso real | Estudos de campo com protocolo | Contratos B2B |
| Patrocinador | Exposição e ativação de marca | Conteúdo, eventos, séries de estudos | Patrocínio e mídia |
| Federação ou confederação | Participação e apoio a eventos | Dados agregados, ferramentas de evento | Projetos institucionais |

### Modalidades

* **Fase inicial:** MTB Downhill e Enduro.
* **Expansões possíveis:** BMX/Bicicross, XC, Trail, ciclismo de estrada e Gravel.
* O núcleo de dados deve ser genérico, com módulos específicos por modalidade. Não se propõe expansão para automobilismo nesta linha de produto.

---

# Parte II: Produto

## Produto e Módulos Funcionais

**Aplicativo do atleta:**

* perfil esportivo e cadastro de bicicletas e componentes;
* configuração da bicicleta com snapshot por sessão;
* conexão e gerenciamento de sensores;
* registro de sessão com gravação local garantida;
* mapa, trilha GNSS e estatísticas;
* replay 3D (tela, celular e VR/AR);
* diário de pilotagem e comentários por texto ou voz;
* histórico e comparação;
* compartilhamento controlado (arquivo CSV, link);
* exportação e exclusão de dados conforme os direitos aplicáveis.

**Módulo de trilhas e segmentos:**

* cadastro de trilhas, segmentos e versões do percurso;
* linha de referência, limites espaciais, comprimento e desnível;
* obstáculos, pontos de interesse e condições observadas;
* classificação de dificuldade medida e votada;
* comparação de passagens.

**Painel profissional:**

* atletas e bicicletas autorizados;
* histórico de configurações;
* comparação antes/depois de manutenção;
* relatórios, anotações e exportação de dados autorizados;
* gestão de equipes ou clientes.

**Módulo de eventos:**

* cadastro de eventos, categorias e participantes;
* percurso e segmentos;
* coleta de sessões e estatísticas;
* replay, gêmeo ao vivo e conteúdo;
* painéis para organizadores e patrocinadores;
* gestão de consentimentos.

> ⚠️ **Cronometragem:** GNSS de smartphone **não** substitui cronometragem oficial. Resultados oficiais exigem sistemas homologados ou integração com a solução oficial do evento.

**Estudos para fabricantes:** protocolo de campo; seleção de pilotos e equipamentos; instrumentação e calibração; coleta em diferentes terrenos; análise comparativa; relatório técnico com metodologia e limitações; contratos de confidencialidade e direitos de uso.

---

## Perfil do Atleta, Bicicletas e Equipamentos

O cadastro deve ser **progressivo, modular e opcional**. Não se exige um formulário extenso para começar a gravar uma sessão.

| Grupo | Campos | Observação |
|---|---|---|
| Perfil do atleta | identificador interno, nome ou nome esportivo, faixa etária, altura e peso (opcionais), modalidade, experiência, preferências | Medidas extras só com finalidade técnica clara |
| Preparação física | tipo, duração e intensidade do treino, frequência semanal, FC e zonas, potência, cadência, esforço percebido, recuperação | Sempre opcional |
| Bicicleta | modalidade, fabricante, modelo, ano, tamanho, material, geometria, peso | Número de série opcional e protegido |
| Transmissão e rodas | rodas, aros, cubos, pneus, freios, discos, pedivela, coroa, cassete, relação | |
| Cockpit | guidão, mesa, selim, canote, pedais | |
| Suspensão | garfo e amortecedor (marca, modelo, ano, curso), pressão ou mola, sag, compressão, retorno, tokens, espaçadores, data e responsável | Base para comparações de regulagem |
| Pneus | modelo, largura, carcaça, composto, tubeless ou câmara, pressão dianteira e traseira, data da medição, temperatura, piso | Pressão é variável crítica de ensaio |

Informações de saúde, lesões, dieta e biometria são **opcionais** e tratadas como dados de maior risco. Não coletar por curiosidade.

### Cadastro Progressivo

1. Perfil mínimo.
2. Primeira bicicleta.
3. Setup básico (pressões e sag).
4. Sensores disponíveis (detectados automaticamente quando possível).
5. Campos avançados.
6. Treino e nutrição, sempre opcionais.

### Snapshot de Configuração por Sessão

Cada sessão guarda um **snapshot imutável** (ou versionado) da configuração usada. Se a pressão do amortecedor mudar de 180 para 190 PSI, as sessões antigas continuam associadas ao valor histórico correto. Alterações futuras no cadastro nunca reescrevem a configuração histórica.

---

## Replay 3D e Gêmeo Digital

O replay 3D é o primeiro produto visível da plataforma. É um único código **WebGL (three.js)**, empacotado num arquivo (`three.bundle.js`), que roda:

| Ambiente | Como | Observação |
|---|---|---|
| Navegador de PC | Página do site em HTTPS | Perfil gráfico completo |
| Celular (navegador) | Mesma página | Perfil gráfico leve automático |
| Aplicativo MAUI | `HybridWebView` com os arquivos em `Resources/Raw/wwwroot` | Sessão enviada pelo C# sem arquivo intermediário |
| Meta Quest 3 | Navegador do óculos, botões VR e Maquete AR | WebXR exige HTTPS |
| PC com óculos via streaming | Navegador com runtime OpenXR (Virtual Desktop VDXR, Quest Link) | Usa a GPU do PC |

**Elementos do mundo:** céu procedural usado também como mapa de ambiente (iluminação PBR), saída sRGB com tone mapping ACES, sombras que seguem a bike, terreno escavado ao longo da trilha com cores por inclinação (terra, grama, rocha), árvores, pedras e grama instanciadas, faixa da trilha colorida por evento (normal, no ar, impacto) e linha da trajetória real com os arcos de salto.

### Modos de Visualização

| Modo | Tela | VR |
|---|---|---|
| 3ª pessoa | Atrás da bike, suavizado | Atrás da bike, horizonte fixo, giro suavizado |
| 1ª pessoa | Guidão, inclina com a bike | Guidão, horizonte fixo (o mundo não inclina) |
| Drone | Órbita com mouse e zoom com a roda | Parado no alto; analógico esquerdo gira 30° e sobe 10° por toque; direito dá zoom |
| Do alto | | Visão geral 14 m atrás e 7 m acima |

A escolha de câmera é compartilhada entre a página e o VR.

### Realidade Virtual e Maquete em Realidade Mista

* **VR estéreo:** a cena em profundidade, com painéis 3D de dados, opções e gráficos, operados por raio do controle ou pinça da mão. Para limitar enjoo, o horizonte é sempre fixo e as rotações do usuário são em passos.
* **Maquete AR (Quest 3, passthrough):** a trilha vira uma miniatura de cerca de 1,2 m sobre uma mesa real. O terreno é recortado no quadrado da mesa, a bike é ampliada e marcada por um pino.
* **Controles:** gatilho nos painéis executa a opção ou posiciona o tempo no gráfico; gatilho fora dos painéis é play/pausa; grip muda a velocidade; analógico direito controla o tempo.

### Gráficos da Sessão

Painel com G total, roll, pitch e altitude ao longo de toda a sessão, com cursor sincronizado ao replay; clicar no gráfico posiciona o replay no instante escolhido. O mesmo componente é usado na página e dentro do VR.

### Sessões sem GNSS

Sessões sem trilha GNSS (ambiente interno, emulador, aparelho sem fix) abrem em **modo só de atitude**: a bike fica parada e o replay mostra roll, pitch, G, saltos e altitude barométrica. A inclinação desenhada é limitada a ±70° de roll e ±60° de pitch para o modelo não atravessar o terreno; o HUD e os gráficos mostram os valores medidos.

---

## Segmentos Repetíveis e Benchmarking

O segmento repetível é um dos diferenciais mais importantes. Um segmento registra: identificador; nome e localização; coordenadas de início e fim; linha de referência; comprimento e desnível; perfil de elevação; modalidade e tipo de terreno; versão do percurso; obstáculos e pontos de referência; histórico de alterações.

**Comparações possíveis:** tempo total e parciais; velocidade por posição; trajetória; aceleração longitudinal e lateral; roll, pitch e yaw; impactos e vibração; tempo no ar; curso de suspensão (quando medido); cadência, potência e frequência cardíaca; consistência entre passagens.

### Alinhamento entre Passagens

O alinhamento deve ser **espacial ou por eventos**, não apenas por timestamp. Métodos possíveis: distância ao longo do percurso, map matching, janelas espaciais, pontos de referência, interpolação controlada e *dynamic time warping* quando validado.

### Condições do Ensaio

Registrar: umidade e chuva recente; temperatura e vento; condição do solo; tráfego; alterações da trilha; pneus e pressões; bicicleta e setup; horário; manutenção recente; aparelho e montagem do sensor.

> Mais rápido não significa necessariamente mais seguro, confortável ou tecnicamente melhor. Separar performance, comportamento dinâmico, conforto percebido, consistência e preferência subjetiva. Diferenças de décimos de segundo só são significativas quando precisão e repetibilidade forem suficientes; GNSS de celular não sustenta precisão centimétrica nem cronometragem oficial.

---

## Classificação de Dificuldade de Trechos

Objetivo: atribuir a cada trecho uma classificação compatível com as cores usadas em bike parks (branco, verde, azul, preto, duplo preto), combinando medição e opinião da comunidade, sempre mostrando as duas separadamente.

### Referência IMBA TDRS

O *Trail Difficulty Rating System* da IMBA é a referência mais usada. Ele considera largura da trilha, superfície, inclinação média, inclinação máxima, obstáculos naturais e elementos técnicos construídos. Valores de inclinação da tabela IMBA (2004):

| Classe | Símbolo | Inclinação média | Inclinação máxima |
|---|---|---|---|
| Mais fácil | Círculo branco | menos de 5% | até 10% |
| Fácil | Círculo verde | 5% ou menos | até 15% |
| Mais difícil | Quadrado azul | 10% ou menos | 15% ou mais |
| Muito difícil | Diamante preto | 15% ou menos | 15% ou mais |
| Extremamente difícil | Duplo diamante preto | 20% ou menos | 15% ou mais |

A própria IMBA reconhece que a avaliação não é totalmente objetiva e que uma trilha pode ser azul numa região e preta em outra; o importante é a consistência local.

### Métricas Mensuráveis pela Telemetria

| Métrica | Fonte | Uso na classificação |
|---|---|---|
| Inclinação média e máxima (trecho ≥ 3 m) | Barômetro ou relevo + distância GNSS | Mapeamento direto na tabela IMBA |
| Rugosidade da superfície | RMS ponderado da aceleração vertical (ISO 2631-1, ponderação Wk) | Equivale ao critério de superfície; precisa de normalização por velocidade e por bicicleta |
| Obstáculos e saltos | Picos de impacto (> 2,2 G) e tempo no ar (< 0,35 G) | Densidade de eventos por 100 m |
| Curvas fechadas | Taxa de guinada e aceleração lateral | Exigência técnica de curva |
| Velocidade típica | GNSS (Doppler) | Contexto para normalizar as demais |

**Não mensurável pelo celular:** largura da trilha e altura dos obstáculos. Esses critérios vêm do cadastro do trecho ou da comunidade.

**Cuidados:** a vibração medida depende de suspensão, pressão dos pneus, velocidade e ponto de fixação do sensor. Os limiares devem ser calibrados (por bicicleta ou por perfil de aparelho) e a classificação medida deve ser apresentada com o nível de confiança.

### Classificação da Comunidade

* Voto por trecho, ponderado pela experiência declarada do votante.
* Exibição lado a lado: **medida** (telemetria) e **comunidade** (média dos votos).
* Os votos servem para calibrar os limiares da classificação medida ao longo do tempo.
* **Monitoramento de desgaste:** aumento de rugosidade de um trecho entre meses indica erosão ou buracos se formando; informação de alto valor para bike parks e mantenedores de trilha.

---

# Parte III: Engenharia

## Telemetria, Sensores e Aquisição

### Smartphone como Primeiro Coletor

* GNSS: latitude, longitude, altitude, velocidade, rumo e precisão estimada;
* acelerômetro (em G) e giroscópio (em rad/s);
* barômetro, quando presente (altitude relativa com ruído de decímetros);
* timestamps e indicadores de qualidade.

**Limitações do smartphone:**

* taxa de amostragem variável entre aparelhos e sistemas;
* filtros do sistema operacional;
* orientação e fixação do aparelho;
* ruído, vibração e **saturação** (muitos acelerômetros limitam em ±8 G);
* altitude GNSS com erro vertical de 1,5 a 3 vezes o horizontal e saltos quando muda a constelação usada;
* perda de sinal GNSS em mata fechada e encostas;
* bateria e restrições de execução em segundo plano (serviço *foreground* no Android; políticas próprias no iOS).

A coleta inicial prioriza primeiro plano e testes controlados. Não prometer coleta contínua confiável com tela apagada sem validar cada plataforma.

### Fusão de Atitude e Montagem

* **Filtro complementar** com peso 0,96 para o giroscópio e 0,04 para o acelerômetro, ângulos em quatro quadrantes (−180° a +180°).
* **Convenção:** regra da mão direita em torno dos eixos da bicicleta; roll positivo é inclinação para a direita, pitch positivo é nariz para cima (ver [Apêndice C](#apêndice-c-convenção-de-eixos-e-atitude)).
* **Detecção de montagem** no início da sessão e a cada "Tarar": aparelho **deitado** (tela para cima, topo para a frente) ou **em pé** (retrato, tela voltada para o ciclista), pela direção da gravidade, com o mapeamento de eixos correspondente.
* **Tara:** zera o offset de roll e pitch com o aparelho parado na posição de referência.

### Taxa de Amostragem e Decimação

* O sensor é lido na taxa máxima disponível e **decimado com fase travada para 100 Hz**: uma amostra é aceita quando atinge o próximo instante previsto, e o instante seguinte avança exatamente um período. A média fica em 100 Hz para qualquer taxa nativa acima disso, sem o *aliasing* de um simples limiar de intervalo.
* O controle de tempo usa relógio monotônico (`Stopwatch`), imune a ajustes do relógio do sistema; o timestamp gravado é UTC em milissegundos.
* A taxa média real de cada sessão fica registrada nos metadados.

### Sensores Externos

Cinta cardíaca, cadência, velocidade de roda, potência, pressão, temperatura, deslocamento de suspensão, IMU externa e sensores específicos de amortecedor, via BLE ou ANT+ (a compatibilidade depende do aparelho, do perfil e das permissões).

* **Curso de suspensão:** o acelerômetro do celular não mede deslocamento do garfo ou amortecedor. Usar sensor linear, potenciômetro, sensor magnético ou dispositivo dedicado, com montagem repetível e calibração.
* **Pressão interna** exige instrumentação apropriada e procedimento seguro do fabricante.
* Cada canal registra identificador, sensor, tipo de medição, unidade, eixo, taxa, timestamp, valor, calibração, qualidade e origem.
* **Sincronização:** relógios monotônicos, estimativa de desvio entre dispositivos, número de sequência, identificação de perdas, referência ao tempo GNSS.

---

## Formato de Dados da Sessão

### Arquivo CSV da Sessão

Arquivo `sessions/mtb_AAAAMMDD_HHMMSS.csv`, gravado continuamente por uma tarefa em segundo plano que esvazia a fila de frames a cada 200 ms (sem perda de frames, independente da duração). Cultura invariante: ponto decimal, vírgula como separador, campo vazio para valor ausente. Uma linha por amostra da IMU (cerca de 100 Hz); os campos GNSS repetem o último fix até o próximo (cerca de 1 Hz).

| Coluna | Tipo | Unidade e origem |
|---|---|---|
| `TimestampUtcMs` | inteiro | Época Unix em ms (UTC) |
| `AccX`, `AccY`, `AccZ` | real | G, acelerômetro (+1 G no eixo que aponta para cima em repouso) |
| `GyroX`, `GyroY`, `GyroZ` | real | rad/s, giroscópio |
| `PitchDeg`, `RollDeg` | real | graus, atitude fundida já com a tara aplicada |
| `PitchOffsetDeg`, `RollOffsetDeg` | real | graus, offsets de tara vigentes |
| `GTotal`, `GLinear` | real | G, módulo da aceleração e desvio de 1 G |
| `PressureHpa` | real ou vazio | hPa, barômetro |
| `BaroRelAltM` | real ou vazio | m, altitude relativa ao início da sessão |
| `Lat`, `Lon`, `GpsAltM` | real ou vazio | graus e m, último fix GNSS |
| `SpeedMs`, `CourseDeg`, `GpsAccuracyM` | real ou vazio | m/s, graus, m |
| `GpsFixUtcMs` | inteiro ou vazio | Época Unix em ms do fix GNSS |

Tamanho de referência: cerca de 2,6 MB por 2 minutos a 100 Hz. Sessões longas devem ser comprimidas para envio.

### Arquivo de Metadados

Arquivo `<sessão>.meta.json` gerado ao final da sessão (sem reflexão, compatível com AOT no iOS):

| Campo | Conteúdo |
|---|---|
| `formatVersion` | Versão do formato |
| `attitudeConvention` | Convenção de roll e pitch usada na gravação |
| `installId` | UUID aleatório da instalação (não derivado de hardware) |
| `app` | Nome, versão e build |
| `device` | Fabricante, modelo, plataforma, versão do sistema, tipo |
| `sensors` | Presença de acelerômetro, giroscópio e barômetro |
| `session` | Início e fim UTC, frames, primeiro e último timestamp, taxa média, taxa medida ao parar, nome do CSV |

### Processamento no Replay

1. Normalização dos nomes de campos (CSV ou JSON, aceitando apelidos).
2. Extração de um registro por fix GNSS distinto.
3. Conversão geodésica para plano local (x leste, z sul, em metros).
4. Suavização dos fixes e interpolação Catmull-Rom entre eles.
5. Reamostragem uniforme a 20 Hz: roll e pitch pela média, **G pelo pico** (preserva impactos e saltos).
6. Altitude: barômetro ancorado na altitude GNSS, ou altitude GNSS suavizada quando não há barômetro.
7. Arcos de salto reconstruídos pelo tempo no ar: *h = g·T²/8*.
8. Rumo derivado da trajetória interpolada, contínuo (sem saltos de ±180°).

No aplicativo, a sessão é decimada de 100 para 25 Hz antes de ir ao replay, mantendo em cada bloco a linha com maior |G − 1|; uma sessão de 2,6 MB vira cerca de 650 KB.

---

## Qualidade de Dados e Perfil de Dispositivo

A qualidade de cada sessão é medida e enviada junto com os dados, porque o mesmo modelo de celular pode gerar dados ruins se mal fixado, e um aparelho simples bem preso pode gerar dados ótimos.

| Indicador | Como medir |
|---|---|
| Taxa real da IMU e regularidade | Média e dispersão do intervalo entre amostras |
| Amostras perdidas e lacunas | Intervalos acima de um limite |
| Ruído em repouso | Desvio padrão do acelerômetro e bias do giroscópio durante a tara |
| Saturação | Amostras no limite da faixa do acelerômetro |
| GNSS | Precisão mediana, taxa de fixes, trechos sem sinal |
| Barômetro | Presença e ruído |
| Montagem | Detectada (deitado ou em pé) e declarada (guidão, mesa, peito, bolso) |
| Capacidades do sensor (Android) | Faixa, resolução e intervalo mínimo informados pelo `SensorManager` |

**Uso:** cada componente recebe uma nota de 0 a 100. Na fusão de várias descidas, cada sessão entra com peso proporcional à nota do componente relevante (por exemplo, nota GNSS para refinar o traçado, nota IMU para a classificação de vibração), com descarte abaixo de um mínimo. Com volume, uma tabela agregada por modelo de aparelho mostra quais celulares geram dados confiáveis.

---

## Relevo, Cobertura do Solo e Mundo 3D

### Fontes de Elevação

A distinção essencial é entre **DSM** (superfície, inclui copas e construções) e **DTM** (terreno). Para trilhas em mata, interessa o DTM.

| Fonte | Resolução | Tipo | Licença | Observação |
|---|---|---|---|---|
| **ANADEM** (ANA + IPH/UFRGS) | 30 m | DTM | Aberto | América do Sul; remove o viés da vegetação do Copernicus GLO-30; erro médio reduzido de 9,6 m para 1,5 m. **Fonte preferencial no Brasil** |
| Copernicus GLO-30 (ESA) | 30 m | DSM | Gratuita mundial (exceto Armênia e Azerbaijão) | Inclui vegetação e construções |
| SRTM / NASADEM (NASA) | 30 m | DSM | Domínio público | Mais antigo |

**Integração com a telemetria:** o relevo de 30 m descreve as redondezas; o traçado fino vem da sessão. O terreno é interpolado (bicúbica para 1 a 2 m), recebe microrrelevo procedural e é escavado ao longo da trilha. A altitude medida na trilha corrige o relevo vizinho. Para aparelhos **sem barômetro**, a altitude do relevo na posição GNSS substitui a altitude GNSS, que é muito mais ruidosa.

### Fontes de Cobertura do Solo

| Fonte | Resolução | Licença | Uso |
|---|---|---|---|
| ESA WorldCover | 10 m | CC BY 4.0 | 11 classes globais (árvores, arbustos, campo, cultivo, construído, solo exposto, água…) |
| MapBiomas | 30 m | Aberto (com atribuição) | Brasil; mais classes (tipos de floresta, campo nativo, afloramento rochoso); série anual |

Cada classe vira uma receita de cenário (densidade e tipo de árvores, grama, arbustos, rocha). Licenças CC BY exigem crédito visível ("Contém dados ESA WorldCover / ANADEM").

### Pacote de Mundo Pré-Montado

1. Usuário marca um ponto (ou o app usa o GNSS da largada, se houver internet).
2. O servidor recorta raio de 500 m a 1 km com relevo e cobertura.
3. O celular baixa o pacote antes de ir a campo (normalmente não há internet na trilha).

Tamanho típico: 2×2 km de relevo a 30 m ≈ 4.500 pontos (≈ 9 KB); cobertura a 10 m ≈ 40 KB; pacote comprimido abaixo de 100 KB. A semente do gerador procedural é derivada das coordenadas, para a mesma trilha ter sempre o mesmo cenário.

---

## Telemetria em Tempo Real e Gêmeo ao Vivo

Objetivo: ver a descida no gêmeo digital com atraso de 1 a 2 segundos.

```text
Sensores (celular fixo na bike, ou IMU externa BLE)
   │
   ▼
Celular com o app = relay local  ──(4G/5G: MQTT/WebSocket)──►  Servidor ao vivo
   │  grava tudo localmente (100 Hz bruto)                        │
   │                                                              ▼
   └──(BLE)── modem LoRa ──(915 MHz)──►  Base (notebook)  ──►  Visualizadores (replay em modo ao vivo)
```

**Separação de camadas:** fonte de sensores (celular ou IMU BLE) → fusão (TelemetryFrame idêntico para as duas fontes) → armazenamento local completo → enlace (nenhum, 4G ou LoRa via modem BLE) → consumidores (UI, replay, gêmeo ao vivo). Em C#, interfaces `ISensorSource` e `ITelemetryLink`.

### Enlace de Rádio LoRa

* No Brasil, as faixas de uso são **902–907,5 MHz e 915–928 MHz**, com plano de canais **AU915-928** (Resolução Anatel nº 680/2017 e Ato nº 14448/2017). Não usar 868 MHz. Usar módulos homologados.
* Hardware típico: ESP32 com rádio SX1262, ligado ao celular por BLE.
* **Obstrução por relevo:** 300 m em linha reta é pouco para LoRa, mas um morro bloqueando a visada pode derrubar o enlace. Mitigações: antena da base em mastro de 3 a 6 m; repetidor na crista ou na largada; spreading factor mais alto (SF10 a SF12) com 1 a 2 poses por segundo; teste prévio com duas placas registrando RSSI e SNR ao longo da trilha.
* Com o relevo carregado, a plataforma pode calcular **antes de ir a campo** os trechos sem visada para a base (*viewshed*).

### Orçamento de Latência e Banda

| Elo | Latência típica |
|---|---|
| BLE (sensor ou modem) | dezenas de ms |
| 4G/5G | 50 a 200 ms |
| Servidor | poucos ms |
| Buffer de suavização do visualizador | 0,5 a 1 s |
| **Total** | **≈ 1 a 2 s** |

* **Ao vivo:** pose fundida a 10 Hz em pacote binário de cerca de 40 bytes (little-endian definido no protocolo), ≈ 400 B/s.
* **Bruto completo (100 Hz):** gravado no celular e enviado após a descida (*store-and-forward*), com reenvio das lacunas.
* **Relógio único:** hora GNSS em todos os nós.
* **Servidor ao vivo:** hospedagem compartilhada não mantém conexões persistentes; usar broker MQTT (Mosquitto) ou hub SignalR em .NET num VPS, ou o **notebook da base** como servidor local sem internet.

---

## Arquitetura Tecnológica

**Princípios:** web-first e multiplataforma; offline-first na aquisição; núcleo independente de modalidade; adaptadores de sensores; preservação do bruto; processamento assíncrono; API versionada; visualização no cliente; segurança e privacidade desde a concepção.

```mermaid
flowchart TB
    subgraph EDGE ["1. CAMPO"]
        direction LR
        APP["App .NET MAUI<br/>fusão 100 Hz, CSV + meta.json"]
        EXT["Sensores BLE / ANT+<br/>(futuro)"]
        LORA["Modem LoRa AU915<br/>(futuro)"]
    end

    subgraph WEB ["2. SITE (hospedagem compartilhada)"]
        direction LR
        PAGE["Replay 3D estático<br/>index.html + three.bundle.js"]
        API["API PHP<br/>upload, jobs, recortes"]
        DB[("MySQL<br/>metadados")]
        FILES[("Arquivos<br/>sessões, tiles")]
    end

    subgraph WORK ["3. PROCESSAMENTO"]
        direction LR
        PC["Worker no PC de casa<br/>Python + GDAL"]
        CLOUD["Worker em nuvem<br/>(futuro)"]
    end

    subgraph VIEW ["4. VISUALIZAÇÃO"]
        direction LR
        BROWSER["Navegador PC / celular"]
        HYBRID["HybridWebView no app"]
        QUEST["Meta Quest 3<br/>VR / AR"]
    end

    APP -->|upload| API
    EXT --> APP
    APP --> LORA
    API --> DB
    API --> FILES
    PC -->|busca jobs / envia resultados| API
    CLOUD -.-> API
    PAGE --> BROWSER
    PAGE --> QUEST
    APP --> HYBRID

    style EDGE fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style WEB fill:#0f172a,stroke:#22c55e,stroke-width:2px,color:#f8fafc
    style WORK fill:#1e1b4b,stroke:#a855f7,stroke-width:2px,color:#f8fafc
    style VIEW fill:#3f1d1d,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
```

### Camadas do Aplicativo Móvel

| Camada | Componente atual | Evolução prevista |
|---|---|---|
| Fonte de sensores | Sensores do celular (MAUI Essentials) | `ISensorSource`: celular ou IMU BLE |
| Fusão | Filtro complementar, montagem, decimação 100 Hz | Calibração de montagem em 3 eixos |
| Armazenamento | `TelemetryRecorder` (CSV + meta.json) | Formato binário comprimido, SQLite |
| Enlace | Compartilhar arquivo | `ITelemetryLink`: 4G/MQTT, LoRa via BLE |
| Consumidores | UI, osciloscópio, `ReplayPage` | Gêmeo ao vivo, upload automático |

### Infraestrutura Inicial

* Conteúdo estático e frontend (replay) no site em HTTPS.
* Endpoints PHP e MySQL para metadados na hospedagem atual.
* Arquivos de telemetria comprimidos em armazenamento de arquivos.
* Cron jobs do painel apenas para tarefas leves.
* **Limites da hospedagem compartilhada:** sem processos persistentes, sem Python/GDAL, sem WebSocket/MQTT. O processamento pesado roda fora dela; o PHP apenas recorta tiles binários já preparados (`fseek` + `unpack`).

A migração para VPS ou nuvem ocorre quando volume, processamento, disponibilidade, banco geoespacial ou segurança justificarem. **Medir antes de escalar.**

### Sincronização Offline

1. Criar a sessão localmente.
2. Coletar e gravar em lotes.
3. Manter fila local de envio.
4. Calcular checksum.
5. Enviar quando houver conexão.
6. Validar o recebimento.
7. Permitir retomada.
8. Evitar duplicação com identificadores idempotentes.
9. Confirmar a sincronização.

---

## Processamento Distribuído e Reprocessamento

| Tarefa | Peso | Onde roda |
|---|---|---|
| Fusão, atitude, G | Leve | Celular |
| Métricas da própria descida | Leve | Celular |
| Montagem do mundo 3D a partir de pacote | Médio | Cliente (navegador ou app) |
| Recorte de tile binário | Leve | PHP no site |
| Conversão de GeoTIFF (ANADEM, WorldCover) em tiles | Pesado | PC de casa (GDAL) |
| Fusão de várias descidas da mesma trilha | Pesado, cresce com usuários | PC de casa; depois nuvem |
| Visibilidade de rádio da trilha | Médio | PC de casa |

**Modelo de worker por consulta (*pull*):** o PC busca trabalho na API do site, sem precisar abrir portas no roteador; o mesmo programa roda depois em nuvem sem mudança.

```text
Worker (PC)                               Site (PHP + MySQL)
  1. GET  /api/jobs/next        ───────►  "trilha 42 tem 7 descidas novas"
  2. baixa as descidas novas    ◄───────
  3. processa (GDAL, fusão, classificação)
  4. POST resultado + versão    ───────►  grava e marca como processado
```

**Regras:**

1. **Marca d'água incremental:** `last_ride_id` indica até onde já foi processado; cada rodada pega só as descidas novas.
2. **Versão do algoritmo:** mudar o algoritmo incrementa `algorithm_version` e dispara reprocessamento a partir do bruto.
3. **Bruto imutável:** nenhuma etapa altera os dados de origem.
4. **Peso por qualidade:** a fusão usa as notas de [Qualidade de Dados e Perfil de Dispositivo](#qualidade-de-dados-e-perfil-de-dispositivo).
5. **Autenticação do worker** por token na API.

---

## Dados, IA e Inteligência Técnica

O piloto pode registrar comentários em qualquer idioma, por texto ou voz. Exemplos: "a traseira quicou nas pedras", "o garfo mergulhou demais na frenagem", "perdi aderência na curva".

**Fluxo de IA:**

1. preservar o texto original;
2. detectar o idioma;
3. traduzir;
4. extrair entidades, componentes e temas;
5. identificar referências temporais e espaciais;
6. sugerir correlações com a telemetria;
7. permitir confirmação ou correção pelo atleta.

**Usos possíveis:** classificação de eventos; detecção de anomalias; resumo de sessão; busca semântica; comparação de passagens; geração de relatórios; tradução; agrupamento de padrões; sugestão de classificação de trecho.

**Proveniência:** cada dado é classificado como medido, informado, inferido, proveniente de API, identificado por imagem ou calculado.

> **Correlação não prova causalidade.** Uma redução de tempo após alteração de suspensão não prova que a alteração foi a causa: pista, clima, linha, fadiga e aprendizado também influenciam. Recomendações apresentam evidências, confiança e limitações e, quando apropriado, sugerem um teste controlado.

---

## Modelo de Dados e Rastreabilidade

**Entidades conceituais:** AthleteProfile, PhysicalProfile, TrainingProfile, Equipment, EquipmentComponent, EquipmentConfiguration, SessionConfigurationSnapshot, Device, SensorDevice, SensorChannel, CalibrationRecord, ActivitySession, RawDataBundle, TelemetrySample, Trail, TrailVersion, Segment, SegmentPass, DetectedEvent, DifficultyRating, AthleteObservation, ProcessingRun, AnalysisResult, Report, ConsentRecord, DataAccessGrant, AuditEvent.

**Proveniência de cada dado:** origem e método de aquisição; unidade e timestamp; precisão ou qualidade conhecida; versão do algoritmo; calibração; autor ou dispositivo; transformações realizadas.

**Retenção:** definir prazos para bruto, derivados, relatórios, logs, consentimentos, conta e backups, com exceções documentadas.

### Tabelas Iniciais

| Tabela | Campos principais |
|---|---|
| `devices` | `install_id`, fabricante, modelo, sistema, versão do app, capacidades dos sensores |
| `trails` | identificador, nome, ponto e raio, versão |
| `rides` | identificador, `trail_id`, `device_id`, `mount_type`, notas de qualidade, arquivo bruto, checksum (**imutável**) |
| `processing_runs` | identificador, `trail_id`, `algorithm_version`, `last_ride_id`, início, fim, status, métricas |
| `trail_products` | `run_id`, traçado refinado, pacote do mundo, classificação |
| `difficulty_votes` | `trail_id`, trecho, votante, classe, experiência declarada |
| `device_model_stats` | modelo, número de sessões, notas médias por componente |

---

# Parte IV: Governança

## Privacidade, LGPD e Governança

> Este capítulo é orientação de desenho e gestão de risco, **não é parecer jurídico**. A legislação e as normas da ANPD devem ser verificadas antes do lançamento.

A Lei nº 13.709/2018 (LGPD) aplica-se ao tratamento de dados pessoais. A plataforma pode ser controladora em algumas operações e operadora em outras, conforme as decisões e os contratos concretos.

**Categorias de dados:**

| Categoria | Exemplos | Risco |
|---|---|---|
| Identificação | nome, e-mail, conta | Médio |
| Localização | trilhas GNSS (podem revelar rotina e residência) | Alto |
| Identificador de instalação | `install_id` ligado às descidas (dado pessoal pseudonimizado) | Médio |
| Esportivos | sessões, tempos, desempenho | Médio |
| Fisiológicos e saúde | frequência cardíaca, lesões, dados clínicos | Alto (possivelmente sensível) |
| Biometria identificadora | | Alto (sensível) |
| Nutrição | diário alimentar | Alto |
| Financeiros | pagamentos | Alto |

**Princípios da LGPD:** finalidade, adequação, necessidade e minimização, livre acesso, qualidade, transparência, segurança, prevenção, não discriminação e responsabilização.

**Bases legais:** avaliar para cada finalidade a execução de contrato, o consentimento, o legítimo interesse (dados não sensíveis, após avaliação), a obrigação legal, o exercício regular de direitos e outras hipóteses. Para dados sensíveis, observar o art. 11; legítimo interesse não é base geral para dados sensíveis.

**Consentimento granular, sem autorização genérica única:** prestação do serviço; uso opcional de dados fisiológicos; pesquisa agregada; compartilhamento com equipe ou treinador; publicação de resultados e imagens; marketing; participação em estudo patrocinado; uso de dados por fabricante. A recusa de uma finalidade opcional não impede as funções básicas que não dependem dela.

**Fabricantes e patrocinadores:** preferir estatísticas agregadas e efetivamente anonimizadas. **Pseudonimização não é anonimização.** A LGPD restringe o compartilhamento de dados de saúde entre controladores para obter vantagem econômica, ressalvadas hipóteses legais; não estruturar o negócio supondo que consentimento genérico autoriza comercializar dados de saúde.

**Direitos dos titulares:** confirmação e acesso; correção; anonimização, bloqueio ou eliminação quando cabíveis; portabilidade conforme regulamentação; informação sobre compartilhamento; revogação do consentimento; oposição quando aplicável; revisão de decisões automatizadas.

**Menores:** fluxo específico, melhor interesse, controles de responsável quando exigidos e análise jurídica e de segurança antes de funções sociais ou geolocalização pública.

**RIPD:** considerar Relatório de Impacto à Proteção de Dados antes de tratar em escala localização detalhada, dados sensíveis, menores ou perfis de desempenho.

**Transferência internacional:** se provedores, analytics, IA, hospedagem ou suporte estiverem fora do Brasil, avaliar o art. 33 da LGPD e a Resolução CD/ANPD nº 19/2024.

---

## Outros Aspectos Jurídicos e Regulatórios

**Termos de uso:** escopo e requisitos técnicos; limites de precisão; responsabilidades do usuário; conteúdo enviado; regras comunitárias; propriedade intelectual; suspensão e encerramento; disponibilidade; limitações de responsabilidade nos limites legais; atendimento e lei aplicável.

**Política de privacidade:** controlador e contato; dados e finalidades; bases legais; compartilhamentos e operadores; transferências internacionais; retenção e direitos; cookies; segurança; decisões automatizadas; canal de solicitações. Exigida também pelas lojas (Google Play: formulário Data Safety; App Store: App Privacy e manifesto de privacidade).

**Relações de consumo:** Código de Defesa do Consumidor e regras de comércio eletrônico; informar preço, renovação, limitações, cancelamento e suporte.

**Propriedade intelectual:** registro de marca no INPI; titularidade de código e contratos com colaboradores; licenças open source; direitos sobre mapas, trilhas, fotos e vídeos; autorização de imagem e voz; licença limitada sobre conteúdo enviado; propriedade de relatórios e estudos; confidencialidade e segredo industrial.

**Radiofrequência:** equipamentos de radiação restrita (LoRa, BLE) devem usar as faixas autorizadas (AU915 no Brasil) e módulos homologados pela Anatel.

**Distribuição de aplicativos Android:** desde 30/09/2026, a verificação de desenvolvedor do Android vale para usuários no Brasil; APKs fora da Play Store podem exigir instalação por `adb` ou pelo fluxo avançado, a menos que o pacote esteja registrado por desenvolvedor verificado.

**Segurança esportiva:** a plataforma não substitui mecânico qualificado, manual do fabricante, treinamento, julgamento do atleta, inspeção, cronometragem oficial ou atendimento médico. Evitar recomendações que pareçam diagnóstico ou garantia de segurança.

**Estudos patrocinados:** contrato define objetivo, metodologia, amostra, equipamentos, calibração, condições, dados, confidencialidade, propriedade intelectual, publicação, conflitos de interesse e independência das conclusões.

**Eventos:** respeitar regulamentos; separar estatística complementar de resultado oficial; definir contingência, responsabilidades e autorizações de imagem e dados.

**Publicidade:** identificar conteúdo patrocinado; patrocínio não deve parecer certificação técnica independente.

---

## Segurança da Informação e Continuidade

**Controles mínimos:**

* HTTPS/TLS em todo o tráfego (também requisito do WebXR);
* autenticação segura e hash de senha apropriado; MFA para administração;
* controle de acesso por função e por recurso;
* segregação entre atletas, equipes e clientes;
* criptografia de backups e de dados sensíveis quando apropriado;
* gestão de segredos (chaves de assinatura dos apps, tokens do worker, senhas fora do código);
* logs de auditoria; atualização de dependências; proteção da API;
* validação de uploads e checksums;
* backups testados, plano de recuperação e monitoramento.

**Plano de incidentes:**

1. detecção;
2. triagem;
3. contenção;
4. preservação de evidências;
5. avaliação de titulares e dados afetados;
6. comunicação interna;
7. comunicação à ANPD e aos titulares quando exigida;
8. correção;
9. lições aprendidas.

A Resolução CD/ANPD nº 15/2024 disciplina a comunicação de incidentes; o prazo geral previsto para o controlador é de três dias úteis, ressalvadas as regras aplicáveis. **Confirmar o enquadramento e o texto vigente.**

---

# Parte V: Negócio

## Modelo de Negócios e Monetização

**Assinatura do atleta:**

* **Gratuito:** perfil básico, registro essencial, mapa, estatísticas e histórico limitado.
* **Premium:** histórico ampliado, replay 3D completo (incluindo VR/AR), comparação de segmentos, dashboards, exportação, sensores externos e relatórios.
* Faixa exploratória discutida: R$ 14,90 a R$ 29,90/mês (**não validada**).

**Planos profissionais:**

* *Workshop/Service Partner:* clientes, bicicletas, manutenção, snapshots, comparação pré e pós-serviço, relatórios.
* *Coach/Team Partner:* atletas, sessões, comparações, observações, dashboards.
* *Suspension Tuning:* vibração por trecho e comparação de regulagens (interesse de lojas e fabricantes).

**Bike parks e mantenedores de trilha:** classificação de trechos medida e votada, mapa de desgaste (aumento de rugosidade), estatísticas de uso.

**Fabricantes (*Research Partner*):** desenho de ensaios, recrutamento de pilotos, instrumentação, análise por terreno e perfil, relatórios de campo, comparação de versões e configurações.

**Eventos (*Event Partner*):** cadastro, percurso, experiência digital, gêmeo ao vivo para transmissão, estatísticas, replay e relatórios. Cronometragem oficial é serviço distinto.

**Patrocínio:** *Athlete Partner*, *Trail Partner*, *Brand Partner*; presença de marca em conteúdo, ativações, apoio a pilotos, patrocínio de eventos e séries de estudos.

**Relatórios agregados:** tendências de uso, comportamento por terreno, distribuição de configurações, estatísticas de eventos e estudos longitudinais, somente com dados agregados e anonimizados e avaliação de risco.

**Cenários ilustrativos (não são previsões):**

| Cenário | Composição | Receita bruta mensal |
|---|---|---|
| A | 1.000 assinantes × R$ 30 | R$ 30.000 (R$ 360.000/ano) |
| B | 500 assinantes × R$ 19,90 + 50 oficinas × R$ 299 + 2 contratos B2B × R$ 3.000 | R$ 30.900 |

Descontar impostos, taxas das lojas e meios de pagamento, suporte, infraestrutura, marketing, equipe, seguros, contabilidade e inadimplência. **Faturamento bruto não é lucro.**

**Métricas econômicas:** CAC, LTV, churn, receita recorrente, margem bruta, custo por sessão, custo de suporte, conversão gratuito para pago e prazo de retorno do CAC.

---

## Estratégia Comercial e Aquisição de Usuários

**Early adopters:** pilotos locais, atletas experientes, oficinas, preparadores e pilotos patrocinados interessados em testar. Contrapartidas possíveis: acesso antecipado, Premium temporário, relatórios pessoais e reconhecimento como colaborador, mediante autorização. Não prometer patrocínio ou remuneração não contratados.

**Validação antes de construir tudo:**

* entrevistar 10 a 20 pilotos;
* observar 3 a 5 sessões;
* conversar com oficinas e preparadores;
* levar o protótipo a um bike park ou prova regional e mostrar o replay 3D da descida da própria pessoa (inclusive no Quest 3);
* apresentar o protótipo a fabricantes e distribuidores;
* testar disposição real de pagar;
* verificar se o relatório muda decisões.

**B2B:** vender projeto-piloto delimitado, com pergunta técnica, protocolo, participantes, instrumentos, entregáveis, limitações, orçamento e direitos de uso.

---

## Custos e Licenciamento da Plataforma

| Item | Custo | Licença ou condição |
|---|---|---|
| three.js | Gratuito | MIT; manter o aviso de copyright (o bundle preserva o comentário `@license`) |
| esbuild | Gratuito | MIT; usado apenas no build |
| .NET e .NET MAUI | Gratuito | Código aberto |
| Visual Studio Community | Gratuito com condições | Organizações não "enterprise" (até 250 PCs/usuários e até US$ 1 milhão de receita anual) podem usá-lo com até 5 usuários simultâneos |
| Conta Google Play | US$ 25, uma vez | Necessária só para publicar na loja |
| Apple Developer Program | US$ 99/ano | Necessária para App Store e TestFlight; testes por sideload com Apple ID gratuito expiram em 7 dias |
| Build iOS em GitHub Actions | Gratuito em repositório público | Repositório privado consome cota mensal de minutos, com consumo maior em macOS |
| Dados ANADEM, Copernicus, WorldCover, MapBiomas | Gratuito | Atribuição conforme cada licença |
| Hospedagem atual (PHP + MySQL) | Já contratada | Sem processos persistentes |
| VPS para gêmeo ao vivo e workers | Pago, quando necessário | Contratar só com demanda medida |
| Hardware LoRa (ESP32 + SX1262) | Baixo por unidade | Módulos homologados pela Anatel |

Evitar Google Earth Engine no fluxo de produção: o uso comercial é pago. Baixar os dados diretamente das fontes.

---

# Parte VI: Execução

## Operação, Suporte e Qualidade

* canal de suporte e de incidentes;
* documentação (README do app, deste documento e do formato de dados);
* inventário de dispositivos testados e matriz de compatibilidade (aparelho, sistema, taxa real, barômetro);
* versionamento de software, firmware e algoritmos;
* testes de regressão automatizados do replay (navegador sem interface, emulador WebXR);
* backup e restauração;
* monitoramento de sincronização e gestão de falhas;
* retenção, exportação e controle de mudanças de esquema.

A qualidade do dado deve ser **visível** ao usuário: amostras perdidas, GNSS ruim, sensor desconectado, saturação e calibração ausente precisam ser sinalizados.

---

## Estado Atual da Implementação

| Componente | Versão | Situação |
|---|---|---|
| App MAUI: fusão, montagem, 100 Hz | `MainPage.cs` v1.8.1 | Implementado; roll pela regra da mão direita; decimação com fase travada |
| App MAUI: gravação de sessão | `TelemetryRecorder.cs` v1.2 | CSV sem perda + `.meta.json` com dispositivo e convenção |
| App MAUI: replay integrado | `ReplayPage.cs` v1.1 | HybridWebView em tela cheia, transferência em blocos, botão Voltar |
| App MAUI: log | `Log.cs` v1.0 | Mesmos níveis das classes Log C++/Python |
| Replay 3D web | v2.6 | Terreno procedural, PBR, gráficos, modo sem GNSS, perfil mobile |
| Replay em VR/AR | `xr-manager.js` v1.3 | VR estéreo com 4 câmeras, maquete AR, painéis 3D; testado em emulador, pendente em Quest real |
| Publicação web | `https://uvsbr.com.br/download/test/` | Em HTTPS |

**Limitações conhecidas:**

* altitude GNSS ruidosa em aparelhos sem barômetro (filtragem reforçada e relevo ANADEM previstos);
* calibração de montagem em 3 eixos ainda não implementada (apenas deitado ou em pé);
* coleta com tela apagada não suportada (falta serviço *foreground*);
* parser de sessão no servidor, segmentos e comparação ainda não implementados;
* o código C# é validado por build no ambiente do desenvolvedor; o replay é testado automaticamente em navegador sem interface e no emulador WebXR (IWER).

---

## Roadmap Incremental

| Fase | Conteúdo | Situação |
|---|---|---|
| 0. Descoberta | Público, modalidade, percurso, entrevistas, protótipo, modelo mínimo, análise LGPD, plano de teste | Em andamento |
| 1. MVP | Coleta GNSS/IMU, gravação local, replay 3D (tela, app, VR/AR), exportação | **Parcialmente concluída** |
| 1b. MVP (restante) | Perfil e bicicleta, upload, sincronização, mapa, filtragem de altitude | Próximo |
| 2. Segmentos | Cadastro, repetição de passagens, alinhamento por distância, comparação, relatório, classificação de trechos | Planejado |
| 3. Mundo real | Pacote de relevo (ANADEM) e cobertura (WorldCover/MapBiomas), worker de processamento | Planejado |
| 4. Equipamentos | Snapshots, BLE para sensores prioritários, FC, cadência, velocidade, calibração, piloto com sensor de curso | Planejado |
| 5. Tempo real | Gêmeo ao vivo por 4G e LoRa, base local | Planejado |
| 6. IA | Comentários livres, tradução, eventos, correlação espaço-temporal, relatórios assistidos | Planejado |
| 7. B2B | Painel de oficina e equipe, estudo de campo, contratos, governança | Planejado |
| 8. Eventos e expansão | Integração com cronometragem oficial, BMX e outras modalidades, infraestrutura escalável, internacionalização | Planejado |

---

## Métricas de Sucesso

| Dimensão | Métricas |
|---|---|
| Produto | Usuários ativos, sessões concluídas, sincronização, completude de dados, retenção, uso de comparação e de replay |
| Qualidade | Disponibilidade, perda de amostras, taxa real média, erro de alinhamento, precisão e repetibilidade, falhas de replay |
| Comercial | Conversão, churn, CAC, LTV, receita recorrente, contratos B2B, renovação, margem |
| Privacidade | Solicitações atendidas, incidentes, tempo de resposta, consentimentos auditáveis, reclamações |

---

## Riscos, Limitações e Mitigação

| Risco | Mitigação |
|---|---|
| GNSS impreciso, sobretudo na altitude | Mostrar incerteza; barômetro quando houver; relevo ANADEM; sensores de referência |
| IMU mal posicionada | Detecção de montagem, tara, montagem padronizada, nota de qualidade |
| Saturação do acelerômetro em pousos fortes | Registrar faixa do sensor; sinalizar saturação; IMU externa de faixa maior |
| Sensor desconectado | Monitorar qualidade e reconexão |
| Enjoo em VR | Horizonte fixo, giro em passos, modo maquete |
| Inferência excessiva por IA | Evidências, confiança e revisão humana |
| Exposição de dados de saúde | Minimização, acesso restrito e segurança |
| Reidentificação | Anonimização robusta e avaliação |
| Baixa adesão | MVP e validação antes de escalar |
| Dependência de provedor | Backup e plano de migração; dados brutos portáveis |
| Escopo excessivo | Roadmap incremental |
| Influência de patrocinador | Independência metodológica contratual |
| Pista alterada | Versão do percurso e condições registradas |
| Uso em competição sem homologação | Separar analytics de cronometragem oficial |
| Perda de enlace de rádio no relevo | Análise de visibilidade, repetidor, store-and-forward |

---

## Decisões Recomendadas para a Primeira Versão

1. Começar com MTB Downhill e Enduro.
2. Escolher um percurso e segmentos repetíveis.
3. Usar o smartphone como fonte inicial de GNSS e IMU, fixado e tarado.
4. Não prometer medição de curso de suspensão sem sensor específico.
5. Perfil mínimo de atleta e bicicleta.
6. Snapshot de setup por sessão.
7. Gravação local garantida e sincronização retomável.
8. Replay 3D no navegador, no app e em VR com o mesmo código.
9. Comparação espacial, não apenas temporal.
10. Exibir qualidade e limitações.
11. Não coletar nutrição ou dados de saúde no MVP sem necessidade validada.
12. Política de privacidade e termos antes do cadastro público.
13. Não vender dados pessoais ou sensíveis como produto.
14. Validar oficinas, bike parks e fabricantes por entrevistas e pilotos.
15. Adiar nuvem complexa e hardware próprio até haver evidência.

---

# Anexos

## Glossário

| Termo | Definição |
|---|---|
| ACES | Curva de *tone mapping* cinematográfica usada para converter iluminação HDR em cores de tela |
| ANADEM | Modelo digital de terreno da América do Sul (ANA e IPH/UFRGS), 30 m, sem viés de vegetação |
| Anonimização | Processo que impede associar o dado a pessoa identificada ou identificável por meios razoáveis |
| ANT+ | Protocolo sem fio usado por sensores esportivos |
| API | Interface de comunicação entre sistemas |
| AR (realidade aumentada/mista) | Conteúdo virtual sobreposto ao ambiente real (no Quest 3, via passthrough) |
| AU915 | Plano de canais LoRaWAN de 915–928 MHz adotado no Brasil |
| Benchmarking | Comparação estruturada entre medições ou desempenhos |
| BLE | Bluetooth Low Energy |
| Bundle | Arquivo único gerado pelo empacotador (esbuild) com o código da aplicação e suas bibliotecas |
| CAC | Custo de aquisição de cliente |
| Controlador | Agente que decide sobre o tratamento de dados pessoais |
| Decimação | Redução da taxa de amostragem mantendo amostras representativas |
| DEM, DSM, DTM | Modelo digital de elevação; de superfície (inclui vegetação e construções); de terreno (só o solo) |
| DH | Downhill |
| Enduro | Modalidade de MTB com trechos cronometrados e deslocamentos |
| Filtro complementar | Fusão que combina giroscópio (curto prazo) e acelerômetro (longo prazo) para estimar atitude |
| GDAL | Biblioteca aberta para leitura e conversão de dados geoespaciais |
| Gêmeo digital | Réplica virtual sincronizada com o objeto real (aqui, a bicicleta e o piloto na trilha) |
| GNSS | Sistemas globais de navegação por satélite (GPS, Galileo, GLONASS, BeiDou) |
| HIL | Hardware-in-the-Loop |
| HybridWebView | Controle do .NET MAUI que hospeda conteúdo web local com comunicação entre JavaScript e C# |
| IMBA TDRS | Sistema de classificação de dificuldade de trilhas da International Mountain Bicycling Association |
| IMU | Unidade de medição inercial (acelerômetros e giroscópios) |
| ISO 2631-1 | Norma de avaliação da exposição humana à vibração de corpo inteiro |
| LoRa | Modulação de rádio de longo alcance e baixa taxa |
| LTV | Valor do cliente ao longo do relacionamento |
| Map matching | Associação de posições GNSS a uma rota conhecida |
| MQTT | Protocolo leve de mensagens publicação/assinatura |
| MVP | Produto Mínimo Viável |
| Offline-first | Arquitetura que prioriza funcionar sem conexão |
| OpenXR | Padrão aberto de interface com dispositivos de realidade virtual e mista |
| Operador | Agente que trata dados em nome do controlador |
| PBR | Renderização baseada em física (materiais com rugosidade e metalicidade) |
| Pitch | Rotação em torno do eixo lateral (nariz para cima ou para baixo) |
| PMREM | Mapa de ambiente pré-filtrado para reflexos de materiais PBR |
| Pseudonimização | Substituição de identificadores diretos sem necessariamente anonimizar |
| PWA | Progressive Web App |
| RIPD | Relatório de Impacto à Proteção de Dados Pessoais |
| Roll | Rotação em torno do eixo longitudinal (inclinação lateral na curva) |
| RSSI, SNR | Intensidade do sinal recebido; relação sinal-ruído |
| RTK | Técnica GNSS de alta precisão com correções |
| Sag | Afundamento inicial da suspensão sob o peso do piloto |
| Snapshot | Registro histórico imutável ou versionado de configuração |
| Spreading factor (SF) | Parâmetro LoRa que troca taxa de dados por alcance |
| Tara | Ajuste que zera roll e pitch na posição de referência |
| Telemetria | Coleta e transmissão de medições |
| Three.js | Biblioteca JavaScript para gráficos 3D no navegador |
| Titular | Pessoa natural a quem os dados se referem |
| VDXR | Runtime OpenXR do Virtual Desktop |
| Viewshed | Análise de visibilidade a partir de um ponto sobre o relevo |
| WebGL | API gráfica para renderização acelerada no navegador |
| WebXR | API do navegador para sessões de realidade virtual e aumentada |
| Worker | Processo que busca e executa tarefas de processamento em lote |
| Yaw | Rotação em torno do eixo vertical (rumo) |

---

## Referências

Fontes oficiais e técnicas; conferir a versão vigente antes do lançamento. Fontes oficiais não substituem parecer jurídico.

**Legislação e regulação**

1. Brasil: Lei nº 13.709/2018 (LGPD), texto compilado. <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm>
2. ANPD: Regulamentações. <https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/>
3. ANPD: Resolução CD/ANPD nº 19/2024 (transferência internacional). <https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024>
4. ANPD: Transferência Internacional de Dados. <https://www.gov.br/anpd/pt-br/assuntos/assuntos-internacionais/transferencia-internacional-de-dados>
5. ANPD: Comunicação de Incidente de Segurança. <https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis>
6. ANPD: Resolução CD/ANPD nº 15/2024. <https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-aprova-o-regulamento-de-comunicacao-de-incidente-de-seguranca>
7. ANPD: RIPD. <https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/relatorio-de-impacto-a-protecao-de-dados-pessoais-ripd>
8. Brasil: Marco Civil da Internet, Lei nº 12.965/2014. <https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/l12965.htm>
9. Brasil: Código de Defesa do Consumidor, Lei nº 8.078/1990. <https://www.planalto.gov.br/ccivil_03/leis/l8078compilado.htm>
10. INPI: Marcas. <https://www.gov.br/inpi/pt-br/servicos/marcas>
11. The Things Network: frequências LoRaWAN por país (Brasil: AU915-928, Resolução Anatel nº 680/2017 e Ato nº 14448/2017). <https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/By-Country>

**Dados geoespaciais**

12. IPH/UFRGS: ANADEM, Modelo Digital de Terreno para a América do Sul. <https://www.ufrgs.br/hge/anadem-modelo-digital-de-terreno-mdt/>
13. ANADEM: A Digital Terrain Model for South America (Remote Sensing, MDPI). <https://mdpi.com/2072-4292/16/13/2321>
14. Copernicus Data Space: Copernicus DEM. <https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM>
15. ESA WorldCover (Registry of Open Data on AWS). <https://registry.opendata.aws/esa-worldcover-vito/>
16. MapBiomas Brasil. <https://brasil.mapbiomas.org>

**Classificação de trilhas e vibração**

17. IMBA Canada: Trail Difficulty Rating System. <https://imbacanada.com/trail-difficulty-rating-system/>
18. OpenStreetMap Wiki: `mtb:scale:imba`. <https://wiki.openstreetmap.org/wiki/Key:mtb:scale:imba>
19. ISO 2631-1: Mechanical vibration and shock — Evaluation of human exposure to whole-body vibration. <https://www.iso.org/standard/7612.html>

**Tecnologia**

20. Three.js: documentação. <https://threejs.org/docs/>
21. Microsoft Learn: .NET MAUI HybridWebView. <https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/hybridwebview>
22. Microsoft Learn: .NET MAUI sensores. <https://learn.microsoft.com/en-us/dotnet/maui/platform-integration/device/sensors>
23. Microsoft Learn: .NET MAUI safe area. <https://learn.microsoft.com/en-us/dotnet/maui/user-interface/safe-area>
24. Microsoft: Visual Studio Community, termos de licença. <https://visualstudio.microsoft.com/license-terms/dn877550/>
25. Meta: WebXR no navegador do Quest (HTTPS obrigatório). <https://developers.meta.com/horizon/documentation/web/port-vr-xr/>
26. Meta: WebXR mixed reality (passthrough, `immersive-ar`). <https://developers.meta.com/vr/documentation/web/webxr-mixed-reality/>
27. Immersive Web: suporte WebXR no Chrome (OpenXR no Windows). <https://immersiveweb.dev/chrome-support.html>
28. VirtualDesktop-OpenXR (VDXR): compatibilidade. <https://github.com/mbucchia/VirtualDesktop-OpenXR/wiki/Application-Compatibility>
29. MDN: Progressive Web Apps. <https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps>
30. Bluetooth SIG: especificações. <https://www.bluetooth.com/specifications/>
31. ANT+: desenvolvedores. <https://www.thisisant.com/developer/>

---

## Apêndice A: Entidades Conceituais

```text
Athlete
├── AthleteProfile
├── PhysicalProfile [opcional]
├── TrainingProfile [opcional]
├── ConsentRecords
├── Equipment[]
│   ├── Components[]
│   └── Configurations[]
└── ActivitySessions[]
    ├── SessionConfigurationSnapshot
    ├── Device (install_id, modelo, capacidades)
    ├── SensorDevices[]
    │   └── SensorChannels[]
    ├── RawDataBundles[]        (CSV + meta.json, imutáveis)
    ├── QualityScores
    ├── SegmentPasses[]
    │   └── DetectedEvents[]
    ├── AthleteObservations[]
    └── AnalysisResults[]       (com algorithm_version)

Trail
├── TrailVersions[]
├── Segments[]
│   └── DifficultyRatings[]     (medida + votos)
└── WorldPackages[]             (relevo + cobertura, por ProcessingRun)
```

Separar dados pessoais de dados técnicos sempre que possível, usar chaves internas e controles de acesso e evitar propagar identificadores pessoais para arquivos analíticos.

---

## Apêndice B: Checklist de Conformidade

**Antes do piloto:**

* [ ] Definir controlador, operadores e finalidades.
* [ ] Mapear dados e fluxos.
* [ ] Definir campos obrigatórios e opcionais.
* [ ] Evitar dados de saúde sem necessidade.
* [ ] Definir retenção.
* [ ] Definir autenticação e acesso.
* [ ] Criar termos de teste e aviso de privacidade.
* [ ] Definir canal para titulares.
* [ ] Formalizar autorização de imagens e depoimentos.
* [ ] Revisar contratos com fornecedores.

**Antes do lançamento:**

* [ ] Revisão jurídica da política de privacidade e dos termos.
* [ ] Avaliar RIPD e transferência internacional.
* [ ] Formalizar contratos com operadores.
* [ ] Implementar processo de direitos dos titulares e de incidentes.
* [ ] Testar backup, restauração e segregação de dados.
* [ ] Revisar licenças de software e de dados (atribuições CC BY).
* [ ] Definir regras para menores, publicidade e patrocínio.
* [ ] Definir identidade final dos apps (`ApplicationId`) e chaves de assinatura com backup.

**Antes de cada estudo com fabricante:**

* [ ] Definir objetivo, hipótese, protocolo e critérios de inclusão.
* [ ] Identificar sensores e calibração.
* [ ] Definir dados coletados; informar participantes e estabelecer base legal.
* [ ] Definir anonimização e compartilhamento.
* [ ] Definir propriedade de dados e resultados, confidencialidade e publicação.
* [ ] Registrar limitações e incertezas.
* [ ] Garantir independência das conclusões.

---

## Apêndice C: Convenção de Eixos e Atitude

**Eixos do aparelho (MAUI):** x para a direita da tela, y para o topo, z saindo da tela. Em repouso, o acelerômetro indica +1 G no eixo que aponta para cima.

**Convenção de atitude (regra da mão direita em torno dos eixos da bicicleta):**

* **Roll > 0:** inclinação para a direita.
* **Pitch > 0:** nariz para cima.

| Montagem | Eixos da bicicleta no aparelho | Roll (acelerômetro) | Taxa de roll | Pitch (acelerômetro) | Taxa de pitch |
|---|---|---|---|---|---|
| Deitado (tela para cima, topo para a frente) | x direita, y frente, z cima | `atan2(-ax, az)` | `+ωy` | `atan2(ay, az)` | `+ωx` |
| Em pé (retrato, tela para o ciclista) | x direita, y cima, z para trás | `atan2(-ax, ay)` | `−ωz` | `atan2(-az, ay)` | `+ωx` |

**Replay 3D:** mundo com x leste, y cima, z sul (destro); rumo `heading = atan2(Δx, Δz)`; no modelo da bicicleta, +Z é a frente e +X é a esquerda do piloto, portanto roll positivo corresponde a rotação positiva em torno de Z.

A convenção usada em cada gravação fica registrada em `attitudeConvention` no `.meta.json`.

---

## Histórico de Revisões

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 0.1 | 2026-11-24 | Omar Achraf (redação inicial assistida por ChatGPT) | Documento de concepção |
| 1.0 | 2026-11-26 | Omar Achraf (revisão e ampliação assistidas por Claude) | Formato padrão com cabeçalho, sumário clicável e capítulos sem numeração nos títulos; novos capítulos: Replay 3D e Gêmeo Digital, Classificação de Dificuldade de Trechos, Formato de Dados da Sessão, Qualidade de Dados e Perfil de Dispositivo, Relevo e Cobertura do Solo, Telemetria em Tempo Real, Processamento Distribuído, Custos e Licenciamento, Estado Atual da Implementação; Apêndice C de convenção de eixos; glossário e referências ampliados; URLs de referência limpas |

---

## Encerramento

A plataforma deve ser construída como um **sistema de engenharia de dados de campo**, e não apenas como um aplicativo de registro esportivo. Seu ativo estratégico é a combinação de dados contextualizados, sessões repetíveis, instrumentação rastreável, histórico de equipamento e confiança dos atletas.

O caminho recomendado é validar um ciclo pequeno e completo (atleta, bicicleta, sessão, segmento, repetição, comparação e relatório) antes de investir em expansão tecnológica ou comercial. A credibilidade dos dados e a confiança dos participantes devem ser parte central do produto desde o primeiro protótipo.

> **Nota final:** números comerciais são cenários ilustrativos, não previsões; recomendações técnicas dependem de validação; a seção jurídica é um mapa de riscos e providências, não aconselhamento jurídico individual.

---

© 2026 UVSBR – Unmanned Vehicle Systems do Brasil. Todos os direitos reservados.
