O sistema de visão computacional implementado neste projeto teve por objetivo utilizar técnicas de inteligência artificial, em especial aprendizado profundo, para construir um modelo de aprendizagem de máquina capaz de realizar a tarefa de classificação de imagem multiclasse. 

# Arquitetura utilizada

O sistema em questão utiliza a CNN ResNetV2 50, uma arquitetura de Redes Neurais Profunda comumente empregada em visão computacional. Esta arquitetura pode receber a imagem de entrada com os valores de altura e largura como sendo múltiplos de 32, assim como a largura do canal deve ser múltiplo de 3.
Como ilustra a FIGURA 1<sup>[[1]](#ref1)</sup>, inicialmente a arquitetura executa uma convolução usando 64 filtros com o tamanho de 7x7. O resultado desta operação é resumido através do método de sumarização Max Pooling (agrupamento máximo) com somente um filtro de tamanho 3x3, no qual apenas o maior valor do mapa de recursos é passado para a saída. Nas duas operações, o tamanho de passo utilizado é 2.

FIGURA 1 - OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO

![OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/OPERA%C3%87%C3%95ES%20INICIAIS%20DE%20CONVOLU%C3%87%C3%83O%20E%20SUMARIZA%C3%87%C3%83O.png)

Seguidamente, inicia-se o estágio 1 da rede. A primeira, segunda e terceira camada possuem, respectivamente, 64 filtros com o tamanho 1x1, 64 filtros com o tamanho 3x3 e 256 filtros com o tamanho 1x1. Todas essas camadas são repetidas três vezes, totalizando 9 camadas, conforme ilustra a FIGURA 2<sup>[[1]](#ref1)</sup> a seguir.

FIGURA 2 - ESTÁGIO 1

![ESTÁGIO 1](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%201.png)

No estágio 2 da rede, a primeira, segunda e terceira camada possuem, respectivamente, 128 filtros com o tamanho 1x1, 128 filtros com o tamanho 3x3 e 512 filtros com o tamanho 1x1. 

Com exceção da primeira camada que realiza a operação de convolução com passo 2 no bloco residual, todas essas camadas são repetidas quatro vezes, totalizando 12 camadas, conforme ilustra a FIGURA 3<sup>[[1]](#ref1)</sup> a seguir.

FIGURA 3 - ESTÁGIO 2

![ESTÁGIO 2](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%202.png)

No estágio 3 seguinte, a primeira, segunda e terceira camada possuem, respectivamente, 256 filtros com o tamanho 1x1, 256 filtros com o tamanho 3x3 e 1024 filtros com o tamanho 1x1. 

Neste estágio também ocorre da primeira camada realizar a operação de convolução com passo 2 no bloco residual. Com exceção desta, todas essas camadas são repetidas seis vezes, totalizando 18 camadas, conforme ilustra a FIGURA 4<sup>[[1]](#ref1)</sup> a seguir.

FIGURA 4 - ESTÁGIO 3

![ESTÁGIO 3](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%203.png)

Em seu último estágio, o estágio 4, assim como nos estágios anteriores, as camadas estão agrupadas em trios. Esta característica está presente em todos os estágios devido à forma como as conexões residuais estão conectadas. A primeira, segunda e terceira camada possuem, respectivamente, 512 filtros com o tamanho 1x1, 512 filtros com o tamanho 3x3 e 2048 filtros com o tamanho 1x1. 

Da mesma forma que no estágio 2 e 3, a primeira camada deste último estágio realiza a operação de convolução com passo 2 no bloco residual. Com exceção desta, todas essas camadas são repetidas três vezes, totalizando 9 camadas, conforme ilustra a FIGURA 5<sup>[[1]](#ref1)</sup> a seguir.

FIGURA 5 - ESTÁGIO 4

![ESTÁGIO 4](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%204.png)

Por fim, o resultado da operação anterior é resumido através do método de sumarização Average Pooling (agrupamento médio), no qual o valor médio do mapa de recursos é passado para a camada final totalmente conectada contendo 1000 neurônios, como ilustra a FIGURA 6<sup>[[1]](#ref1)</sup> a seguir.

FIGURA 6 - OPERAÇÃO FINAL DE SUMARIZAÇÃO E CAMADAS TOTALMENTE CONECTADAS

![OPERAÇÃO FINAL DE SUMARIZAÇÃO E CAMADAS TOTALMENTE CONECTADAS](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/OPERA%C3%87%C3%83O%20FINAL%20DE%20SUMARIZA%C3%87%C3%83O%20E%20CAMADAS%20TOTALMENTE%20CONECTADAS.png)

# Algoritmo de treinamento

Para treinar esta arquitetura, o sistema de visão utiliza a linguagem C# juntamente com a biblioteca de aprendizado de máquina de código aberto e multiplataforma ML.NET. Esta biblioteca utiliza o aprendizado de transferência para criar e treinar nativamente um modelo TensorFlow<sup>[[3]](#ref3)</sup> da API ML.NET personalizado, sendo um objeto que contém transformações a serem executadas em seus dados de entrada para chegar ao resultado previsto.

Cada operação de aprendizado de máquina utiliza um contexto, o qual possui catálogos responsáveis por carregar e salvar dados, realizar transformações, definir treinadores e componentes de operação de modelo. 

Para treinar um modelo de aprendizagem de máquina, é necessário um pipeline de treinamento do modelo, conforme ilustra a FIGURA 7. Esse processo ocorre em 6 estágios. 

FIGURA 7 - PIPELINE DE TREINAMENTO DO MODELO

![PIPELINE DE TREINAMENTO DO MODELO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/PIPELINE%20DE%20TREINAMENTO%20DO%20MODELO.png)

No estágio 1) as imagens pré-classificadas são carregadas na memória, 1.1) embaralhadas para que o conjunto de dados de imagens seja melhor balanceado antes de ser dividido entre os conjuntos de dados de treinamento/teste, 1.2) os pixels são extraídos em um vetor numérico. A execução dos três primeiros estágios é necessária pois os dados de imagens precisam ser processados antes de ser usados para encontrar os parâmetros de seu modelo. 

Em seguida, no estágio 2) é realizado um mapeamento valor-chave sobre os dados de treinamento. Onde é possível mapear rótulos de string em valores inteiros exclusivos para o treinamento. 

No estágio 3) o conjunto de dados de imagens é dividido em dois: um para treinamento e outro para testar/validar a qualidade do modelo.

No estágio 4) é definido o algoritmo de treinamento do modelo de aprendizagem de máquina _ImageClassificationTrainer_<sup>[[4]](#ref4)</sup>, que é baseado em um aprendizado de transferência do TensorFlow nativo de uma arquitetura padrão DNN. Este algoritmo possui hiperparâmetros avançados opcionais, os quais são definidos no estágio 4.1, tais como a quantidade de épocas, taxa de aprendizagem, dentre outros hiperparâmetros típicos de treinamento.

No estágio 5) após os objetos terem sidos definidos, os dados de treinamento de entrada podem ser usados para estimar os parâmetros do modelo. O treinamento do modelo consiste em um processo de execução do algoritmo escolhido em dados de treinamento.

