# Roteiro de apresentação — 10 minutos

**Interferência eletromagnética em sistemas de ressonância magnética** · IE321 · 14 slides
**Daniel** apresenta os slides 1 a 5 e 12 a 14 · **Rafael** apresenta os slides 6 a 11

---

## Como usar este roteiro

- O texto entre aspas é a **fala**, escrita por extenso. Não decore: leia duas ou três vezes para fixar a ordem das ideias e fale com as suas palavras. O que precisa sair igual são os **números**.
- O texto **[entre colchetes]** não se fala: é o que fazer enquanto fala — apontar uma equação, uma linha da tabela, um painel da figura.
- **Nenhuma equação é lida símbolo por símbolo.** Em toda a apresentação, a fala diz o que a equação faz e o dedo aponta o termo que importa.
- Os tempos são alvos. **Façam um ensaio cronometrado**: fala técnica rende menos palavras por minuto do que conversa normal, e é comum estourar nos slides 6, 7 e 10.

---

## Linha do tempo

| Slide | Quem | Assunto | Entra em | Dura |
|---|---|---|---|---|
| 1 | Daniel | Título | 0:00 | 15 s |
| 2 | Daniel | Como funciona + vítima de CEM | 0:15 | 70 s |
| 3 | Daniel | As cinco fontes | 1:25 | 35 s |
| 4 | Daniel | Da interferência ao artefato | 2:00 | 50 s |
| 5 | Daniel | Impacto clínico | 2:50 | 20 s |
| **—** | **→** | **passagem: Daniel → Rafael** | **3:10** | — |
| 6 | Rafael | Schelkunoff | 3:10 | 60 s |
| 7 | Rafael | Material ou aberturas | 4:10 | 60 s |
| 8 | Rafael | Guia de onda abaixo do corte | 5:10 | 55 s |
| 9 | Rafael | Captação e ruído térmico | 6:05 | 40 s |
| 10 | Rafael | Ganho de processamento | 6:45 | 50 s |
| 11 | Rafael | Expressão geral e banda larga | 7:35 | 50 s |
| **—** | **→** | **passagem: Rafael → Daniel** | **8:25** | — |
| 12 | Daniel | Mitigação passiva e ativa | 8:25 | 40 s |
| 13 | Daniel | Métodos lineares e CNN | 9:05 | 40 s |
| 14 | Daniel | Conclusões | 9:45 | 15 s |

São duas passagens: **Daniel nos slides 1 a 5** (3:10 no total), **Rafael nos slides 6 a 11** (5:15) e o **Daniel volta nos slides 12 a 14** (1:35).

**Daniel marca o relógio em 3:10**, na passagem. **Rafael marca em 8:25**, na devolução. Quem estiver atrasado no seu marco corta do *seu* trecho pelo *Plano B* — não do trecho do outro.

---

## Slide 1 — Título · 15 s

> **DANIEL:** "Boa tarde. Eu sou o Daniel, este é o Rafael, e o nosso tema é interferência eletromagnética em ressonância magnética. A nossa ideia é destacar como uma interferência eletromagnética aparece na imagem, quais são as possíveis fontes dessa interferência e estratégias para mitigar esse problema."

---

## Slide 2 — Como funciona + vítima de CEM · 70 s

São duas partes e elas não se misturam: primeiro **como a imagem se forma**, depois **por que isso é um problema de CEM**. Faça uma pausa curta entre as duas.

### Parte A — como funciona · 25 s

Nada do que vem aqui está escrito no slide. É fala pura, dita de corrido.

> **DANIEL:** "Antes, devemos entender como a imagem por ressonância magnética é formada. Basicamente, o paciente entra num campo magnético estático forte, que alinha a magnetização nuclear do hidrogênio do seu corpo. Um pulso de radiofrequência é emitido numa frequência determinada, e esse pulso tira a magnetização do alinhamento. Quando o pulso termina, os prótons de hidrogênio voltam precessando, e essa precessão induz uma tensão na bobina receptora, por lei de Faraday. **Essa tensão induzida é o sinal da imagem.** E ela é da ordem de microvolts."

### Parte B — por que é uma vítima · 45 s

