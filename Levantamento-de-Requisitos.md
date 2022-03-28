# Requisitos

| Requisitos | Descrição                                                                                                  | Classificação | Dependências        | Esforço | Relevância | Risco |
|------------|------------------------------------------------------------------------------------------------------------|---------------|---------------------|---------|------------|-------|
| 1          | O software deve possuir varias camadas de proteção e seguranças contra virus                               | RNF           | Nenhuma dependência | Alto    | Alto       | Alto  |
| 2          | O software deve pedir para o cliente fazer uma conta ou se ja possuir fazer o login                        | RF            | Depende do 3        | Médio   | Alto       | Alto  |
| 3          | O software faz a checagem das informaçoes do cliente, caso aja um erro nas informaçoes pede para reinserir | RF            | Depende de 1        | Alto    | Alto       | Alto  |
| 4          | O software deve armazenar dados do pedido do cliente                                                       | RF            | Depende de 1        | Médio   | Alto       | Médio |
| 5          | O software cria a chave de produto                                                                         | RF            | Depende de 2        | Alto    | Alto       | Alto  |
| 6          | O software envia um e-mail para o cliente com a chave de ativação com o comprovante                        | RF            | Depende de 2        | Baixo   | Alto       | Médio |
| 7          | O software faz um tutorial de instalação do anti virus                                                     | RNF           | Depende do 4        | Baixo   | Baixo      | Baixo |
| 8          | O software mostra a opção de instalação automatica do anti virus, caso o cliente preferir                  | RF            | Depende de 5        | Baixo   | Baixo      | Baixo |