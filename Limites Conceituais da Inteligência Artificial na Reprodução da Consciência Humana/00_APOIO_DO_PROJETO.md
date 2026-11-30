# DCS --- Laboratório de Operações Aéreas

## Documento de apoio e acordo de trabalho

**Versão:** 0.1 --- estrutura inicial\
**Idioma principal:** português brasileiro\
**Ambiente prático:** DCS World\
**Escopo inicial:** P-51D Mustang, F/A-18C Hornet e coordenação
JTAC/Rover

------------------------------------------------------------------------

## 1. Propósito

Este projeto transforma o DCS World em um ambiente de aprendizagem
estruturada sobre aviação, operações aéreas, navegação, comunicações,
planejamento de missão, história militar e interação homem-máquina.

O objetivo não é apenas completar missões ou obter pontuação. É estudar
os sistemas, compreender os procedimentos, preparar uma missão,
executá-la no simulador e avaliar o resultado.

O DCS será o laboratório prático. A documentação histórica, técnica e
doutrinária será a base de referência.

## 2. Princípios do projeto

1.  **Separar fato histórico de simulação:** indicar quando um
    procedimento é documentado historicamente, quando é uma aproximação
    didática e quando é uma limitação do DCS.
2.  **Não misturar épocas:** não aplicar automaticamente MGRS, 9-Line,
    GPS, JTAC ou fraseologia moderna a uma missão de 1944.
3.  **Não misturar plataformas:** procedimentos do P-51D não devem ser
    tratados como procedimentos do F/A-18C.
4.  **Explicar antes de exigir:** cada exercício deve ser precedido por
    uma explicação dos conceitos necessários.
5.  **Aprender fazendo:** cada unidade teórica deve, quando possível,
    ter um exercício ou missão correspondente.
6.  **Registrar fontes:** fatos técnicos, históricos e doutrinários
    devem ter referências identificáveis.
7.  **Explicitar incertezas:** quando não houver comprovação suficiente,
    usar expressões como "varia conforme unidade/teatro", "exemplo
    didático" ou "não confirmado".
8.  **Segurança e contexto:** o conteúdo é educacional e voltado à
    simulação. Não substitui treinamento, autorização ou doutrina
    operacional real.

## 3. Estrutura pedagógica

Cada unidade de estudo deverá conter, conforme aplicável:

-   Objetivos de aprendizagem.
-   Contexto histórico ou operacional.
-   Conceitos e terminologia.
-   Sistemas e instrumentos envolvidos.
-   Procedimento explicado passo a passo.
-   Erros comuns e como reconhecê-los.
-   Material de apoio para consulta.
-   Exercício de preparação.
-   Missão ou atividade no DCS.
-   Critérios de avaliação.
-   Referências e observações sobre fidelidade histórica.

## 4. Trilhas do laboratório

### Trilha A --- P-51D Mustang: operações aéreas em 1944

Foco em: - Contexto da Segunda Guerra Mundial. - Operação do P-51D e
motor Merlin. - Navegação visual e estimada. - Cartas e grades
cartográficas da época. - Planejamento de rota e missão. - Rádio e
procedimentos históricos. - Formação, líder e ala. - Ataque ao solo e
apoio às forças terrestres. - Controladores avançados e sistema Rover,
com cuidado para distinguir variantes e teatros.

**Regra histórica:** não presumir que o P-51D de 1944 usava o MGRS
moderno ou o 9-Line atual. A missão deverá empregar referências e
procedimentos compatíveis com o teatro e a força representados, sempre
que houver documentação.

### Trilha B --- F/A-18C Hornet: operações modernas

Foco em: - Cockpit, HOTAS, HUD e displays. - Sistemas de navegação e
referência de posição. - INS/GPS e alinhamento, conforme simulação do
módulo. - Rádio, frequências e gerenciamento de comunicações. -
Planejamento de missão e cartões de kneeboard. - Sensores, radar e
designação de alvos. - Operações embarcadas e procedimentos de
porta-aviões. - Emprego ar-ar e ar-solo. - Coordenação com AWACS, JTAC e
outras unidades, dentro dos recursos simulados.

**Regra técnica:** procedimentos devem ser conferidos no manual do
módulo e na documentação aplicável à versão do DCS. Não presumir que
toda função de uma aeronave real esteja integralmente simulada.

### Trilha C --- JTAC / Rover: coordenação ar-terra

