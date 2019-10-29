# **Caso de Uso**
![Diagrama de caso de uso](https://github.com/carlosjeevas/projeto-ds2/blob/master/caso-de-uso.jpeg)
# **Especificação de Caso de Uso**

## Ordenhar vaca – CSU03

**Sumário:** Permitir o empregado rural lançar informações recorrentes da lactação das vacas no sistema.

**Ator Principal:** Empregado Rural

**Pré-Condição:** A vaca precisa estar em estado de lactação

### Fluxo Principal

**Ações do Ator**

1.. Empregado rural informa o registro da vaca na tela de extração de leite.

4.. Empregado preenche o formulário e submete.

**Ações do sistema**

2.. Sistema busca pelo registro informado um cadastro anterior.

3.. Sistema exibe um formulário de cadastro de extração leiteira (Quantidade de leite, Qualidade do leite).

5.. Sistema valida e armazena os dados da extração

### Fluxos Alternativos

**Fluxo Alternativo – Passo 2 – Registro não encontrado**

**Ações do Ator** 

**Ações do sistema**

2.. Sistema informa que a vaca não está cadastrada.

3.. Sistema pede para o empregado rural entrar em contato com o suporte.

4.. Sistema permanece na tela de extração leiteira e limpa o campo de registro.

**Fluxo Alternativo – Passo 5 – Dados Inválidos ou Não Informados**

**Ações do Ator** 

**Ações do sistema**

5. Sistema informa que existem campos do formulário inconsistentes e os marca vermelho.

6. Sistema continua no passo 4.

# Diagrama de classe de domínio
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/diagrama-de-classe-de-dominio.png)

# Protótipo de Telas
![Extração de leite](https://github.com/carlosjeevas/projeto-ds2/blob/master/extracao-leite.png)

# Diagramas de sequências

## Fluxo principal
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/2diagrama-sequencia-extracao-leite-fluxo-padrao.png)

## Fluxos alternativos

### Vaca não cadastrada
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/2diagrama-sequencia-extracao-leite-fluxo-alternativo-1.png)

### Preenchimento incorreto
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/2diagrama-sequencia-extracao-leite-fluxo-alternativo-2.png)

# Modelo de Classes de Projeto
![](https://github.com/carlosjeevas/projeto-ds2/blob/master/diagrama-classe-projeto.png)