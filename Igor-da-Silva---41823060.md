
# Igor da Silva - 41823060


Caso de Uso Alimentar o Gado - Visão Empregado Rural

Identificador: C01

Nome: Alimentar Gado

Atores: Empregado Rural(Ator Principal)

Sumário: Controlar e administrar as refeições do gado.

Complexidade: Baixa


Pré-condições: "O empregado rural recebe o aviso - sobre horário de alimentação."

Pós-condição: "A alimentação é registrada e o cronometro é liberado para o aviso da próxima refeição


# Fluxo principal

1 - O Empregado Rural aceita o aviso do sistema.

2 - O sistema recebe a confirmação, e retorna uma lista com as dietas para cada grupo de vaca(vacas em lactação, vacas prenha).

3 - O empregado rural prepara a alimentação das vacas, e envia para o sistema a quantidade de ingredientes que foi usado.

4 - O Sistema atualiza o estoque com as informações que foram passadas pelo empregado rural.

5 - O empregado rural coloca o horário que acabou a alimentação, para ativar o cronometro que inicia a próxima alimentação.

6 - O sistema recebe o horário e ativa o cronometro, em seguida retorna uma requisição de usuário para finalizar a alimentação.

7 - o empregado rural finaliza a alimentação, colocando o nome de usuário e confirmando.

8 - O sistema recebe o nome do usuário e registra a alimentação com o nome do respectivo usuário.



# Protótipos

![](https://raw.githubusercontent.com/igorsilva226/project/master/tela.png)

# Modelo de Classes de Domínio

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Main.png?raw=true)

# Diagrama de Sequência

![](https://github.com/igorsilva226/project/blob/master/Diagrama%20em%20branco%20(3).png?raw=true)

# Diagrama de Classe de Projeto

![](https://github.com/igorsilva226/project/blob/master/Diagrama%20de%20classe%20UML%20(5).png?raw=true)



/***
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Animals</b></th>
    <th class="tg-yw4l"><b>Sports</b></th>
    <th class="tg-yw4l"><b>Fruits</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Cat</td>
    <td class="tg-yw4l">Soccer</td>
    <td class="tg-yw4l">Apple</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Dog</td>
    <td class="tg-yw4l">Basketball</td>
    <td class="tg-yw4l">Orange</td>
  </tr>
</table>
***/