> **DANIEL:** "Ou seja, a bobina receptora é, para efeito de engenharia, uma antena ressonante de altíssima sensibilidade. Do ponto de vista de CEM, isso diz que qualquer campo que chegue nessa faixa é digitalizado junto com o sinal de ressonância e reaparece na imagem como um artefato de zíper, com linhas brilhantes paralelas. Em geral, para proteger a ressonância magnética, uma proteção chamada "RF shielding" (um tipo de gaiola de Faraday) é colocada em volta da sala onde o aparelho de ressonância está inserido. Só que essa proteção é muito volumosa, e não é adequada para equipamentos de MRI de campo ultrabaixo (em torno de 0,1 T), que são menores e têm intenção de serem portáteis também."
>
> **[aponte a primeira equação]** A frequência de RF que mencionei, é chamada "frequência de Larmor" e é proporcional ao campo magnético em volta. É ela que diz **onde**, no espectro, cada equipamento é vulnerável.
>
> **[aponte a tabela]** Em 1,5 e 3 T, o comprimento de onda é de poucos metros. E em 0,055 T, são 129 metros, maior que a instalação inteira."

---

## Slide 3 — As cinco fontes · 35 s

> **DANIEL:** "Com base na frequência de ressonância e no comprimento de onda do pulso de RF, podemos ter interferências de um tipo ou de outro. Por exemplo, para alto campo, temos comprimentos de onda menores e assim, mesmo a sala estando protegida pelo "RF shielding", algumas falhas na blindagem (como nas descontinuidades entre a parede e a porta da sala, que podem ser mais ou menos do tamanho do comprimento de onda de ~2m), podem fazer com que sinais externos a sala prejudiquem a imagem da ressonância magnética. Em outros casos, quando cabos elétricos ou cabos de rede passam por dentro de guias de onda (o que não era para acontecer), os cabos se tornam uma antena que capta RF fora da sala e a reirradia dentro dela. Um exemplo relatado na pesquisa mostrava que o simples fato do cabo de uma luminária estar ligado a uma tomada externa, isto causava artefato na imagem (mesmo com a luminária desligada). Além disso, equipamentos ligados à tomada interna da sala e eletrônica do próprio equipamento de ressonância podem causar interferência.
>
> **[aponte a última linha do slide]** Então, para algum destes casos, simplesmente o "RF shielding" não é suficiente para eliminar interferência, sendo necessário utilizar outras estratégias para mitigar isso."

---

## Slide 4 — Da interferência ao artefato · 50 s

> **DANIEL:** "A reconstrução da imagem é feita por transformada de Fourier, e ela converte frequência em posição. Então um sinal de interferência que chega na bobina receptora acaba sendo tratado como se viesse de dentro do corpo analisado.
>
> **[aponte a equação]** Esta equação determina onde a coluna/linha do ruído na imagem aparece: o desvio de frequência vezes a razão entre campo de visão e largura de banda.
>
> Daí sai a consequência prática mais útil: **mudar a largura de banda do protocolo move o artefato**, sem que a fonte tenha mudado. É assim que se reconhece que o problema é interferência.
>
> O caso de banda larga é o traiçoeiro — não forma linha nenhuma, só levanta o ruído.
>
> **[aponte a figura]** E esta é a luminária do caso que eu citei. Onde o cabo passava pelo guia de onda, e o artefato persistia com ela desligada."

---

## Slide 5 — Impacto clínico · 20 s

Slide de passagem. Não pare nele.

> **DANIEL:** "Reconhecer esse padrão de interferência é importante porque está diretamente relacionado ao sucesso do exame ou não. A imagem pode ter um risco de falso-positivo, pode encobrir um tecido, e dar falso-negativo, e mais a perda de SNR. De acordo com a pesquisa, o critério prático para distinguir o zíper de outros artefatos de imagem é a **persistência** da mesma linha ou coluna de ruído em todas as imagens de ressonância tiradas em sequência."

### Passagem — Daniel → Rafael

> **DANIEL:** "Até aqui, o que a literatura relata. Agora o Rafael mostra o cálculo que a gente refez, para entender por que a sala blinda — e por que, mesmo assim, ela falha."

---

## Slide 6 — Schelkunoff · 60 s

Mude o tom aqui: acabou a revisão, começa a fundamentação de vocês.

