
# Igor da Silva - 41823060


Caso de Alimentar o Gado -Visão Empregado Rural

Identificador: C01

Nome: Alimentar Gado

Atores: Empregado Rural(Ator Principal)

Sumário: Controlar e administrar as refeições do gado.

Complexidade: Baixa


Pré-condições: Esperar o aviso do app.

Pós-condição: O cronômetro para a próxima alimentação volta a rodar.


# Fluxo principal

1 - A aplicação envia um aviso para o Empregado Rural.

2 - O empregado rural recebe o aviso e confirma.
 
3 - A aplicação exibe as dietas por seção de gado.

4 - O empregado rural prepara a alimentação do gado, e da baixa na aplicação do que foi usado.

5 - A aplicação recebe as informações e retorna uma mensagem para confirmação.

6 - O empregado rural confirma a mensagem.

7 - A aplicação atualiza o estoque de comida.

8 - O empregado rural registra o horário da alimentação na aplicação.

9 - A aplicação recebe o horário e retorna uma mensagem para confirmação.

10 - O empregado rural confirma a mensagem.

11 - A aplicação salva o horário e inicia o cronômetro para a próxima alimentação.

# Fluxos Alternativos

Fluxo Alternativo - Passo 9 - O empregado rural recusa.

9.1 O Sistema não recebe o novo horário.

9.2 O Sistema volta para a tela de alimentação.

9.3 Volta para o passo 8. 

# Protótipos

![](https://raw.githubusercontent.com/igorsilva226/project/master/tela.png)

# Modelo de Classes de Domínio

![](https://raw.githubusercontent.com/igorsilva226/project/master/Diagrama%20de%20classe%20UML.png)

# Diagrama de Sequência

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Diagrama%20em%20branco%20(1).png?raw=true)

# Diagrama de Classe de Projeto

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Diagrama%20de%20classe%20UML%20(1).png?raw=true)