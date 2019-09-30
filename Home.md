# XFARM

## Objetivo

A XFARM atua no segmento da pecuária e traz uma solução para gestão dos animais, com objetivo de reduzir custos, melhorar a qualidade de vida e automatizar tarefas. 

## Missão

Nossa empresa tem a missão de se tornar a melhor empresa de gestão animal, buscando a inovação para o ramo pecuário.

## Visão

Alcançar os principais países do ramo pecuário. Influenciar de forma positiva a criação dos animais.

## Organograma

![](https://raw.githubusercontent.com/carlosjeevas/projeto-ds2/master/Exemplo%20de%20organograma.jpeg)  

## Produto/Serviço

### A XFARM vai facilitar a rotina de todos os responsáveis que cuidam dos animais.

Nosso produto/serviço trata-se de um dispositivo que monitora a vida dos animais no campo, enviando relatórios detalhados sobre a saúde e tudo que está relacionado com os animais, através do aplicativo.

Nossas aplicações são desenvolvidas no modelo evolucionário. Como os algoritmos dessa área mudam continuamente, são necessários alguns feedbacks do contratante para alcançarmos a perfeição, entregando, assim, um produto melhor a cada feedback.
Dentro do modelo evolucionário, utilizamos o modelo espiral abaixo:
![](https://raw.githubusercontent.com/carlosjeevas/projeto-ds2/master/projeto.gif)

Iniciamos pelo centro do espiral e prosseguimos em sentido horário. Os riscos são considerados à medida que cada evolução é realizada.

## Visões

Para melhorar a cada dia, a XFARM busca continuamente entender seu cliente, propondo assim as soluções mais coerentes e adequadas para o problema em questão.

### Visão Empresa
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/UML%20em%20branco.png?raw=true)

### Especificações do Caso de uso


Inspecionar a Fazenda – CSU01

Sumário: O empregado rural usa o sistema para inspecionar a fazenda como um todo.

Ator Principal: Empregado Rural

Pré-Condição:  nenhuma

Fluxo Principal
1.	O empregado rural verifica o pasto e abastece o sistema com as informações.
2.	Verifica a quantidade de comida em estoque e abastece o sistema com as informações.
3.	Verifica os animais do gado e abastece o sistema com as informações.
4.	O sistema recebe as informações e monitora as atividades do empregado rural.

Fluxo de exceção (1)

Se o empregado rural não cumprir uma das responsabilidades, o sistema informa que houve pendências na rotina diária.

Pós-Condição:

As informações devem ser preenchidas, para que o empregado rural seja dispensado dessa responsabilidade.

Alimentar gado – CSU02

Sumário: O empregado rural usa o sistema para registro de alimentação do gado.

Ator Principal: Empregado Rural

Pré-Condição:  Possuir alimentos específicos em estoque.

Fluxo Principal
1.	O empregado rural prepara a alimentação de acordo com a dieta dos gados.
2.	A dieta é fornecida pelo sistema.
3.	O empregado rural acompanha a alimentação do gado, e registra no sistema as informações necessárias.
4.	O sistema recebe as informações e monitora as atividades do empregado rural.

Fluxo Alternativo (1)

A alimentação pode mudar de acordo com a dieta.

Fluxo de exceção (2)

Se o empregado rural não cumprir uma das responsabilidades, o que sistema informa que houve pendências na rotina diária.

Retirar Leite – CSU03

Sumário: O empregado rural usa o sistema para criar o gado.

Ator Principal: Empregado Rural

Pré-Condição:  A vaca precisa estar em estado de lactação

Fluxo Principal
1.	O empregado rural faz a extração de leite.
2.	Verifica a quantidade de leite produzido por vaca, e abastece no registro de cada vaca.
3.	O sistema recebe as informações e monitora as atividades do empregado rural.

Fluxo Alternativo (1)

Caso o empregado rural identifique mastite clínica, ele suspende a ordenha da respectiva vaca, e informa no sistema.

Fluxo de exceção (2)

Se o empregado rural não cumprir uma das responsabilidades, o que sistema informa que houve pendências na rotina diária.

Cuidar da saúde do gado – CSU04

Sumário: O veterinário usa o sistema para registrar a saúde contínua do gado.

Ator Principal: Veterinário

Pré-Condição:  Possui informações do sistema sobre como está o dia a dia do gado.

Fluxo Principal
1.	O veterinário verifica como está a condição dos animais pelo sistema.
2.	Os animais que estiverem doentes são examinados pelo veterinário.
3.	O veterinário utiliza a medicação necessária, e registra no sistema.
4.	O sistema recebe as informações e atualiza o estoque de remédios.

Fluxo Alternativo (1)

Caso o animal morra, o veterinário deve passar as informações ao sistema, para que o administrativo cancele o registro do animal.

Administrar reprodução do gado – CSU05

Sumário: O veterinário registra o animal no sistema.

Ator Principal: Veterinário

Pré-Condição:  O animal fêmea deve estar em trabalho de parto.

Fluxo Principal
1.	O sistema avisa o veterinário que a fêmea está em trabalho de parto.
2.	O veterinário prepara os equipamentos utilizados e registra no sistema.
3.	O veterinário registra o filhote no sistema e habilita a pulseira inteligente.
4.	O sistema recebe as informações e atualiza o estoque e os registros.

Fluxo Alternativo (1)

Se o filhote ou a fêmea morrer o veterinário deve passar as informações para o sistema, para que o administrativo cancele o registro do animal.

Pós-Condição:

O filhote fica em observação por 48 horas para acompanhar o funcionamento da pulseira.

Negociar produtos/animais – CSU06

Sumário:  O gerente utiliza o sistema para resgatar informações necessárias.

Ator Principal: Gerente da Fazenda

Pré-Condição:  Ter produtos/animais para venda.

Fluxo Principal
1.	O Gerente da Fazenda verifica no sistema os animais, e os produtos que estão em estoque.
2.	O Gerente faz a venda dos produtos/animais e dá baixa no sistema
3.	O sistema recebe as informações e atualiza as informações.

Pós-Condição:

O registro de animais vendidos não é cancelado, eles são salvos com as ultimas informações e o valor que foi vendido.

Gerenciar fazenda – CSU07

Sumário: O Gerente da Fazenda utiliza o sistema para auditar o empregado rural

Ator Principal: Gerente da Fazenda.

Pré-Condição:  Ter relatório do empregado rural.

Fluxo Principal
1.	O gerente da fazenda utiliza o sistema para verificar os relatórios do empregado rural.
2.	O gerente faz os mesmos passos do caso de uso CSU01.
3.	Adiciona o Feedback no sistema para que o empregado rural possa ver.
4.	O sistema recebe as informações e atualiza as informações.

Fluxo de exceção (1)

Se o gerente da fazenda não der o feedback, o sistema informa que houve pendências.

Registrar animais – CSU08

Sumário: O administrador utiliza o sistema para registro de animais.

Ator Principal: Administrador

Pré-Condição:  Animal sem registro.

Fluxo Principal
1.	O administrador registra um animal dentro do sistema.
2.	O sistema recebe as informações e atualiza as informações.

Fluxo Alternativo (1)

Caso o cadastro esteja preenchido pelo veterinário, o administrador precisa apenas validar.

Fluxo de exceção (2)

Se o administrador deixar de preencher algum campo o sistema não permite que o registro seja finalizado.

Pós-Condição:

O animal ganha a pulseira inteligente e um número de registro.

Comprar utilidades – CSU09

Sumário: O administrador recebe informações de todos os departamentos através do sistema.

Ator Principal: Administrador

Pré-Condição:  Estoque em baixa.

Fluxo Principal
1.	O administrador verifica no sistema os pedidos de compra.
2.	O administrador executa a compra e abastece o sistema com as informações
3.	O sistema recebe as informações e atualiza as informações.

Pós-Condição:

O pedido de compra é encerrado.

### Observações

Neste diagrama de caso de uso encontramos um padrão de como funciona uma fazenda, conseguimos enxergar onde podemos focar para melhorar a nossa aplicação. Este diagrama é um padrão para qualquer fazenda. Nosso objetivo é facilitar cada uma dessas funções. Por exemplo: O veterinário cuida da saúde, com dados fornecidos pela aplicação essa tarefa vai ser facilitada, assim o profissional ganha tempo, para que desempenhe outras tarefas.

### Protótipo de Telas

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/pro.png?raw=true)

Está imagem representa o protótipo de pelo menos 3 casos de usos. A primeira imagem da esquerda para direita é a tela que o empregado rural vai utilizar quando for retirar leite e alimentar a vaca. A imagem do meio é a tela utilizada pelo administrador para registrar os animais. Por fim temos a terceira imagem que o empregado rural utiliza quando for Inspecionar a Fazenda.

### Visão Informação

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Diagrama%20de%20classe%20-%20XFARM%20(1).png?raw=true)

Com auxilio do caso de uso, organizamos esse diagrama de domínio para facilitar a nossa forma de visualizar o negócio, e ir mais a fundo. Nesse passo detalhamos a rotina da fazenda, e de onde são retirados os dados, facilitando a implementação para a aplicação, e também vamos conseguir definir alguns papéis importantes, em futuros diagramas que são mais complexos.


### Visão Computação 

![Diagrama de pacotes](https://github.com/carlosjeevas/projeto-ds2/blob/master/diagrama-pacotes.jpeg?raw=true)

Para ilustrar a arquitetura do nosso sistema, mostrando o agrupamento de suas classes, utilizamos o diagrama de pacotes. Aqui descrevemos os pacotes do sistema divididos em agrupamentos lógicos mostrando as dependências entre eles.