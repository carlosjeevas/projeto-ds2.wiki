# **Caso de Uso:**

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Henrique%20-%20XFarm%20-%20Caso%20de%20Uso.vpd.png)

# **Especificação de Caso de Uso:**

## Casos de Registrar vacas

* Identificador: UC008
* Nome: Registrar vacas 
* Atores: Empregado Rural   
* Sumário: Permitir o registro os animais por parte do Empregado Rural
* Complexidade: Alta 
* Regras de Negócio 	
* Pré-condições: Registros diários feitos pelo próprio Empregado Rural
* Pós-condição 	
* Pontos de Inclusão: Não há 
* Pontos de Extensão: Não há 

### Fluxo Principal

1. Empregado rural informa seu CPF e sua senha, para entrar no sistema de registros das vacas. 
2. Sistema busca por login informado pelo Empregado Rural, na base de dados. 
3. Empregado entra no sistema. 
4. Sistema valida e armazena o horário de login. 
5. Sistema exibe o registro da contagem total de vacas, a data de verificação do estágio/situação da vaca, local onde estava, batimento cardíaco a qual se encontrava, status de sono, cálculo de queima de calorias e quantidade de passos dados. 
6. Empregado rural faz a análise dos dados captados pelo dispositivo que se encontra na orelha das vacas. 
7. Empregado rural salva sua análise, e gera um relatório. 
8. Sistema armazena os dados e gera um histórico do registro para uma futura análise do empregado rural. 

### Fluxos alternativos:
* Fluxo Alternativo – Passo 1 – Usuário Inexistente

1. Empregado rural informa seu CPF e sua senha, para entrar no sistema de registros das vacas. 
2. Sistema busca por login informado pelo Empregado Rural, na base de dados.
3. Sistema não localiza usuário informado. 
4. Sistema exibe formulário de cadastramento do empregado (nome, sexo, data nascimento, nacionalidade, endereço residencial e comercial, profissão).
5. Empregado rural se cadastra no sistema.	
6. Sistema autentica cadastro e salva usuário.
7. Empregado rural entra no sistema.
