# Diagrama de Casos de Uso 

![](https://github.com/enzomaeda1/Dipert-Software/blob/main/Diagrama%20de%20caso%20de%20uso%20atualizado.png)

## Especificação de um Caso de Uso
### Pagamento do Pedido
### Descrição
![](https://github.com/enzomaeda1/Dipert-Software/blob/main/b1.png)

### Fluxo Principal
![](https://github.com/enzomaeda1/Dipert-Software/blob/main/b2.png)

### Fluxo alternativo
![](https://github.com/enzomaeda1/Dipert-Software/blob/main/b3.png)
![](https://github.com/enzomaeda1/Dipert-Software/blob/main/b4.png)

# Dicionário do Diagrama

## Atores
| Atores  |  
| ------------------- | 
|  Cliente |  
|  Departamento de vendas |
|  Departamento de Product Key |

## Hierarquia de processos
| Atores  |  Atividades  |
| ------------------- | ------------------- |
|  Cliente |  Cadastra email |
|   |  Faz Pedido |
|   | Paga Cobrança|
| Departamento de Vendas | Atende Cobrança  |
|  | Envia pedido para o Departamento de Product Key |
| Departamento de Product Key | Cria chave de Produto |
|  | Envia chave com recibo para email do Cliente  |  

## Casos de uso
| Casos de Uso  |
| ------------------- |
| Cadastra email |
| Faz Pedido |
| Paga Cobrança|
| Atende Cobrança  |
| Envia pedido para o Departamento de Product Key |
| Cria chave de Produto |
| Envia chave com recibo para email do Cliente  | 

## Dicionário
| Atores                      | Descrição                                                                                                   |
|-----------------------------|-------------------------------------------------------------------------------------------------------------|
| Cliente                     | Pessoa Jurídica ou Física que gostaria de adquirir nosso Software.                                          |
| Departamento de Vendas      | Departamento interno responsável pela Cobrança e gerenciamento de Pedidos.                                  |
| Departamento de Product Key | Departamento que usa o Programa criado pela Dipert Softwares,que gera a chave de acesso ao nosso Antivírus. |


| Processo                                              | Descriçao                                                                                                                        |
|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Cadastra o Email                                      | O sistema solicita o Email do Cliente                                                                                            |
| Faz pedido                                            | O Cliente registra o seu Pedido                                                                                                  |
| Paga Cobrança                                         | O Cliente paga a cobrança para que o produto possa ser gerado                                                                    |
| Atende Cobrança                                       | Departamento de Vendas atende cobrança de pedido paga pelo Cliente                                                               |
| Envia pedido para o Departamento de Product Key       | O Departamento de Vendas confirma o pagamento e envia o pedido de geração de chave de produto para o Departamento de Product Key |
| Cria chave do produto                                 | O Departamento de Product Key gera a chave de produto de nosso antivírus e envia para o Departamento de Vendas                   |
| Envia chave de produto e recibo para email do cliente | A chave e o recibo é enviada pelo Departamento de Product Key para o email do Cliente                                            |

