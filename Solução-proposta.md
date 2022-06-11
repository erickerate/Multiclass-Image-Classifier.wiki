O sistema de visão computacional implementado neste projeto teve por objetivo utilizar técnicas de inteligência artificial, em especial aprendizado profundo, para construir um modelo de aprendizagem de máquina capaz de realizar a tarefa de classificação de imagem multiclasse. 

# Arquitetura utilizada

O sistema em questão utiliza a CNN ResNetV2 50, uma arquitetura de Redes Neurais Profunda comumente empregada em visão computacional. Esta arquitetura pode receber a imagem de entrada com os valores de altura e largura como sendo múltiplos de 32, assim como a largura do canal deve ser múltiplo de 3.
Como ilustra a FIGURA 1<sup>[[1]](#ref1)</sup>, inicialmente a arquitetura executa uma convolução usando 64 filtros com o tamanho de 7x7. O resultado desta operação é resumido através do método de sumarização Max Pooling (agrupamento máximo) com somente um filtro de tamanho 3x3, no qual apenas o maior valor do mapa de recursos é passado para a saída. Nas duas operações, o tamanho de passo utilizado é 2.


***

# Referências
<div>
     <a name="ref1">[1]</a>: SACHAN, A. Guia detalhado para entender e implementar ResNets. CV-Tricks.com. Disponivel em: <https://cv-tricks.com/keras/understand-implement-resnets/>. Acesso em: 23 maio 2022.
</div>
<div>
     <a name="ref2">[2]</a>: FURTADO, M. I. V. Redes Neurais Artificiais: Uma abordagem para sala de aula. [S.l.]. 2019.
</div>