> **RAFAEL:** "Obrigado. Agora, por que a sala funciona. Nós refizemos esse cálculo pelo modelo de Schelkunoff.
>
> A eficiência de blindagem é a soma de três parcelas: absorção, reflexão e um termo de múltiplas reflexões.
>
> **[aponte A e δ]** A absorção depende só da espessura sobre a profundidade de penetração — e, para o cobre, nessas frequências, essa profundidade é de alguns micrometros. Qualquer chapa real absorve muito.
>
> **[aponte R]** A reflexão depende do descasamento entre a impedância de onda e a do metal. E aqui o tipo de fonte importa: para fonte magnética próxima, a impedância de onda é baixa, e a reflexão cai quando a frequência cai.
>
> **[aponte o diagrama]** Este diagrama é o nosso cálculo: uma onda de 63,9 megahertz, numa folha de cobre de **um décimo de milímetro**, perde 96 dB só na primeira interface, mais 105 dB atravessando, e recupera 6 dB na saída. Total de 195 dB."

---

## Slide 7 — Material ou aberturas · 60 s

O slide mais importante da primeira metade. É aqui que o cálculo de vocês vira conclusão de projeto.

> **RAFAEL:** "Então, se o metal dá 178 dB em 1,5 tesla, por que a especificação é 100? Porque **não é o metal que limita**.
>
> Uma fenda é uma antena. Pelo princípio de Babinet, ela é complementar a um dipolo de mesmas dimensões, e ressoa quando o comprimento chega a meio comprimento de onda.
>
> **[aponte a linha da fenda de 1 cm]** Olhem a fenda de 1 centímetro: 76 dB em 0,055 tesla, mas só **47 dB em 1,5 e 41 dB em 3 tesla**. Uma fresta de um centímetro derruba a blindagem de 178 para 47 dB.
>
> E o que conta é a **maior dimensão**, não a área: um risco fino é pior que um furo redondo de mesma área.
>
> **[aponte a última linha da tabela]** Lendo ao contrário: em 0,055 tesla seriam precisos 0,21 milímetro de cobre para 100 dB; em 3 tesla, 16 micrometros. Em campo ultrabaixo o material volta a pesar.
>
> Ou seja: em alto campo, a sala falha nas frestas, não no metal. É por isso que a porta é, empiricamente, o ponto de falha mais comum.
>
> E, além das frestas que ninguém quer, existe uma abertura que é feita **de propósito** na parede — é o próximo slide."

---

## Slide 8 — Guia de onda abaixo do corte · 55 s

> **RAFAEL:** "Essa abertura é o guia de onda.
>
> A sala precisa de passagens: gases medicinais, soro, contraste, fibra óptica. A solução é um duto metálico operando **abaixo da frequência de corte**.
>
> Num tubo oco só existem modos TE e TM, e todos eles têm corte. Para 10 centímetros de diâmetro, o corte fica em 1,76 gigahertz — muito acima de qualquer frequência de Larmor.
>
> Abaixo do corte o campo não se propaga, ele decai exponencialmente: cerca de **32 dB a cada comprimento igual a um diâmetro**. **[aponte a curva azul]** É esta curva aqui, o tubo vazio.
>
> **[aponte a curva laranja]** Agora, basta introduzir um condutor e passa a existir modo TEM, que tem corte **zero** — ele propaga em qualquer frequência, inclusive em corrente contínua.
>
> Então um cabo dentro do guia não enfraquece a blindagem: ele **anula**. É o mecanismo exato do caso da luminária que o Daniel mostrou."

---

## Slide 9 — Captação e ruído térmico · 40 s

Slide instrumental: ele monta a expressão do slide 11. Não se alongue.

> **RAFAEL:** "Agora, da interferência até o pixel. São duas peças.
>
> **[esquerda]** Pela lei de Faraday, a tensão induzida na bobina cresce com a frequência e é máxima com o campo normal ao plano dela. Em campo distante, isso vira uma **altura efetiva** — a bobina é uma antena como outra qualquer.
>
> **[direita]** Do outro lado está a referência: o ruído térmico de Johnson–Nyquist, em que a resistência é a da própria bobina somada às perdas induzidas no paciente.
>
> A razão entre as duas é a relação interferência-ruído **por amostra**. Guardem esse nome, porque é o que muda no próximo slide."

---

## Slide 10 — Ganho de processamento · 50 s

