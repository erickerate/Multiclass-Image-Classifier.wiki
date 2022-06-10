# Sistemas de visão computacional disponíveis na indústria

Atualmente, existem diversos sistemas de visão computacional já consolidados na indústria capazes de realizar tarefas de classificação de imagens, que se caracterizam por oferecer ferramentas que propõem soluções sobre as mais diversas necessidades de classificações, como verificação de defeitos no produto, distinção de grupos de características, etc.

Algumas informações adicionais sobre esses sistemas são descritas a seguir.

## Sistema de visão computacional 1

A solução proposta pelo sistema de visão computacional 1 consiste em um software com inteligência artificial integrada. Das opções de sistemas de visão computacional disponíveis na indústria, esta é a opção que oferece um conjunto de ferramentas inferior as demais e possui menor custo. 

O sistema de visão computacional consiste em uma câmera para fazer a captura das imagens, um monitor para oferecer a interface com o usuário e um amplificador responsável por armazenar configurações de cada linha de produto, dados de imagens, etc. Este sistema opera em conjunto, ou seja, não é possível realizar a classificação de uma imagem qualquer cuja origem não seja da própria câmera do sistema. 

O custo da licença vitalícia deste sistema é a partir de R$40.000,00  com suporte técnico ao cliente.  O treinamento é limitado a 86 imagens e a apenas duas classes: OK para imagens aprovadas e NG para imagens reprovadas. Essas características fazem deste uma solução não recomendada para aplicações na indústria que necessitam de uma tarefa de classificação de imagens multiclasse. Neste trabalho o sistema desenvolvido atende a necessidade de classificação de imagens multiclasse, assim como os sistemas descritos a seguir.

## Sistema de visão computacional 2

O sistema de visão computacional 2 oferece um software de análise de imagem com base em Deep Learning. Projetado para automação industrial, oferece quatro ferramentas para sistemas de visão computacional: localização da peça e verificação de montagem, detecção de defeitos; classificação de objetos e cenas, e leitura de caracteres.

O software de classificação de imagens multiclasse implementado por este sistema pode distinguir diferentes tipos de características, identificar tipos de defeitos e inspecionar imagens. 

As especificações de hardware recomendadas para garantir um bom desempenho do classificador de imagens são apresentadas na figura a seguir. Além disso, a licença vitalícia deste sistema é em torno de R$70.000,00  com suporte técnico ao cliente.

![Especificações](https://github.com/erickerate/Multiclass-Image-Classifier/blob/main/assets/Especifica%C3%A7%C3%B5es%20-%20Sistema%20de%20vis%C3%A3o%20computacional%202.png)

Destaca-se as especificações de CPU, GPU e memória RAAM como indicativo de custo adicional para a utilização do sistema de visão computacional 2. O sistema desenvolvido neste trabalho se beneficia de um hardware robusto como descrito na figura acima, porém não exige tal configuração recomendada para o seu funcionamento.

## Sistema de visão computacional 3

O sistema de visão computacional 3 consiste em uma coleção de ferramentas de software para o desenvolvimento de aplicativos de visão de máquina e análise de imagens. O kit de desenvolvimento oferece ferramentas de calibração da imagem, classificação para categorizar automaticamente o conteúdo da imagem, aprimoramento e transformação de imagens, localização de objetos, extração e medição de características, ler cadeias de caracteres e decodificação e verificação de marcas de identificação . Este sistema oferece um ambiente para facilitar e acelerar a avaliação e prototipagem de uma aplicação, como a aplicação de classificação de imagens multiclasse.

O Kit de desenvolvimento de Software inclui ferramentas que potencializam o aprendizado de máquina, incluindo o aprendizado profundo para classificar uma imagem. É uma solução já consolidada na indústria para a automatização de tarefas como classificação de imagens, detecção de presença de objetos, reconhecimento de caracteres e outros. O custo da licença vitalícia do kit de desenvolvimento é a partir de R$50.000,00  com suporte técnico ao cliente.
 
O sistema de visão computacional 3 fornece diferentes classificadores predefinidos para resolver problemas distintos. As opções de contexto de classificadores disponíveis atendem desde aplicações de classificações simples até aplicações projetadas para lidar com problemas altamente complexos. Diferentes aspectos do problema precisam ser considerados para selecionar a arquitetura e modo de treinamento específicos deste sistema, como a quantidade de dados disponíveis, a velocidade necessária e a complexidade do problema.

Os contextos de classificadores são definidos em três categorias: pequeno, médio e extra grande . A principal diferença entre estas categorias é o tamanho de imagem que o classificador é projetado para manipular. Problemas mais complexos geralmente exigem classificadores que lidam com imagens maiores e consequentemente levam mais tempo para serem treinados.

Tendo analisado os sistemas de visão disponíveis no mercado, percebeu-se a oportunidade de criação de um novo sistema que facilite o processo de construção do modelo de aprendizagem de máquina utilizado nas tarefas de classificação de imagem. Convém também a implementação de um algoritmo de treinamento com o intuito de diminuir o tempo de treinamento da rede neural e otimizar o desempenho do modelo treinado, além da elaboração da funcionalidade de capabilidade do processo inerente à tarefa de classificação de imagem visando atender a demanda industrial.



