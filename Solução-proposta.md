O sistema de visão computacional implementado neste projeto teve por objetivo utilizar técnicas de inteligência artificial, em especial aprendizado profundo, para construir um modelo de aprendizagem de máquina capaz de realizar a tarefa de classificação de imagem multiclasse. 

# Arquitetura utilizada

O sistema em questão utiliza a CNN ResNetV2 50, uma arquitetura de Redes Neurais Profunda comumente empregada em visão computacional. Esta arquitetura pode receber a imagem de entrada com os valores de altura e largura como sendo múltiplos de 32, assim como a largura do canal deve ser múltiplo de 3.
Como ilustra a FIGURA 1<sup>[[1]](#ref1)</sup>, inicialmente a arquitetura executa uma convolução usando 64 filtros com o tamanho de 7x7. O resultado desta operação é resumido através do método de sumarização Max Pooling (agrupamento máximo) com somente um filtro de tamanho 3x3, no qual apenas o maior valor do mapa de recursos é passado para a saída. Nas duas operações, o tamanho de passo utilizado é 2.

<br>
FIGURA 1 - OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO
<div align="center">
![OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/OPERA%C3%87%C3%95ES%20INICIAIS%20DE%20CONVOLU%C3%87%C3%83O%20E%20SUMARIZA%C3%87%C3%83O.png)
</div>
<br>

FIGURA 1 - OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO

![OPERAÇÕES INICIAIS DE CONVOLUÇÃO E SUMARIZAÇÃO](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/OPERA%C3%87%C3%95ES%20INICIAIS%20DE%20CONVOLU%C3%87%C3%83O%20E%20SUMARIZA%C3%87%C3%83O.png)

Seguidamente, inicia-se o estágio 1 da rede. A primeira, segunda e terceira camada possuem, respectivamente, 64 filtros com o tamanho 1x1, 64 filtros com o tamanho 3x3 e 256 filtros com o tamanho 1x1. Todas essas camadas são repetidas três vezes, totalizando 9 camadas, conforme ilustra a FIGURA 2 a seguir.

FIGURA 2 - ESTÁGIO 1
![ESTÁGIO 1](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%201.png)

No estágio 2 da rede, a primeira, segunda e terceira camada possuem, respectivamente, 128 filtros com o tamanho 1x1, 128 filtros com o tamanho 3x3 e 512 filtros com o tamanho 1x1. 

Com exceção da primeira camada que realiza a operação de convolução com passo 2 no bloco residual, todas essas camadas são repetidas quatro vezes, totalizando 12 camadas, conforme ilustra a FIGURA 3 a seguir.

FIGURA 2 - ESTÁGIO 2
![ESTÁGIO 2](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%202.png)

No estágio 3 seguinte, a primeira, segunda e terceira camada possuem, respectivamente, 256 filtros com o tamanho 1x1, 256 filtros com o tamanho 3x3 e 1024 filtros com o tamanho 1x1. 

Neste estágio também ocorre da primeira camada realizar a operação de convolução com passo 2 no bloco residual. Com exceção desta, todas essas camadas são repetidas seis vezes, totalizando 18 camadas, conforme ilustra a FIGURA 3 a seguir.

FIGURA 3 - ESTÁGIO 3
![ESTÁGIO 3](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%203.png)

Em seu último estágio, o estágio 4, assim como nos estágios anteriores, as camadas estão agrupadas em trios. Esta característica está presente em todos os estágios devido à forma como as conexões residuais estão conectadas. A primeira, segunda e terceira camada possuem, respectivamente, 512 filtros com o tamanho 1x1, 512 filtros com o tamanho 3x3 e 2048 filtros com o tamanho 1x1. 

Da mesma forma que no estágio 2 e 3, a primeira camada deste último estágio realiza a operação de convolução com passo 2 no bloco residual. Com exceção desta, todas essas camadas são repetidas três vezes, totalizando 9 camadas, conforme ilustra a FIGURA 4 a seguir.

FIGURA 4 - ESTÁGIO 4
![ESTÁGIO 4](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/EST%C3%81GIO%204.png)

Por fim, o resultado da operação anterior é resumido através do método de sumarização Average Pooling (agrupamento médio), no qual o valor médio do mapa de recursos é passado para a camada final totalmente conectada contendo 1000 neurônios, como ilustra a FIGURA 5 a seguir.

FIGURA 5 - OPERAÇÃO FINAL DE SUMARIZAÇÃO E CAMADAS TOTALMENTE CONECTADAS
![OPERAÇÃO FINAL DE SUMARIZAÇÃO E CAMADAS TOTALMENTE CONECTADAS](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/OPERA%C3%87%C3%83O%20FINAL%20DE%20SUMARIZA%C3%87%C3%83O%20E%20CAMADAS%20TOTALMENTE%20CONECTADAS.png)



























***

# Referências
<div>
     <a name="ref1">[1]</a>: SACHAN, A. Guia detalhado para entender e implementar ResNets. CV-Tricks.com. Disponivel em: <https://cv-tricks.com/keras/understand-implement-resnets/>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref2">[2]</a>: FURTADO, M. I. V. Redes Neurais Artificiais: Uma abordagem para sala de aula. [S.l.]. 2019.
</div>