> **RAFAEL:** "E comparar as duas por amostra **subestima** o artefato, porque a transformada trata as duas de modo diferente.
>
> A senoide soma **em fase** ao longo das amostras, e cresce com o quadrado do número de amostras. O ruído soma **em potência**, e cresce linearmente. Sobra um ganho igual ao número de amostras: para 256 amostras, são 24 dB. A nossa simulação deu 24,1.
>
> **[painel a]** Aqui a interferência está **24 dB abaixo do ruído em cada amostra**, e já produz uma linha visível. **[painel c]** Aqui está só 4 dB abaixo do ruído, e a linha é gritante.
>
> **[painel d]** E este último tem a **mesma potência** do anterior, só que espalhada pela banda. Nenhuma linha: o ruído apenas subiu 1,5 dB."

---

## Slide 11 — Expressão geral e banda larga · 50 s

> **RAFAEL:** "Encadeando as etapas anteriores, chega-se a esta expressão do artefato no pixel: captação, menos blindagem, mais ganho de processamento.
>
> **[esquerda]** São quatro consequências, eu destaco duas. A blindagem entra **decibel por decibel** — cada decibel perdido numa fenda é um decibel a mais no artefato. E, para uma fonte **dentro** da sala, a eficiência de blindagem é zero na expressão: é por isso que conformidade com a IEC 60601 não garante ausência de artefato.
>
> **[direita]** Falta a interferência difusa, aquela que não faz linha. O aparelho de anestesia derrubou a SNR de 64,4 para 32,9, ou seja, 5,8 dB. Invertendo a conta, ele injetou quase **quatro vezes** a potência do ruído térmico.
>
> E como a SNR cresce com a raiz do número de médias, recuperar a imagem exigiria **3,8 vezes o tempo de exame** — sem que aparecesse uma única linha na imagem."

### Passagem — Rafael → Daniel

> **RAFAEL:** "É com isso que eu fecho a parte teórica. O Daniel mostra agora o que se faz, na prática, contra essa interferência."

---

## Slide 12 — Mitigação passiva e ativa · 40 s

> **DANIEL:** "Obrigado. Na prática clínica, a interferência é controlada por meio da blindagem e filtragem e da identificação da fonte.
>
> A blindagem e a filtragem se referem ao RF shielding e à filtragem das tomadas.
>
> A triagem da fonte é uma sequência de passos para identificar a fonte de ruído que causou o artefato em uma imagem: (i) confirmar que se trata de interferência de RF, por exemplo trocando as direções de codificação; (ii) verificar se a porta está fechada; (iii) retirar cabos do guia de onda; (iv) desconectar equipamentos das tomadas da sala; (v) repetir o exame em um simulador; e (vi) só então acionar o fabricante ou a empresa de blindagem.
>
> Só que tudo isso, de acordo com o que vimos, pode não ser suficiente. Por causa disso, existem os métodos de mitigação ativa: em vez de bloquear a interferência, esses métodos medem-na e subtraem-na.
>
> **[aponte a figura]** Uma alternativa, por exemplo, é colocar bobinas sensoras ao redor do equipamento, que captam apenas a interferência. Conhecendo também a relação entre essas sensoras e a bobina receptora, é possível subtrair os dados de interferência antes de formar a imagem."

---

## Slide 13 — Métodos lineares e CNN · 40 s

> **DANIEL:** "Os métodos lineares estimam uma relação **linear** entre as sensoras e a receptora, por ajuste matemático, seja no domínio da frequência ou no domínio do tempo. Eles reduzem a interferência, mas ainda têm os seus defeitos.
>
> Outro método consiste em utilizar aprendizado profundo. A proposta pesquisada diz que, a cada repetição da sequência de pulso de RF, uma janela **sem excitação de RF** é aberta. Nessa janela, a bobina receptora grava só interferência, e a rede aprende essa relação durante o próprio exame. Assim a rede neural aprende o padrão de **interferência** e pode subtraí-lo dos dados, sem comprometer a imagem.
>
> De acordo com os autores desta pesquisa, nos testes, o ruído caiu de 1,44 para 0,58 **sem nenhuma blindagem**. Praticamente o mesmo valor que seria obtido com uma gaiola de Faraday completa. E funcionou também em 1,5 tesla com a porta da sala aberta."

---

## Slide 14 — Conclusões · 15 s

Não leia os marcadores do slide. Duas frases e pare.

> **DANIEL:** "Fechando: o problema não está no metal da sala — está nas frestas, nos cabos que atravessam o guia de onda e nas fontes que ficam dentro dela, e é por isso que uma sala conforme ainda produz artefato. O caminho não é blindar mais, é medir a interferência e subtraí-la. Obrigado."

