# Inspiração biológica

O cérebro humano é um sistema cognitivo composto de neurônios interconectados por uma rede de sinapses e que cooperam entre si para processar informações de maneira distribuída<sup>[[1]](#ref1)</sup>. Um neurônio ou célula nervosa se diferencia das outras células por ser capaz de responder à estímulos do meio em que se encontram, através de modificações da diferença de potencial elétrico existente entre a superfície interna e externa da membrana celular<sup>[[2]](#ref2)</sup>.

Sua estrutura morfológica é formada por um corpo celular contendo um núcleo, que é o centro metabólico do neurônio<sup>[[2]](#ref2)</sup>. A comunicação com outros neurônios se dá através de ramificações conhecidas como dendritos, responsáveis por receber as informações, ou impulsos nervosos, e conduzi-las até o corpo celular. Aqui, a informação é processada e novos impulsos são gerados.

Existe também uma ramificação prolongada única chamada axônio, responsável por transmitir os impulsos do corpo celular para suas extremidades. As extremidades do axônio são conectadas com dendritos de outros neurônios pelos pontos de contato chamados de sinapses, conforme ilustra a FIGURA 1<sup>[[9]](#ref9)</sup> a seguir.

FIGURA 1 - ESTRUTURA DE UM NEURÔNIO
![Estrutura de um neurônio biológico](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Estrutura%20de%20um%20neur%C3%B4nio%20biol%C3%B3gico.png)

É por meio das sinapses que os neurônios se unem funcionalmente, formando redes neurais. As sinapses funcionam como válvulas e são capazes de controlar a transmissão de impulsos - isto é, o fluxo da informação - entre os neurônios na rede neural<sup>[[3]](#ref3)</sup>. Quando estes impulsos se propagam pelo axônio e chegam até as conexões sinápticas, provocam modificações nas membranas dessas terminações liberando moléculas de vários tipos com o nome genérico de neurotransmissores, que são transmitidos ao longo do terminal do axônio até o dendrito de um outro neurônio. Tais moléculas de neurotransmissores ao se unirem ao dendrito, provocam modificações em sua membrana, resultando em um potencial de ação ou dificultando seu aparecimento.

Em cada sinapse, o número de neurotransmissores que podem ser liberados para uma mesma frequência de impulsos do axônio representa a informação armazenada nesta sinapse. A cada vez que uma sinapse é ativada, aumenta-se o número de neurotransmissores liberados na conexão sináptica, reforçando a intensidade de conexão entre dois neurônios<sup>[[4]](#ref4)</sup>. Este processo é conhecido como facilitação, descrito na Lei de Hebb proposta pelo neuropsicólogo Donald Hebb. Essa lei afirma que a intensidade de uma conexão sináptica entre dois neurônios aumenta quando os dois neurônios estão excitados simultaneamente. Com a possibilidade de variação dos potenciais sinápticos entre os neurônios, as redes neurais podem sofrer alterações estruturais no cérebro, levando à um novo conhecimento ou uma nova experiência.

Dado o entendimento biológico de um neurônio, segue-se para sua construção artificial. 

# O neurônio artificial

As primeiras pesquisas para o desenvolvimento de um modelo computacional baseado no comportamento do cérebro humano datam em 1943, quando um psiquiatra e neuroanatomista Warren McCulloch e um matemático Walter Pitts publicaram um trabalho descrevendo sobre o cálculo lógico das redes neurais, unificando os estudos de neurofisiologia e lógica matemática<sup>[[5]](#ref5)</sup>. 

Os autores propuseram um modelo artificial matemático baseado nos neurônios biológicos, afirmando que uma rede neural com um número suficiente de neurônios, com conexões sinápticas ajustadas apropriadamente e operando de forma síncrona, realizaria a computação de qualquer função<sup>[[6]](#ref6)</sup>.

Conforme ilustra a FIGURA 2<sup>[[2]](#ref2)</sup> a seguir, o neurônio artificial é uma estrutura lógico-matemática que procura simular a forma, o comportamento e as funções de um neurônio biológico, conforme descrito na sessão anterior. A grosso modo, pode-se associar os dendritos aos sinais entrada, o corpo celular ao neurônio junto a sua função de ativação e o axônio à saída.

FIGURA 2 - MODELO DO NEURÔNIO ARTIFICIAL PROPOSTO POR MCCULLOCH E PITTS 
![Modelo de neurônio artificial](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Modelo%20de%20neur%C3%B4nio%20artificial.png)

Os dendritos são os sinais de entrada, cujas ligações com o corpo celular, associadamente chamado de neurônio artificial, são realizadas através de canais de comunicação que estão associados à um determinado peso sináptico. Os estímulos captados pelas entradas são processados pelo neurônio artificial e o limiar de ativação do neurônio biológico é substituído pela função de transferência<sup>[[1]](#ref2)</sup>.

De acordo com <sup>[[7]](#ref7)</sup>, o entusiasmo pela pesquisa neste campo cresceu durante os anos 50 e 60. Neste período, Frank Rosenblatt afirmou com o seu novo modelo, o Perceptron, que se fossem acrescentadas sinapses ajustáveis ao modelo desenvolvido por McCulloch e Pits, ele poderia ser treinado  para classificar certos tipos de padrões<sup>[[5]](#ref5)</sup>.

Com a definição do neurônio artificial, deu-se início às pesquisas sobre as redes neurais artificias, que são descritas a seguir. 

# Redes Neurais Artificiais

As Redes Neurais Artificiais (RNA) são sistemas paralelos distribuídos, compostos por neurônios dispostos em uma topologia com várias camadas, que podem ser classificadas em: camadas de entrada, onde os padrões do exterior são expostos à rede; camada oculta, onde é feito o processamento; e a camada de saída, onde o resultado do processamento é apresentado. As diferentes possibilidades de conexões entre as camadas de neurônios podem gerar diversas topologias ou arquiteturas distintas<sup>[[1]](#ref2)</sup>. A FIGURA 3<sup>[[2]](#ref2)</sup> a seguir representa um destes tipos de topologias, na qual a Rede Neural Artificial possui apenas uma cada oculta.

FIGURA 3 - REDE NEURAL ARTIFICIAL COM UMA CAMADA OCULTA
![Rede neural artificial com uma camada oculta](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Rede%20neural%20artificial%20com%20uma%20cama%20oculta.png)

As redes neurais possuem dois modos de operação, conhecidos como Feedforward e Propagation, conforme ilustra a FIGURA 4 a seguir

FIGURA 4 - MODOS DE OPERAÇÃO DAS REDES NEURAIS

![Modos de operação das redes neurais artificiais](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Modos%20de%20opera%C3%A7%C3%A3o%20das%20redes%20neurais%20artificiais.png)

FONTE: O autor (2022).

O modo Feedforward consiste em apresentar um padrão para as unidades de entrada e propagar estes sinais pela rede, produzindo as saídas das unidades ocultas. Já o modo Propagation consiste em apresentar um padrão de entrada para as unidades de entrada, assim como um padrão de saída desejado para a camada de saída, e por fim alterar os parâmetros da rede para tornar a saída real mais próxima à de destino.

Para <sup>[[8]](#ref8)</sup>, o principal objetivo almejado com a estrutura de funcionamento de uma Rede Neural Artificial e com algoritmos de aprendizagem é a capacidade de generalização, ou seja, produzir saídas adequadas para entradas inexistentes durante o processo de aprendizagem. 

De acordo com <sup>[[9]](#ref9)</sup>, denomina-se algoritmo de aprendizagem um conjunto de regras bem definidas para a solução de um problema específico. Isto é feito através de um processo iterativo de ajustes aplicados aos pesos das conexões sinápticas entre os neurônios que correspondem ao aprendizado. 

Neste contexto, existem diversos tipos de algoritmos específicos para determinadas topologias de RNA’s, sendo os algoritmos de aprendizagem supervisionada e não supervisionada as abordagens mais comuns utilizadas. Para <sup>[[10]](#ref10)</sup>, os algoritmos de aprendizagem não supervisionada recebem apenas os atributos de entrada e têm por objetivo construir um modelo que estabelece padrões em comum entre os atributos disponibilizados, classificando-os em grupos de características similares. Já os algoritmos de aprendizagem supervisionada recebem um conjunto de atributos com valores de entrada e saídas. Esse tipo de aprendizado tem como característica induzir o resultado do processamento.

Com isso, torna-se possível para as RNA’s resolver problemas complexos, em especial problemas relacionados à classificação, predição, reconhecimento de padrões e controle. A razão desse feito se dá ao fato de que uma Rede Neural Artificial, composta por uma ou mais camadas ocultas com um número adequado de neurônios e seus pesos sinápticos devidamente ajustados, possa aproximar praticamente qualquer função não linear contínua com restrições práticas  em um dado intervalo <sup>[[11]](#ref11)</sup>.

De acordo com <sup>[[12]](#ref12)</sup>, a classe de soluções que podem ser obtidas de redes neurais com duas camadas não é suficiente em aplicações exigentes, pois há muitos problemas para os quais estes discriminantes lineares são insuficientes para induzir ao erro mínimo. Alternativamente, dado um número adequado de camadas ocultas com suas respectivas unidades, pode-se implementar limites de decisão arbitrários, conforme ilustra a FIGURA 5<sup>[[12]](#ref12)</sup> a seguir.

FIGURA 5 - DISCRIMINANTES
![Discriminantes](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Discriminantes.png)

A dificuldade em aproximar qualquer função não linear consiste em encontrar os parâmetros corretos desta função. Um dos métodos mais populares para estimar os parâmetros das redes neurais multicamadas de forma supervisionada é baseado em gradiente descendente em erro – o algoritmo de retropropagação. Este método consiste em designar como os parâmetros das camadas ocultas devem ser aprendidos de forma a aproximar a saída obtida à saída desejada da rede. Através deste método, pode-se calcular um erro efetivo para cada unidade oculta e, portanto, derivar uma regra de aprendizado para os parâmetros das unidades das camadas ocultas<sup>[[12]](#ref12)</sup>.

A FIGURA 6<sup>[[12]](#ref12)</sup> a seguir ilustra uma rede neural artificial de três camadas com d entradas representando o espaço de características, com nh unidades ocultas responsáveis por trazer a não linearidade à rede, e zc unidades de saída representando as classificações.

FIGURA 6: Rede neural artificial de três camadas

![Rede neural artificial de três camadas](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Rede%20neural%20artificial%20de%20tr%C3%AAs%20camadas.png)

Conforme ilustra a FIGURA 6, durante o modo Feedforward, um padrão de entrada é apresentado à camada de entrada. Cada unidade de entrada emite seu componente xi correspondente. Cada uma das nh unidades ocultas computam a sua ativação líquida netj como sendo o produto interno dos componentes xi das entradas com seus respectivos pesos wji. As unidades ocultas emitem seus componentes yj correspondentes, como sendo a aplicação da função de transferência não linear sob a sua ativação líquida<sup>[[12]](#ref12)</sup>.

Da mesma forma, cada uma das unidades de saída zc computam netk como sendo o produto interno dos componentes yj com seus respectivos pesos wkj. Os componentes zk desta camada são obtidos através da aplicação de funções discriminantes para a classificação.

Durante o processo de treinamento da rede neural, as saídas reais são comparadas com as saídas desejadas através da função erro, e qualquer diferença entre as saídas é utilizada no treinamento dos parâmetros em toda a rede. Dessa forma, esta função é minimizada quando seus parâmetros são aprendidos de forma a aproximar a saída real da rede com a saída desejada. O processo de aprendizagem dos parâmetros da rede neural se dá através do gradiente, e este é definido como a velocidade com que os pesos e vieses de uma unidade se altera conforme o aprendizado da rede neural. O gradiente de uma unidade qualquer da rede neural pode ser encontrado através da Equação 1 adiante.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\Delta w_m_n=-\eta\ \frac{\partial J}{\partial w_m_n} \ \ \ \ \ \ \ \ (1)" /> 
</div>
<br>

Onde:
* <img src="https://latex.codecogs.com/gif.latex?\Delta w_m_n" /> é o gradiente da unidade _n_ da camada _m_;
* <img src="https://latex.codecogs.com/gif.latex?\eta" /> é a taxa de aprendizagem, onde diz respeito ao tamanho relativo da mudança nos pesos;
* <img src="https://latex.codecogs.com/gif.latex?\partial J" /> é a derivada da função custo;
* A derivada parcial de <img src="https://latex.codecogs.com/gif.latex?\partial J" /> em relação à <img src="https://latex.codecogs.com/gif.latex?\partial w_m_n" /> diz respeito a quanto uma mudança em <img src="https://latex.codecogs.com/gif.latex?\partial w_m_n" /> afeta <img src="https://latex.codecogs.com/gif.latex?\partial J" />

Utilizando a rede neural de três camadas ilustrada na FIGURA 7 como demonstração, pode-se adaptar a Equação 2 à esta rede. Inicialmente, considere-se os pesos w<sub>kj</sub> das unidades _j_ da camada _k_ de saída. Como a função de erro _J_ não é explicitamente dependente de w<sub>kj</sub>, deve-se usar a regra da cadeira para diferenciação, conforme a Equação 2.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial w_k_j}=\frac{\partial J}{\partial net_k}\frac{\partial net_k}{\partial w_k_j}=\delta _k\frac{\partial net_k}{\partial w_k_j} \ \ \ \ \ \ \ \ (2)" />
</div>
<br>

De acordo com <sup>[[12]](#ref12)</sup>, o último termo da Equação 2 pode ser simplificado conforme a Equação 3 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial net_k}{\partial w_k_j}=y_j \ \ \ \ \ \ \ \ (3)" /> 
</div>
<br>

A sensibilidade da unidade _k_ descreve como o erro geral se altera com a ativação desta unidade, e é definida como:

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\delta _k=\frac{\partial J}{\partial net_k} \ \ \ \ \ \ \ \ (4)" /> 
</div>
<br>

A Equação 4 pode ser simplificada como:

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\delta _k=-\frac{\partial J}{\partial net_k}=\frac{\partial J}{\partial z_k}\frac{\partial z_k}{\partial net_k}=(t_k-z_k)f'(net_k)y_j \ \ \ \ \ \ \ \ (5)" /> 
</div>
<br>

Com isso, tem-se a possibilidade de calcular o gradiente dos pesos da camada _k_, como definido na Equação 6 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\Delta w_k_j=\eta \delta _k y_j=\eta(t_k-z_k)f'(net_k)y_j \ \ \ \ \ \ \ \ (6)" /> 
</div>
<br>

O processo de aprendizagem do parâmetro peso da unidade _j_ da camada _k_ da rede ocorre em tendência a reduzir o erro, conforme a Equação 7 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?w'_k_j=w_k_j+\Delta w_k_j \ \ \ \ \ \ \ \ (7)" /> 
</div>
<br>

Onde:
* <img src="https://latex.codecogs.com/gif.latex?w'_k_j" /> é o novo valor do peso da unidade _j_ da camada _k_;
* <img src="https://latex.codecogs.com/gif.latex?w_k_j" /> é o valor do peso atual da unidade _j_ da camada _k_;
* <img src="https://latex.codecogs.com/gif.latex?\Delta w_k_j" /> é o gradiente da unidade _j_ da camada _k_.

Da mesma forma, a regra de aprendizado para os pesos w<sub>ji</sub> das unidades _i_ da camada _j_ pode ser encontrada utilizando a regra da cadeia para diferenciação, pois a função de erro J não é explicitamente dependente de w<sub>ji</sub>. Tem-se:

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial w_j_i}=\frac{\partial J}{\partial y_j}\frac{\partial y_j}{\partial net_j}\frac{\partial net_j}{\partial w_j_i} \ \ \ \ \ \ \ \ (8)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial y_j}=\frac{\partial}{\partial y_j}[\frac{1}{2}\sum_{k=1}^{c}(t_k-z_k)^{2}] \ \ \ \ \ \ \ \ (9)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial y_j}=-\sum_{k=1}^{c}(t_k-z_k)\frac{\partial z_k}{\partial y_j} \ \ \ \ \ \ \ \ (10)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial y_j}=-\sum_{k=1}^{c}(t_k-z_k)\frac{\partial z_k}{\partial net_k}\frac{\partial net_k}{\partial y_j} \ \ \ \ \ \ \ \ (11)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\frac{\partial J}{\partial y_j}=-\sum_{k=1}^{c}(t_k-z_k)f'(net_k)w_j_k \ \ \ \ \ \ \ \ (12)" /> 
</div>
<br>

Na Equação 10 acima, teve-se que usar a regra da cadeia novamente, por não ser possível relacionar diretamente y<sub>j</sub> com z<sub>k</sub>. Na Equação 12, a soma final sobre as unidades de saída expressa como a saída da unidade oculta y<sub>j</sub> afeta o erro em cada unidade de saída. Em analogia a Equação 4, a sensibilidade para uma unidade oculta é definida na Equação 13 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\delta _j=f'(net_j)\sum_{k=1}^{c}w_k_j\delta _k \ \ \ \ \ \ \ \ (13)" /> 
</div>
<br>

A Equação 13 acima denota que a sensibilidade em uma unidade oculta é a soma das sensibilidades individuais nas unidades de saída ponderadas pelos pesos _j_ da camada _k_ multiplicados pela derivada da ativação líquida da unidade _j_. Portanto, a regra de aprendizado para os pesos das unidades _j_ da camada oculta _k_ é definida como:

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\Delta w_j_i=\eta x_j \delta _j=\eta x_jf'(net_j)\sum_{k=1}^{c}w_k_j\delta _k \ \ \ \ \ \ \ \ (14)" /> 
</div>
<br>

De forma análoga, o processo de aprendizagem do parâmetro peso da unidade _i_ da camada _j_ da rede ocorre em tendência a reduzir o erro, conforme definido na Equação 15 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?w'_j_i=w_j_i+\Delta w_j_i \ \ \ \ \ \ \ \ (15)" /> 
</div>
<br>

As Equações 6 e 14 descrevem o funcionamento do algoritmo de retropropagação de erros, pois a cada treinamento, o erro é propagado da camada de saída para as camadas anteriores, de forma a reajusta os pesos conforme a regra de aprendizagem. A essência deste algoritmo consiste na aplicação do conceito de gradiente descendente, onde através da regra da cadeira sob funções contínuas pode-se derivar a função de custo em relação a todos os parâmetros da rede neural.

Tendo conceituado a arquitetura de uma RNA, junto à um dos métodos existentes utilizado para o treinamento supervisionado, segue-se apresentando as técnicas de aprendizado de máquina em arquiteturas com múltiplas camadas de processamento.

## Aprendizado profundo

De acordo com <sup>[[13]](#ref13)</sup>, o aprendizado profundo, do inglês Deep Learning, refere-se a um conjunto de técnicas e arquiteturas de aprendizado de máquina, com a diferenciação  de utilizar múltiplas camadas de processamento de informações não lineares. Cada camada contém unidades que transformam os dados de entrada em informações que a próxima camada pode usar para executar uma determinada tarefa preditiva.

Para <sup>[[14]](#ref14)</sup>, o uso das técnicas de aprendizado profundo permitiu um progresso significativo nas áreas de processamento de imagem. Na indústria, estas técnicas são utilizadas para resolver tarefas práticas em uma variedade de campos como visão computacional, processamento de linguagem natural e reconhecimento automático de fala.

Segundo <sup>[[15]](#ref15)</sup>, existem diversas arquiteturas de redes neurais profundas popularmente utilizadas. São elas descritas a seguir.

## Redes neurais convolucionais

Em uma Rede Neural Convolucional (CNN), o termo convolução denota a função matemática de convolução que é um tipo especial de operação linear em que duas funções são multiplicadas para produzir uma terceira função. Esta, por sua vez, expressa como a forma de uma função é modificada pela outra. 
Existem três tipos de camadas que compõe a CNN, conhecidas como camadas convolucionais, camadas de pooling e camadas totalmente conectadas, como ilustra a FIGURA 8<sup>[[15]](#ref15)</sup> a seguir.

FIGURA 8 - CAMADAS DA ARQUITETURA CNN

![CAMADAS DA ARQUITETURA CNN](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Camadas%20da%20arquitetura%20CNN.png)

Nas camadas convolucionais, a operação matemática de convolução é realizada entre a imagem de entrada e um filtro de um determinado tamanho. Este filtro é formado por pesos inicializados aleatoriamente, atualizando-se a cada nova entrada durante o processo. Ao aplicar o filtro sobre a imagem de entrada com stride (passos) de tamanho n, o produto escalar é obtido entre o filtro e as coordenadas espaciais da imagem de entrada em relação ao tamanho e posição do passo do filtro, denominado como mapa de recursos<sup>[[15]](#ref15)</sup>.

As camadas de pooling são responsáveis por diminuir o tamanho do mapa de recursos convoluído para reduzir os custos computacionais. Portanto, assim como na convolução, é escolhido um filtro a ser aplicado por toda a saída da camada anterior, responsável por resumir toda a informação em um único valor através de métodos conhecidos como Sumarização.

Por fim, as camadas totalmente conectadas recebem as saídas das camadas anteriores e suas saídas são N neurônios, com N sendo a quantidade de classes do seu modelo para realizar a tarefa de classificação.

Após a conceituação das características de uma CNN, deu-se início a abordagem das redes neurais residuais.

## Redes Residuais

De acordo com <sup>[[16]](#ref16)</sup>, a intuição por trás da utilização de uma rede neural profunda é que as múltiplas camadas ocultas proporcionam uma vantagem conveniente em aprender a resolver problemas complexos de reconhecimento de padrões. No entanto, à medida que múltiplas camadas ocultas são adicionadas às redes neurais, o seu desempenho pode saturar e eventualmente degradar.

Este fenômeno é conhecido como problema de Vanishing Gradient (gradiente de fuga). Este problema dificulta o aprendizado e o ajuste dos parâmetros das camadas anteriores da rede, pois o processo de determinação do gradiente e envio de volta para a próxima camada ocultada ocorre até que a camada de entrada seja alcançada. Com o gradiente tornando-se menor à medida que atinge as camadas próximas à extremidade de entrada do modelo, os pesos e vieses destas camadas serão atualizados muito vagarosamente ou permanecerão os mesmos. Com isso, o treinamento do modelo não convergirá e a precisão começará degradar lentamente<sup>[[17]](#ref17)</sup>.

Para <sup>[[18]](#ref18)</sup>, existem vários métodos que ajudam a superar do gradiente de fuga, como Hierarquia de vários níveis, memória de longo prazo e redes neurais residuais.

As redes neurais residuais não foram introduzidas para resolver o problema do gradiente de fuga, mas possuem uma característica que as diferenciam das outras redes neurais – as conexões residuais. Através destas conexões, uma técnica chamada de “pular conexões” é utilizada para transmitir informações das camadas anteriores do modelo para camadas posteriores, conforme ilustra a FIGURA 9<sup>[[19]](#ref19)</sup> a seguir. A possibilidade de saltar conexões trás o benefício de pular as camadas da rede que estão prejudicando o desempenho do modelo. 

FIGURA 9 - TIPOS DE BLOCOS RESIDUAIS

![TIPOS DE BLOCOS RESIDUAIS](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Tipos%20de%20blocos%20residuais.png)

A FIGURA 9 exibe os tipos de conexões residuais. O esquema esquerdo retrata o funcionamento do bloco Identidade, onde o mesmo transpõe diretamente o resíduo à saída, enquanto o esquema direito retrata o bloco Convolucional responsável por realizar uma convolução seguida de Normalização em lote no resíduo antes de adicioná-lo à saída.

Concluída a revisão teórica das redes neurais artificiais, segue-se para a teoria estatística utilizada neste trabalho.

## Capabilidade de processo

De acordo com <sup>[[20]](#ref20)</sup>, a análise da Capabilidade de Processo é um procedimento para avaliar a condição de um processo em atender às especificações de determinada característica. Afirma ainda que esta análise visa determinar o comportamento do processo, de modo que as tolerâncias de cada projeto possam ser satisfeitas com os recursos disponíveis, ou então, na especificação de características de novos equipamentos produtivos ou na comparação de processos com diferentes equipamentos.

Em termos matemáticos, a análise da Capabilidade de Processo é desenvolvida mediante a aplicação de técnicas estatísticas que permitem determinar o modelo probabilístico da saída do processo, sua dispersão e localização, tendo como referência os limites de tolerância especificados em projeto. Com base neste modelo, é possível realizar inferências que descrevam adequadamente o seu comportamento<sup>[[20]](#ref20)</sup>.

A capabilidade pode ser especificada por meio de índices que quantificam o nível de desempenho do processo em atender as especificações de projeto. Neste trabalho, empregou-se o Índice de Capacidade Potencial – Cp, definido como uma medida de capacidade que não considera a localização do processo no campo de tolerância. É determinado pelo quociente entre a dimensão  da faixa de tolerância especificada e a variação do natural do processo, definida pela amplitude de seis desvios-padrão do processo, como denota a Equação 16 a seguir.

O emprego da capabilidade neste projeto tem como objetivo atender a demanda do controle estatístico de processo na indústria. 



















***

# Referências
<div>
     <a name="ref1">[1]</a>: SILVA, J. M. N. Redes Neurais Artificiais: Rede Hopfield e Redes Estocásticas. Niterói. 2003.
</div>
<div>
     <a name="ref2">[2]</a>: FURTADO, M. I. V. Redes Neurais Artificiais: Uma abordagem para sala de aula. [S.l.]. 2019.
</div>
<div>
     <a name="ref3">[3]</a>: BRAGA, A.; CARVALHO, A.; LUDERMIR, T. Redes Neurais Artificiais: Teoria e Aplicações. Rio de Janeiro: Livros Técnicos e Científicos Editora S.A., 2000.
</div>
<div>
     <a name="ref4">[4]</a>: BARRETO, J. M. Introdução às Redes Neurais Artificiais. Florianópolis. 2002.
</div>
<div>
     <a name="ref5">[5]</a>: ANOCHI, J. A. Modelos baseados em Redes Neurais para o estudo de padrões climáticos saxonais a partir de dados tratados com a teoria dos conjuntos aproximativos. São José dos Campos. 2010.
</div>
<div>
     <a name="ref6">[6]</a>: FALQUETO, D. Rede Neural artificial para reconhecimento de tabela de horários de arme/desarme no sistema sigma. São José. 2007.
</div>
<div>
     <a name="ref7">[7]</a>: FERNEDA, E. Redes Neurais e sua aplicação em sistemas de recuperação de informação. Ribeirão Preto. 2006.
</div>
<div>
     <a name="ref8">[8]</a>: GUALDA, I. P. Aplicação de Redes Neurais Artificiais na Ciência e Tecnologia de alimentos: Estudo de casos. Londrina. 2008.
</div>
<div>
     <a name="ref9">[9]</a>: MINUSSI, C. R. Redes Neurais: Introdução e principais conceitos. Ilha Solteira. 2008.
</div>
<div>
     <a name="ref10">[10]</a>: OLIVEIRA, L. G. D. S. Utilização de Rede Neural para predição de proteínas de bactérias secretadas por vias não clássicas. Universidade Federal de Uberlândia. Uberlândia, p. 84. 2020.
</div>
<div>
     <a name="ref11">[11]</a>: HAYKIN, S. Redes Neurais: Princípios e prática. São Paulo: Bookman, 2000.
</div>
<div>
     <a name="ref12">[12]</a>: RICHARD O. DUDA, P. E. H. D. G. S. Patter Classification. 2ª. ed. [S.l.]: Wiley, 2001.
</div>
<div>
     <a name="ref13">[13]</a>: VALDATI, A. D. B. Inteligência Artificial - IA. Curitiba: Contentus, 2020.
</div>
<div>
     <a name="ref14">[14]</a>: BESSE, P. Neural Networks and Introduction to Deep Learning. [S.l.]. 2017.
</div>
<div>
     <a name="ref15">[15]</a>: BOESCH, G. Deep Neural Network: Os 3 Tipos Populares (MLP, CNN e RNN). viso.ai. Disponivel em: <https://viso.ai/deep-learning/deep-neural-network-three-popular-types/>.
</div>
<div>
     <a name="ref16">[16]</a>: EAM, G. L. Introdução à Resnet ou Rede Residual. Great Learning, 2020. Disponivel em: <https://www.mygreatlearning.com/blog/resnet/>. Acesso em: 22 maio 2022.
</div>
<div>
     <a name="ref17">[17]</a>: CAPÍTULO 33 – Por que as Redes Neurais Profundas São Difíceis de Treinar. Deep Learning Book. Disponivel em: <https://www.deeplearningbook.com.br/por-que-as-redes-neurais-profundas-sao-dificeis-de-treinar/>. Acesso em: 22 maio 2022.
</div>
<div>
     <a name="ref18">[18]</a>: VERMA, Y. Resolvendo o problema do gradiente que desaparece: um guia para iniciantes. Analytics India Magazine, 2021. Disponivel em: <https://analyticsindiamag.com/addressing-the-vanishing-gradient-problem-a-guide-for-beginners/>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref19">[19]</a>: RESIDUAL Networks (ResNet). Dive into Deep Learning. Disponivel em: <https://d2l.ai/chapter_convolutional-modern/resnet.html>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref20">[20]</a>: BAYEUX, C. Análise da capabilidade de processos. Centro de qualidade, segurança e produtividade, abr. 2001. Disponivel em: <https://www.qsp.org.br/biblioteca/pdf/analise.pdf>.
</div>