No estágio 6) a fim de avaliar a precisão do modelo, são adicionados dados de teste ao contexto de aprendizagem de máquina e após a realização da previsão, os valores previstos são comparados com o conjunto de dados de teste, retornando as métricas de desempenho do modelo. 

Caso haja a necessidade de realizar um novo treinamento, existe a possiblidade de realizar tal operação, iniciando-se uma nova rotina de pipeline para estimar os novos parâmetros do modelo.

# Workspace

O sistema em questão utiliza o conceito de workspace (área de trabalho) para cada aplicação. Dessa forma, o sistema poderá ter várias aplicações, cada uma com seu workspace operando de forma separada uma das outras, com seus respectivos conjuntos de ferramentas e bancos de dados de imagens necessários para resolver a aplicação.

Um workspace é o contêiner básico que contém todas as informações relevantes sobre uma aplicação de classificação de imagens multiclasse específico. Mais concretamente, isso inclui todos os componentes exibidos na a seguir.

FIGURA 8 - WORKSPACE

![WORKSPACE](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/%C3%81REA%20DE%20TRABALHO.png)

Uma aplicação de classificação é definida em torno de um conjunto de imagens, tanto na parametrização e treinamento da rede neural, como também no ambiente de operação. 

Pelo fato de as técnicas de aprendizado profundo serem baseadas em aprendizado, se faz necessário um banco de dados de imagens para a aplicação. Estas imagens estão dispostas especificamente nos diretórios aprendizagem de treino e teste, como também nos diretórios de resultados.