---

## Plano B (se estourar o tempo)

Cada um corta do seu próprio trecho, nesta ordem.

**Daniel — slides 1 a 5 e 12 a 14**

1. **Slide 2, Parte A** → resuma em uma frase: "o sinal da imagem é uma tensão de microvolts numa antena sintonizada, e o campo do equipamento decide qual é o problema de blindagem." Economiza 20 s.
2. **Slide 5** → "o impacto clínico vai de falso-positivo a exame cancelado; o critério de distinção é a persistência na série." Economiza 10 s.
3. **Slide 3** → cite só as duas últimas fontes, que são as que motivam o resto. Economiza 15 s.
4. **Slide 12** → não enumere os seis passos da triagem: "existe uma sequência de triagem, que vai de trocar a direção de codificação até acionar a empresa de blindagem." Economiza 15 s.

**Rafael — slides 6 a 11**

1. **Slide 9** → "a bobina capta pela lei de Faraday e compete com o ruído térmico; a razão entre os dois é a interferência-ruído por amostra." Economiza 25 s.
2. **Slide 6** → não abra as três parcelas do diagrama: dê o total de 195 dB e siga. Economiza 15 s.
3. **Slide 8** → corte a lista de passagens (gases, soro, contraste) e vá direto ao duto abaixo do corte. Economiza 10 s.

**Nunca cortem os slides 7, 10 e 11:** são a contribuição própria do trabalho.

---

## Perguntas prováveis

Responde quem apresentou o slide. Se a pergunta cruzar as duas metades, quem apresentou começa e o outro complementa.

**RAFAEL — "Por que a blindagem magnética piora em baixa frequência?"**
> "Porque as duas parcelas caem juntas. A absorção cai porque a profundidade de penetração cresce. E a reflexão depende do descasamento entre a impedância de onda e a do metal: para fonte magnética próxima, a impedância de onda é proporcional à frequência e a do metal à raiz da frequência, então a reflexão cai com a raiz de f."

**RAFAEL — "Por que a porta é o ponto fraco, e não a parede?"**
> "Porque a parede é contínua e a porta não. O vão em volta da folha tem comprimento da ordem de metros, que é justamente meio comprimento de onda em 1,5 tesla. A fresta fica com o tamanho certo para ressoar, e é por isso que ela leva contatos de cobre em todo o perímetro."

**DANIEL — "Por que isso nasceu em campo ultrabaixo e não em alto campo?"**
> "Por custo. Em 0,055 tesla o comprimento de onda é de 129 metros, o acoplamento é de campo próximo, e blindar fica caro justamente onde o equipamento é barato — a gaiola passaria a custar mais que o próprio equipamento. Mas o trabalho do Zhao mostrou o método funcionando também em 1,5 tesla."

**RAFAEL — "Por que um cabo no guia de onda anula tudo?"**
> "Porque o modo TEM exige dois condutores. Num tubo oco ele não existe, e todo modo possível tem frequência de corte. Com um cabo dentro, passam a existir dois condutores, surge o TEM, e esse modo tem corte zero: propaga em qualquer frequência."

**RAFAEL — "Por que 100 dB serve tanto para 1,5 quanto para 3 tesla?"**
> "Porque, na expressão do artefato, a altura efetiva da bobina e a tensão de ruído crescem as duas com a frequência. A razão entre elas fica aproximadamente constante, então o requisito de blindagem não muda."

**RAFAEL — "Se o equipamento é conforme com a IEC 60601-1-2, não basta?"**
> "Não. Para uma fonte dentro da sala, a eficiência de blindagem é zero na expressão. E a perturbação tolerável por uma bobina sintonizada é muito mais restrita do que a exigida de um eletromédico genérico — equipamentos conformes produzem artefato visível."

**RAFAEL — "De onde vêm os 3,8 vezes o tempo de exame?"**
> "A perda de 5,8 dB, invertida, dá uma razão de potência de 3,8 entre o ruído com e sem a interferência. Como a SNR cresce com a raiz do número de médias, para recuperar a SNR original é preciso multiplicar o número de médias — e com ele o tempo — por 3,8."

**DANIEL — "A rede neural pode criar estrutura falsa na imagem?"**
> "Não, porque ela não gera imagem. Ela prevê o sinal de interferência nos dados brutos, e esse sinal é subtraído antes da reconstrução. A anatomia nunca passa pela rede."
