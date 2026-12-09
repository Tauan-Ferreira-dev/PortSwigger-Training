
Essa vulnerabilidade existe quando o usuário consegue executar comandos arbitrários no sistema através de requisições feitas pelo servidor.
Se a função que faz a requisição não filtra outras entradas diferentes das padrões o usuário pode fazer  uma query parecida com essa abaixo:

`stockreport.pl & echo aiwefwlguh & 29`

e se ele obter um resultado como este : 

`Error - productID was not provided 
`aiwefwlguh 
`29: command not found`

==🔴observe que o comando echo foi executado junto com a função stockreport.pl==, e que o 29 também porque retornou um erro sobre o sistema não conhecer esse comando, aqui a vulnerabilidade esta confirmada.


#### Prof of concept lab 1 :

![[Screenshot_20261208_135111.png]]

dentro da requisição, adicionando um pipe ( | ) apos o valor do parâmetro storeId e então  nos conseguimos inserir um comando do sistema e obter a pasta atual, e consequentemente o nome do usuário peter-icj2ch



#### Prof of concept lab 2:

##### Blind command injection Time delay

Existem situações onde não haverá retorno na requisição para confirmarmos o command injection, então poderemos partir para o teste usando time-based techniques.
Na situação abaixo, a aplicação tinha uma função de feedback, onde se colocava o nome, e-mail, o assunto e o comentário do usuário.Concatenado o comando `|| ping -c 10 127.0.0.1 ||` com o e-mail passado no parâmetro e-mail, nos podemos perceber a existência de command injection devido a espera de dez segundos que a aplicação demora para retornar, isso acontece devido ao ping -c 10, que envia 1 pacote ICMP por segundo ate chegar a 10.

![[Screenshot_20261208_143158.png]]


#### Prof of Concept lab 3 :

###### Blind Command injection by redirecting output:


Usando o mesmo ponto de injeção do time-based (parâmetro email= na função de feedback), podemos usar o payload `||whoami>/var/www/images/output.txt||`, segue o anexo abaixo:

![[Screenshot_20261208_150653.png]]

Essa ação nada mais eh que  usarmos uma pasta onde o usuário tem permissão de escrita para redirecionar o output do comando whoami ou qualquer outro para um arquivo de texto.
Apos isso podemos manipular a requisição GET que solicita as imagens e acessar o arquivo que criamos, segue exemplo abaixo:

![[Screenshot_20261208_150718.png]]

Podemos ver que na resposta conseguimos o usuário logado no momento `peter-0Bh3N`