Durante a tarefa de classificação, as imagens são processadas pelo sistema com base nas parametrizações da aplicação e os resultados da tarefa são encaminhados para o diretório de resultados. Se o resultado da conclusão da tarefa estiver dentro dos requisitos da aplicação, uma marcação em forma de sobreposição com os resultados da classificação será adicionada na imagem. Caso o resultado esteja fora dos requisitos da aplicação, a imagem será encaminhada para o diretório de imagens com erros da aplicação.  Os resultados de teste de uma aplicação podem ser exportados através de um relatório de estatístico de capabilidade, situados em um diretório específico para essa finalidade.

# Interfaces gráficas

O sistema em questão fornece acesso às técnicas de aprendizado profundo por meio das interfaces gráficas que simplificam o processo de implementação de aplicações no contexto de aprendizagem de máquina.

## Interface gráfica de treino e configurações

A interface gráfica de treinamento oferece a possibilidade de coletar, pré-classificar e inspecionar imagens, assim como treinar a rede neural com alguma das implementações de algoritmos de treinamento: _Treinamento Contínuo_ e _Treinamento Clássico_, conforme ilustra a FIGURA 9.

FIGURA 9 - INTERFACE GRÁFICA DE TREINO

![INTERFACE GRÁFICA DE TREINO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20TREINO.png)

O QUADRO 1 a seguir exibe a descrição dos controles da interface gráfica de treino ilustrada na FIGURA 9.

| **Número**   | **Controle**                          | **Descrição**
| ------------ | -------------------------------------- | -------------------------------------- 
| 1            | Área de exibição das imagens da classe | O espaço onde as imagens da classe são exibidas. Tem-se o agrupamento das imagens treinadas e não treinadas, junto a data e hora de modificação das mesmas. Contém a opção de duplo clique com o botão esquerdo para inspecionar a imagem. |
| 2            | Classes e ações                        | Fornece acesso às classes da aplicação, permitindo a inserção e remoção destas de acordo com os requisitos da aplicação. Contém o menu de clique com o botão direito sob cada classe para edição, assim como a opção de abrir o diretório da classe localizado na área de trabalho da aplicação. |
| 3            | Informações do modelo treinado         | Exibe a data do último treinamento da rede neural, junto a quantidade de imagens treinadas e pendentes. |
| 4            | Treinamento                            | Exibe os botões para iniciar um treinamento com as implementações de algoritmo existentes. |
| 5            | Controle de ações                      | Fornece acesso à possibilidade de alterar a área de trabalho do projeto em execução. Contém a opção de exportar um relatório de capabilidade, que fornece estatísticas gerais e por cada classe da aplicação. O acesso às informações do software se encontra neste controle, bem como a possibilidade de alterar o idioma da aplicação. As configurações do classificador também podem ser alteradas. |

Para realizar as configurações da aplicação, o sistema implementa uma interface que expõe as configurações de identificação da aplicação, assim como as parametrizações do classificador, como ilustra a  FIGURA 10, FIGURA 11 e FIGURA 12.

FIGURA 9 - CONFIGURAÇÕES DE IDENTIFICAÇÃO

