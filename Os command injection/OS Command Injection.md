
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

ENGLISH VERSION 

This vulnerability exists when a user is able to execute arbitrary commands on the system through requests made by the server.

If the function responsible for making the request does not filter inputs other than the expected default values, the user may submit a query similar to the following:

stockreport.pl & echo aiwefwlguh & 29

If the user receives a response such as:

text
Error - productID was not provided
aiwefwlguh
29: command not found


==🔴 Notice that the echo command was executed alongside the stockreport.pl function==, and the same happened with 29, since the system returned an error indicating that it did not recognize this command. At this point, the vulnerability is confirmed.

Proof of Concept – Lab 1:

![[Screenshot_20261208_135111.png]]

Within the request, by adding a pipe (|) after the storeId parameter value, we can inject a system command and retrieve the current working directory, consequently identifying the username as peter-icj2ch.

Proof of Concept – Lab 2:
Blind Command Injection – Time Delay

There are situations where the HTTP response does not provide any output that allows us to confirm command injection. In these cases, we can use time-based techniques to test for the vulnerability.

In the scenario below, the application had a feedback function where users could enter their name, email address, subject, and comment.

By concatenating the command || ping -c 10 127.0.0.1 || with the email address submitted through the email parameter, we can identify the presence of command injection by observing the ten-second delay before the application returns a response.

This happens because the ping -c 10 command sends one ICMP packet per second until it reaches a total of ten packets.

![[Screenshot_20261208_143158.png]]

Proof of Concept – Lab 3:
Blind Command Injection by Redirecting Output

Using the same injection point as in the time-based technique (the email parameter in the feedback function), we can use the following payload:

||whoami>/var/www/images/output.txt||

See the attached screenshot below:

![[Screenshot_20261208_150653.png]]

This technique consists of using a directory where the application user has write permissions to redirect the output of the whoami command, or any other command, into a text file.

After that, we can manipulate the GET request responsible for retrieving images and access the file we created. See the example below:

![[Screenshot_20261208_150718.png]]

As we can see in the response, we successfully retrieved the username of the currently logged-in user: peter-0Bh3b.


