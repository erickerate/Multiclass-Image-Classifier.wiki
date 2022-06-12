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





















***

# Referências
<div>
     <a name="ref1">[1]</a>: SACHAN, A. Guia detalhado para entender e implementar ResNets. CV-Tricks.com. Disponivel em: <https://cv-tricks.com/keras/understand-implement-resnets/>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref2">[2]</a>: FURTADO, M. I. V. Redes Neurais Artificiais: Uma abordagem para sala de aula. [S.l.]. 2019.
</div>
<div>
     <a name="ref3">[3]</a>: Biblioteca de código aberto para aprendizagem de máquina, disponível em [TensorFlow](tensorflow.org/hub/tutorials/image_classification)
</div>
<div>
     <a name="ref4">[4]</a>: Disponível em <docs.microsoft.com/en-us/dotnet/api/microsoft.ml.visioncatalog.imageclassification?view=ml-dotnet>
</div>
<div>
     <a name="ref5">[5]</a>: [[docs.microsoft.com/en-us/dotnet/api/microsoft.ml.visioncatalog.imageclassification?view=ml-dotnet|WikiPage]]
</div>

My favorite search engine is [Duck Duck Go](https://duckduckgo.com).