![CONFIGURAÇÕES DE IDENTIFICAÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/CONFIGURA%C3%87%C3%95ES%20DE%20IDENTIFICA%C3%87%C3%83O.png)

As configurações de identificação servem para atribuir parâmetros de identificação específicos à aplicação. Esses parâmetros são utilizados na exportação de relatórios de capabilidade, e servem como um mecanismo de descrição da aplicação. Através disso, é possível estabelecer critérios de identificação sobre a perspectiva de avaliação do decorrer de desenvolvimento da aplicação.

FIGURA 10 - CONFIGURAÇÕES DO CLASSIFICADOR

![CONFIGURAÇÕES DO CLASSIFICADOR](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/CONFIGURA%C3%87%C3%95ES%20DO%20CLASSIFICADOR.png)

As configurações do classificador dizem respeito aos hyper-parâmetros inerentes ao processo de treinamento da rede neural e também à parâmetros de avaliação durante a rotina de testes do modelo treinado. Diferentemente dos parâmetros da rede neural, os hyper-parâmetros não são naturalmente aprendidos durante o treinamento e, portanto, devem ser configurados manualmente.

FIGURA 11 - CONFIGURAÇÕES DAS FERRAMENTA DE GEOMETRIA

![CONFIGURAÇÕES DAS FERRAMENTA DE GEOMETRIA](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/CONFIGURA%C3%87%C3%95ES%20DAS%20FERRAMENTA%20DE%20GEOMETRIA.png)

As configurações das ferramentas de geometria incluem a capacidade de delimitar regiões de interesse e aplicar máscaras nas imagens utilizadas pela aplicação. A delimitação manual da região de interesse nos conjuntos de imagens de treino e teste garante a utilização de uma menor quantidade de pixels, na premissa de que haja um ganho de desempenho no processo de análise feita pelo classificador, pois consiste em recortar a imagem deixando somente características inerentes à classe, excluindo informações irrelevantes do ponto de vista do classificador. 

Quando uma máscara é aplicada à uma imagem, os valores dos pixels da imagem na região de amostragem são sobrepostos com os valores dos pixels da máscara. Dessa forma, qualquer informação de imagem disposta na região de amostragem terá o seu valor redefinido de tal forma que seu novo valor não influenciará as tomadas de decisões do classificador.

A FIGURA 12 ilustra uma possível configuração de ferramentas de geometria onde é delimitado uma região de interesse circular destacada na cor vermelha em torno do anel, junto a aplicação de uma máscara no interior do anel.

Essas ferramentas de geometria serão aplicadas a todo o conjunto de imagens, com base nas coordenadas da amostragem definida. Portanto, é necessário que todo o conjunto de imagens seja padronizado, ou seja, tenham as mesmas características nas mesmas coordenadas.

## Interface gráfica de teste

A interface gráfica de teste consiste em realizar uma rotina de testes com as amostras de imagens da aplicação. Ao iniciar esta rotina, o classificador realiza a tarefa de classificação para cada amostra de imagem junto a avaliação do resultado da tarefa mediante o parâmetro de limite de pontuação mínima exigida pela aplicação. Caso a tarefa não seja bem sucedida, a amostra de imagem é encaminhada ao diretório de erros da aplicação, onde poderá ser classificada manualmente e adicionada à coleção de imagens de treinamento.

A FIGURA 13 exibe o resultado da rotina de teste de um modelo treinado em uma aplicação.

FIGURA 13 - INTERFACE GRÁFICA DE TESTE

![INTERFACE GRÁFICA DE TESTE](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20TESTE.png)

Conforme ilustra a FIGURA 13, a interface em questão expõe os resultados da rotina de teste através de uma listagem contendo todas as tarefas de classificação realizadas. Cada item da lista representa a tarefa de classificação de uma amostra de imagem da aplicação, contendo o nome da amostra de imagem, sua pré-classificação e classe predita, junto a sua pontuação e tempo decorrido na tarefa em milissegundos.

