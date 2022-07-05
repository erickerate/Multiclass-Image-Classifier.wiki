# Mosaic Office

O Mosaic Office, um sistema de visão computacional baseado em Deep Learning de código fechado e patrocinado pela empresa <a href="https://sotes.com.br/">Sotes Sistemas LTDA</a>, foi desenvolvido como pré-requisito da disciplina de trabalho de conclusão do curso de Engenharia de Computação pelo Centro Universitário Internacional Uninter.

Com o objetivo de construir um modelo de aprendizagem de máquina capaz de realizar a tarefa de classificação de imagem multiclasse, este sistema fornece acesso às técnicas de aprendizado profundo através de interfaces gráficas que simplificam o processo de construção do modelo em 3 etapas: 

1. Coletar e pré-classificar as amostras de imagens;
2. Treinar o modelo de aprendizagem de máquina e 
3. Testar e aprimorar o modelo de aprendizagem de máquina.

A etapa 1 consiste em definir as classes da aplicação juntamente aos seus respectivos conjuntos de imagens. A etapa 2 consiste em treinar o modelo de aprendizagem de máquina com alguma das implementações de algoritmos de treinamento: Treinamento Contínuo e Treinamento Clássico. A etapa 3 consiste em testar o modelo de aprendizagem de máquina com um conjunto de imagens e aprimorá-lo realizando classificações manuais sob as imagens classificadas incorretamente durante a rotina de teste.

Para otimizar o treinamento do modelo, neste trabalho desenvolveu-se um algoritmo denominado Treinamento Contínuo na tentativa de otimizar o desempenho do modelo através de ciclos estratégicos de treino e teste.

O sistema implementado neste trabalho inclui a funcionalidade de capabilidade do processo visando atender à demanda industrial. Para isso, o sistema permite a exportação de um relatório estatístico de capabilidade da aplicação que permite visualizar os resultados obtidos na rotina de teste do modelo.

As principais contribuições deste trabalho são: (i) fornecer acesso às técnicas de aprendizado profundo por meio das interfaces gráficas que simplificam o processo de implementação de aplicações no contexto de aprendizagem de máquina; (ii) implementar um algoritmo para otimizar o desempenho do modelo através de ciclos estratégicos de treino e teste; (iii) implementar um modelo probabilístico do processo para calcular a probabilidade de ocorrência de classificações com probabilidades inferiores ao limite estabelecido pelos requisitos do projeto; (iv) quantificar o nível de desempenho do processo em atender os requisitos do projeto através do emprego do índice de capabilidade do processo CP.