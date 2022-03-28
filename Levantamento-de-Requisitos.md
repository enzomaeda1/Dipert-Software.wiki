# Requisitos

Número| Descrição | Classificação | Dependências | Esforço | Relevância | Risco 
:-------- | :----- | :------ | :-------- | :----- | :------ | :-------- 
1 | O software deve pedir para o cliente fazer uma conta ou se ja possuir fazer o login | RF | Dependente de 3 | Médio | Alto | Alto
2 | O software faz a checagem das informaçoes do cliente, caso aja um erro nas informaçoes pede para reinserir | RF | Dependente de 1 | Alto | Alto | Alto
3 | O software deve armazenar dados do pedido do cliente | RF | Dependente de 4 | Médio | Alto | Médio
4 | O software envia um e-mail para o cliente com a chave de ativação | RF | Dependente de 4 | Baixo | Alto | Médio
5 | O software faz um tutorial de instalação do anti virus | RNF | Nenhuma dependência | Baixo | Baixo | Baixo
6 | O software mostra a opção de instalação automatica do antívirus, caso o cliente preferir | RF | Dependente de 5| Baixo | Baixo | Baixo
7 | O software deve possuir varias camadas de proteção e seguranças contra virus | RNF | Nenhuma dependência | Alto | Alto| Alto