A interface dispõe de uma caixa de seleção para filtrar as amostras de imagens e exibir somente as amostras com tarefas de classificações incorretas, conforme ilustra a FIGURA 14 a seguir.

FIGURA 14 - INTERFACE GRÁFICA DE TESTE COM FILTRO DE SELEÇÃO

![INTERFACE GRÁFICA DE TESTE COM FILTRO DE SELEÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20TESTE%20COM%20FILTRO%20DE%20SELE%C3%87%C3%83O.png)

Em geral, o objetivo da interface gráfica de teste é ter a possibilidade de testar o modelo treinado com as amostras de imagens do diretório de teste da aplicação, e encaminhar as amostras de imagens que tiveram sua tarefa de classificação mal sucedida para o diretório de erros da aplicação.

## Interface gráfica de erros

A interface gráfica de erros é utilizada para aprimorar o desempenho do modelo treinado. Ela consiste em visualizar as amostras de imagens do diretório de erros da aplicação e oferecer a possibilidade de o usuário realizar feedbacks de classificação manual sob estas amostras de imagens, conforme ilustra a FIGURA 15 seguir.

FIGURA 15 - INTERFACE GRÁFICA DE ERRO

![INTERFACE GRÁFICA DE ERRO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20ERRO.png)

Através do mecanismo de classificação manual da imagem, tem-se a possibilidade de encaminhar a imagem em questão para o diretório de treinamento da classe escolhida. Desta forma, o desempenho da rede neural será aprimorado em treinamentos subsequentes. Este feito parte da premissa de que esta grandeza é favorecida à medida que se aumenta o tamanho das amostras de imagens de treinamento da classe.

## Interface gráfica de operação

A interface gráfica de operação consiste em realizar tarefas de classificação de amostras de imagens avulsas utilizando o modelo treinado, conforme ilustra a FIGURA 16 O objetivo desta interface é simular um ambiente de operação onde é possível realizar tais tarefas com amostras de imagens nunca utilizadas no processo de aprendizagem dos parâmetros do modelo.

FIGURA 16 - INTERFACE GRÁFICA DE OPERAÇÃO

![INTERFACE GRÁFICA DE OPERAÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20OPERA%C3%87%C3%83O.png)

Esta interface também implementa o aprimoramento de desempenho do modelo através de feedbacks de classificação manual sob as amostras de imagens.

## Interface gráfica de registros

A interface gráfica de registros expõe as atividades realizadas pelo sistema. Durante a execução de atividades como treinamento e teste da rede neural, o sistema registra o progresso de execução destas atividades, suas métricas de desempenho, dentre outras informações relevantes, conforme ilustra a FIGURA 17 a seguir.

FIGURA 17 - INTERFACE GRÁFICA DE REGISTROS

![INTERFACE GRÁFICA DE REGISTROS](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/INTERFACE%20GR%C3%81FICA%20DE%20REGISTROS.png)

O objetivo desta interface é oferece a possibilidade de acompanhamento das atividades realizadas pelo sistema. Por meio disto, pode-se capacitar o usuário com o conhecimento prévio de informações inerentes à atividade em execução.

# Avaliação do sistema proposto

Depois de ter finalizado o processo de construção do modelo de aprendizagem de máquina, iniciou-se a rotina de testes a fim de avaliar o desempenho do classificador. Esta rotina consiste em realizar predições sobre o conjunto de imagens e comparar as classes preditas com a classe verdadeira conhecida., assim como a verificação se as pontuações atenderam o limite inferior de especificação (LSL). Estes resultados são utilizados como base de cálculo na comparação e avaliação do sistema proposto por meio de técnicas estatísticas e índice de capabilidade como descrito a seguir.

## Modelo probabilístico do processo

Ao realizar a tarefa de classificação de uma imagem qualquer, o modelo treinado retornará as probabilidades de a imagem pertencer a cada classe. O sistema em questão considera a classe predita como sendo a classe que contiver a maior probabilidade dentre as probabilidades retornadas pelo modelo. 

