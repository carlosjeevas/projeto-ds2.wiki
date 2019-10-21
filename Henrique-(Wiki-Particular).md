# **Caso de Uso:**

![](https://github.com/carlosjeevas/projeto-ds2/blob/master/Henrique%20-%20XFarm%20-%20Caso%20de%20Uso.vpd.png)

# **Especificação de Caso de Uso:**

## Casos de Registrar vacas

Identificador 	        UC008
Nome 	                Registrar vacas 
Atores 	                Empregador Rural
Sumário 	        Permitir o registro os animais por parte do Empregador Rural
Complexidade 	        Alta 
Regras de Negócio 	
Pré-condições 	        Registros diários feitos pelo próprio Empregador Rural
Pós-condição 	
Pontos de Inclusão 	Não há 
Pontos de Extensão 	Não há 

Fluxo Principal
Ações do Ator	Ações do Sistema

1. Empregador rural informa seu CPF e senha, para logar no sistema de registros de animais.	
2. Sistema busca por cadastro informado pelo Empregador Rural. 
3. Empregador loga no sistema.	
4. Sistema valida e armazena os dados de login.
5. Sistema exibe tela de registros dos animais. 
6.Empregador rural faz a leitura do QR code que fica nas orelhas das vacas.
7. Sistema faz o registro de contagem da vaca, data e verificação do estágio/situação da vaca.
8. Empregador seleciona campo das vacas registradas por meio do QR Code, pelo próprio empregado, assim como detalhes no momento do registro.
9. Sistema armazena os dados e gera um histórico do registro para uma futura análise do empregador rural.

Fluxos alternativos:
Fluxo Alternativo – Passo 1 – Login Inexistente

1.Empregador rural se cadastra no sistema, para então poder logar.	
2. Sistema exibe formulário de cadastramento do empregador (nome, sexo, data nascimento, nacionalidade, endereço residencial e comercial, profissão).