Foco em: - Conceito de apoio aéreo aproximado (CAS). - Diferença entre
controle aéreo avançado, JTAC, FAC e FAC(A). - Procedimentos modernos de
coordenação, incluindo 9-Line. - Coordenadas e referências
geográficas. - Identificação de alvos, tropas amigas e riscos. -
Comunicações, readback e confirmação. - História dos controladores
avançados na Segunda Guerra. - Sistema Rover de 1944 e suas variantes
históricas. - Diferenças entre Rover e JTAC moderno.

**Cuidado terminológico:** "Rover" não deve ser apresentado como se
fosse simplesmente o nome antigo e perfeitamente equivalente à
qualificação JTAC atual. A relação é histórica e funcional, mas as
organizações, qualificações, procedimentos e tecnologias eram
diferentes.

## 5. Fundamentos compartilhados

Os temas comuns serão desenvolvidos uma única vez e referenciados pelas
trilhas:

-   Princípios de voo e aerodinâmica.
-   Velocidade indicada, verdadeira e em relação ao solo.
-   Altitude, pressão, temperatura e densidade.
-   Rumos, proas, trajetórias e vento.
-   Latitude, longitude, datum e projeções cartográficas.
-   UTM e MGRS: origem, estrutura, leitura e limites.
-   Navegação estimada e visual.
-   Planejamento de missão.
-   Comunicações por rádio: clareza, disciplina e confirmação.
-   Consciência situacional e carga de trabalho.
-   Briefing, debriefing e análise de desempenho.
-   Cartões, mapas e kneeboard.
-   Diferença entre procedimento real, procedimento histórico e
    implementação no DCS.

Nem tudo que é comum deve ser aplicado de forma idêntica. Por exemplo, o
conceito de rumo existe em todas as épocas, mas os instrumentos,
convenções e procedimentos variam.

## 6. Uso do DCS como laboratório

O DCS será usado para: - Treinar procedimentos simulados de aeronaves. -
Executar navegação e planejamento. - Praticar gerenciamento de energia e
desempenho. - Exercitar comunicações roteirizadas. - Simular missões
históricas e modernas. - Produzir registros e debriefings. - Comparar o
plano com o resultado.

### Limitações a registrar

-   O mapa F10 e os recursos de missão são ferramentas do simulador, não
    necessariamente representações históricas.
-   O kneeboard é uma interface do DCS; o conteúdo inserido pode ser
    histórico, moderno ou didático.
-   A disponibilidade e o comportamento dos rádios, ATC, JTAC, IA,
    sensores e armamentos dependem do módulo, mapa, missão, versão e
    configuração.
-   Um procedimento reproduzido no DCS não comprova que ele era usado
    daquela forma na realidade.
-   Mods e campanhas de terceiros devem ser identificados como tais.

## 7. Padrão de nomenclatura dos arquivos

-   `00_` --- apoio e governança do projeto.
-   `01_` --- arquitetura geral e índice.
-   `02_` --- fundamentos compartilhados.
-   `10_` --- trilha P-51D.
-   `20_` --- trilha F/A-18C.
-   `30_` --- trilha JTAC/Rover.
-   `90_` --- glossário.
-   `99_` --- referências e bibliografia geral.

## 8. Como evoluir o material

Quando um tema for estudado: 1. Identificar a pergunta e o objetivo. 2.
Verificar a documentação técnica, histórica ou doutrinária apropriada.
3. Atualizar o capítulo correspondente. 4. Atualizar o glossário quando
surgir um termo novo. 5. Criar ou atualizar o exercício no DCS. 6.
Registrar o que o simulador reproduz e o que não reproduz. 7. Anotar
dúvidas ainda abertas.

## 9. Decisões ainda pendentes

-   Versão do DCS e módulos efetivamente instalados.
-   Mapas disponíveis (Normandia, The Channel, Marianas, Síria etc.).
-   Preferência por missões próprias ou campanhas existentes.
-   Nível de detalhe histórico desejado para cada teatro.
-   Formato final de cartões de kneeboard.
-   Convenção de unidades por trilha (pés, metros, milhas náuticas,
    milhas terrestres, nós, km/h).
-   Se haverá uma trilha adicional dedicada a procedimentos de rádio e
    alfabeto fonético.

------------------------------------------------------------------------

## 10. Regra de ouro

**Primeiro entender o contexto; depois estudar o procedimento; em
seguida preparar os documentos; por fim executar no DCS e avaliar.**

O simulador é o laboratório, não a fonte única da verdade.