No que diz respeito ao modelo probabilístico do sistema implementado neste trabalho, uma amostra é considerada o conjunto de classificações extraídas de uma rotina de teste aleatória. Cada classificação de uma amostra é considerada como sendo o elemento amostral, e deste é extraído características importantes inerentes ao processo, como a classe predita e sua probabilidade. A variável aleatória por sua vez, é definida como sendo a característica observada no elemento amostral, neste caso a probabilidade.

Tendo em vista o conjunto de valores possíveis definidos no intervalo de [0, 1] de uma variável aleatória qualquer, definiu-se a distribuição beta para modelar a incerteza sobre a probabilidade de ocorrência de classificações com probabilidades inferiores ao limite estabelecido pelos requisitos do projeto.

A função densidade de probabilidade da distribuição beta em que o limite inferior e superior são 0 e 1, respectivamente, é definida na Equação 1 a seguir<sup>[[5]](#ref5)</sup>.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(x)=\frac{x^{v-1}(1-x)^{w-1}}{B(v,w)} \ \ \ \ \ \ \ \ (1)" /> 
</div>
<br>

Na função acima, _B(v,w)_ é a função beta com parâmetros de forma _v_ e _w_ definida como na Equação 2 a seguir<sup>[[5]](#ref5)</sup>.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?B(v,w)=\int_{0}^{1}u^{v-1}(1-u)^{w-1}du \ \ \ \ \ \ \ \ (2)" /> 
</div>
<br>

A função beta incompleta, uma generalização da função beta, é a função de distribuição cumulativa definida como na Equação 3 a seguir<sup>[[6]](#ref6)</sup>.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?B(v,w)=\int_{0}^{x}u^{v-1}(1-u)^{w-1}du \ \ \ \ \ \ \ \ (3)" /> 
</div>
<br>

Os parâmetros de forma v e w podem ser estimados pelo método de máxima verossimilhança ou através do método dos momentos. De acordo com <sup>[[5]](#ref5)</sup>, as equações de máxima verossimilhança para a distribuição beta não têm solução fechada. 

Utilizou-se o método dos momentos para estimar os parâmetros _v_ e _w_, como descrito na Equação 4 e 5 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?v=\bar{x}(\frac{\bar{x}(1-\bar{x})}{s^{2}}-1) \ \ \ \ \ \ \ \ (4)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?w=(1-\bar{x})(\frac{\bar{x}(1-\bar{x})}{s^{2}}-1) \ \ \ \ \ \ \ \ (5)" /> 
</div>
<br>

De acordo com <sup>[[5]](#ref5)</sup>, a função de distribuição cumulativa é a probabilidade de que a variável aleatória obtenha um valor menor ou igual a _x_, como define a Equação 6 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(x)=Pr[X\leq x]=\alpha  \ \ \ \ \ \ \ \ (6)" /> 
</div>
<br>

Desta forma, assumindo as variáveis aleatórias como sendo as probabilidades das classificações obtidas de uma rotina de teste aleatória, e x como sendo o limite de probabilidade mínima estabelecida pelo projeto, utilizou-se a função de distribuição cumulativa para calcular a probabilidade de ocorrência de classificações com probabilidades inferiores a _x_.

## Índice de capabilidade de processo CP

De acordo com <sup>[[7]](#ref7)</sup>, índices de capabilidade projetados para processos normais fornecem resultados errôneos para processo não normais. Sobre estas circunstâncias, inúmeros métodos foram propostos para estimar estes índices. Este trabalho utiliza a estimação do índice de capabilidade potencial CP proposta por <sup>[[7]](#ref7)</sup> para processos não normais, como define a Equação 7 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?CP=\frac{USL-LSL}{Up-Lp} \ \ \ \ \ \ \ \ (7)" /> 
</div>
<br>

Onde:
* _Cp_ é a capabilidade potencial do processo;
* _USL_ é o limite superior de tolerância;
* _LSL_ é o limite inferior de tolerância;
* _Up_ é o percentil 99,865;
* _Lp_ é o percentil 0,135;

Os valores mínimos para a capacidade de um processo são relativos às características inerentes ao processo. Para <sup>[[8]](#ref8)</sup>, diversos critérios de avaliação podem ser adotados, sendo os valores mínimos recomendados ilustrado na FIGURA 18 a seguir.

FIGURA 18 - VALORES MÍNIMOS RECOMENDADOS PARA CP<sup>[[8]](#ref8)</sup>
![VALORES MÍNIMOS RECOMENDADOS PARA CP](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/VALORES%20M%C3%8DNIMOS%20RECOMENDADOS%20CP.png)

## Estatística Kappa

De acordo com  <sup>[[9]](#ref9)</sup>, a análise Kappa é uma técnica multivariada discreta utilizada na avaliação da acurácia para determinar estatisticamente se uma matriz de confusão é significativamente diferente de outra. O resultado desta avaliação é uma estatística de concordância ou precisão. Esta medida de concordância é fundamentada na diferença entre a concordância real na matriz de confusão (concordância entre os dados da classificação e os dados de referência) e a concordância aleatória representada pelos totais marginais. 

A definição do índice Kappa é descrita na Equação 8 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Kappa=\frac{n\sum_{i=1}^{k}n_{ii}-\sum_{i=1}^{k}n_{i+}n_{+i}}{n^{2}-\sum_{i=1}^{k}n_{i+}n_{+i}} \ \ \ \ \ \ \ \ (8)" /> 
</div>
<br>

Onde:
* _k_ é o número de linhas da matriz de confusão;
* _n_ é o número total de observações;
* n<sub>ii</sub> é o valor observado na linha _i_ e coluna _i_;
* n<sub>i+</sub> são os totais marginais da linha _i_;
* n<sub>+i</sub> são os totais marginais da coluna _i_;

A classificação do nível de precisão do índice Kappa é descrito por <sup>[[10]](#ref10)</sup>, onde caracterizam as faixas possíveis para a estatística Kappa em três segmentos dependendo da concordância entre as previsões do modelo e os valores de referência: 1) Forte concordância para um valor maior que 0,80; 2) Concordância moderada para um valor entre 0,40 e 0,80 e 3) Baixa concordância para um valor abaixo de 0,40.

Para  <sup>[[9]](#ref9)</sup>, o fato de a estatística Kappa ser normalmente distribuída, torna-se possível calcular os intervalos de confiança em torno do valor da estatística. Isso ocorre através da variância aproximada da amostra, assim como a realização do teste de significância para esta estatística, como descrito na Equação 8 e 13 respectivamente.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?var(K)=\frac{1}{n}\{\frac{\theta_{1}(1-\theta_{1})}{(1-\theta_{2})^{2}}\frac{2(1-\theta_{1})(2\theta_{1}\theta_{2}-\theta_{3})}{(1-\theta_{2})^{3}}\frac{(1-\theta_{1})^{2}(\theta_{4}-4\theta_{2}^{2})}{(1-\theta_{2})^{4}}\} \ \ \ \ \ \ \ \ (8)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\theta_{1}=\frac{1}{n}\sum_{i=1}^{k}n_{ii} \ \ \ \ \ \ \ \ (9)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\theta_{2}=\frac{1}{n^2}\sum_{i=1}^{k}n_{i+}n_{+i} \ \ \ \ \ \ \ \ (10)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\theta_{3}=\frac{1}{n^2}\sum_{i=1}^{k}n_{ii}(n_{i+}+n_{+i}) \ \ \ \ \ \ \ \ (11)" /> 
</div>
<br>

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?\theta_{4}=\frac{1}{n^3}\sum_{i=1}^{k}\sum_{j=1}^{k}n_{ij}(n_{j+}+n_{+i})^2 \ \ \ \ \ \ \ \ (12)" /> 
</div>
<br>

O teste de significância Z determina se a concordância entre os dados da classificação e os dados de referência é significativamente melhor do que uma classificação aleatória.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Z=\frac{K}{\sqrt{var(K)}} \ \ \ \ \ \ \ \ (13)" /> 
</div>
<br>

Dado a hipótese nula H0:K = 0 em que a concordância entre os dados da classificação e os dados de referência é igual a uma classificação aleatória. A alternativa H1:K ≠ 0 em que a concordância entre os dados da classificação e os dados de referência é significativamente melhor do que uma classificação aleatória, H0 é rejeitado se Z >= Z<sub>α</sub>, onde Z<sub>α</sub> é o nível de confiança do teste Z. 

Utilizando um nível de confiança de 95%, o valor crítico seria 1,96. Portanto, se o valor absoluto do teste de significância Z for maior que 1,96, conclui-se que o resultado da estatística Kappa é significativo e melhor do que uma classificação aleatória <sup>[[9]](#ref9)</sup>.

Para avaliar se dois valores Kappa independentes e, portanto, duas matrizes de confusão, são significativamente diferentes, utiliza-se a Equação 14 a seguir.

<br>
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Z=\frac{|K_{1}-K_{2}|}{\sqrt{var(K_{1})}+\sqrt{var(K_{2})}} \ \ \ \ \ \ \ \ (14)" /> 
</div>
<br>

Dado a hipótese nula H0:(K1 – K2) = 0 em que os dois avaliadores são iguais, e a alternativa H1:(K1 – K2) ≠ 0 em que os dois avaliadores são significativamente diferentes, H0 é rejeitado se Z >= Z<sub>α</sub>, onde Z<sub>α</sub> é o nível de confiança do teste Z. 







***

# Referências
<div>
     <a name="ref1">[1]</a>: SACHAN, A. Guia detalhado para entender e implementar ResNets. CV-Tricks.com. Disponivel em: <https://cv-tricks.com/keras/understand-implement-resnets/>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref2">[2]</a>: FURTADO, M. I. V. Redes Neurais Artificiais: Uma abordagem para sala de aula. [S.l.]. 2019.
</div>
<div>
     <a name="ref3">[3]</a>: Disponível em 
     <a href="https://www.tensorflow.org/hub/tutorials/image_classification">TensorFlow</a>
</div>
<div>
     <a name="ref4">[4]</a>: Disponível em 
     <a href="https://docs.microsoft.com/en-us/dotnet/api/microsoft.ml.visioncatalog.imageclassification?view=ml-dotnet">ImageClassificationTrainer</a>
</div>
<div>
     <a name="ref5">[5]</a>: CATHERINE FORBES, M. E. N. H. B. P. Statistical Distributions. 4ª. ed. [S.l.]: WILEY, 2010.
</div>
<div>
     <a name="ref6">[6]</a>: ARJUR K. GUPTA, S. N. Handbook of beta distribution and its applications. 1ª. ed. [S.l.]: CRC Press.
</div>
<div>
     <a name="ref7">[7]</a>: SAFDAR, D. S. et al. Process Capability Indices under Non-Normality Conditions using Johnson Systems. International Journal of Advanced Computer Science and Applications, Nottingham, 2019. 292-294.
</div>
<div>
     <a name="ref8">[8]</a>: MONTGOMERY, D. C. Introdução ao controle estatístico da qualidade. 7ª. ed. [S.l.]: LTC.
</div>
<div>
     <a name="ref9">[9]</a>: CONGALTON, R. G. Assessing the Accuracy of Remotely Sensed Data. [S.l.]: CRC Press.
</div>
<div>
     <a name="ref10">[10]</a>: J. RICHARD LANDIS, G. G. K. The Measurement of Observer Agreement for Categorical Data. International Biometric Society, 02 jun. 2020. 159-174.
</div>