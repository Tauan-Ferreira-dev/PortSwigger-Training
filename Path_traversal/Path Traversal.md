
Essa vuln permite que você leia arquivos restritos do servidor que esta rodando a aplicação.
Em alguns casos o atacante pode criar ou modificar arquivos do sistema, evoluindo para um RCE (Remote Code Execution) e depois para o controle total do alvo.

### Lendo arquivos por path traversal

Imagine que uma aplicação web usa o comando html abaixo para carregar a imagem do item a venda 

`<img src="/loadImage?filename=218.png">`

basicamente o site faz uma requisição e usa uma API do SO para ler o arquivo armazenado em : 

 `/var/www/images/218.png`

Se a web app estiver insegura, o atacante consegue se aproveitar e usar a URL abaixo para ler um arquivo sensível do servidor

`https://insecure-website.com/loadImage?filename=../../../etc/passwd`

o resultado da procura sera `/var/www/images/../../../etc/passwd` 

Em Windows-based server podemos usar a seguinte URL para explorar essa vulnerabilidade : `https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini`


Quando a aplicação sanatiza essa entrada clássica, vale a pena tentar o caminho absoluto do arquivo sem passar os steps para trás (../../../)

`filename=/etc/passwd`

 
 #### The Example bellow shows how the attacker can modify a regular request using a absolute path and obtain a passwd file content

![[Screenshot_20261203_160431.png|505]]


### Outras formas de bypass 


#### Usando a junção de relative paths (..../..../..../..../) podemos bypassar as regras de defesa e acessar o arquivo /etc/passwd

Segue a imagem abaixo para Prova de Conceito

![[Screenshot_20261203_162912.png]]


Segue abaixo outra forma de bypass usando URL encoding

![[Screenshot_20261203_164038.png]]


O servidor web pode requisitar o caminho completo do arquivo de imagem, com isso podemos usar o bypass a seguir : `filename=/var/www/images/../../../etc/passwd`.

Prove of concept below:

![[Screenshot_20261203_164810.png]]


Quando o servidor filtra a requisição pela extensão do arquivo podemos usar o bypass a seguir `filename=../../../etc/passwd%00.png`.

Prove of Concept:


![[Screenshot_20261203_165432.png]]

#### Obs:

Nesse ultimo bypass adicionamos um null byte apos o passwd para dar mais eficiência a ofuscação da extensão no final do caminho passado 


## Como prevenir ataques de path traversal

A maneira mais eficaz de evitar ataques de path traversal eh não permitir que os inputs do user sejam executados pela API filesystem.
Caso os inputs não possam ser evitados existem duas formas de tentar adicionar camadas de defesa contra esse tipo de ataque.

- validar os inputs do usuário tendo como referencia uma whitelist com valores permitidos naquela requisição

- mesmo validando o input, deve-se permitir apenas requisições que comecem pelo diretório base da requisição. Ex: /var/www/{input do user}

Segue abaixo um exemplo de validação, onde a função verifica se a requisição começa pelo diretório inicial.  

```
import os

base_directory = os.path.realpath(BASE_DIRECTORY)
file_path = os.path.realpath(os.path.join(base_directory, userInput))

if os.path.commonpath([base_directory, file_path]) == base_directory:
    # process file
```