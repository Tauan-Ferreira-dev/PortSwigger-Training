
Access Control eh o departamento/função do sistema responsável por restringir e gerenciar o acesso a informações e funções exclusivas dos usuários.

## Pilares do Access Control

- Autenticação: Confirmar se o usuário que esta logando eh realmente quem ele esta dizendo que eh

- Gerenciamento de Sessão: Observar e identificar as requisições feitas por diferentes usuários 

- Controle de Acesso: Assegurar que o usuário realize apenas as acoes que o privilegio dele permite.


a vulnerabilidade de broken access control acontece quando qualquer um destes pilares são quebrados.


## Vertical privilege escalation

Quando um usuário tem acesso a uma funcionalidade restrita a usuários administrativos, temos um  ==🔴Vertical privilege escalation== . Um exemplo eh quando um user padrão encontra uma pagina administrativa e consegue se autenticar, tendo o poder de deletar outros users, etc.

`https://insecure-website.com/admin` quando se tem acesso a uma URL dessas facilmente, pode-se tentar um brute-force afim de conseguir quebrar a senha do admin.

`https://insecure-website.com/robots.txt` neste arquivo se guarda o que o browser indexa e o que ele não indexa ao usuário, se o admin estiver aqui você entende que o formulário de login existe mas n sera mostrado fácil a você .
### Unprotected functionality

Em diversas situações o formulário de login fica escondido do user, levando o lema "security by obscurity". Porem existem diversas maneiras de conseguir encontrar esse formulário, através de códigos inseguros no front-end por exemplo.

```
<script> 
		var isAdmin = false; 
		if (isAdmin) {
				 ... var adminPanelTag = document.createElement('a');
				  adminPanelTag.setAttribute('href', 'https://insecure-website.com/administrator-panel-yb556');
				   adminPanelTag.innerText = 'Admin panel'; 
				   ... 
		} 
</script>
```

Neste exemplo vemos que no front-end, ao verificar o usuário a aplicação acaba vazando o link para pagina de admin dentro do método:

```
adminPanelTag.setAttribute('href', '/administrator-panel-yb556');
```
### Parameter-based access control methods


The application makes access control decisions based on the submitted value. For example:

`https://insecure-website.com/login/home.jsp?admin=true 
`https://insecure-website.com/login/home.jsp?role=1`

This approach is insecure because a user can modify the value and access functionality they're not authorized to, such as administrative functions.

Vamos observar o exemplo abaixo, onde dentro da requisição de login temos um parâmetro inseguro que permite fazer requisições com privilegio administrativo


![Screenshot](Anexos Access Control/Screenshot_20261209_103721.png)

No parâmetro ==🔴Admin=false== destacado, podemos simplesmente alterar para ==🔴true== e executar requisições como admin, podendo chegar a pagina de login e deletar outros users.


## Horizontal privilege escalation

Esse tipo de movimentação acontece quando o atacante ao invés de ganhar o acesso diretamente do adm(vertical), procura acessar recursos e dados de outros usuários.

- Exemplo: analisando a seguinte URL, podemos reparar que o parâmetro ==id ==referencia diretamente um objeto de maneira insegura: `https://insecure-website.com/myaccount?id=123`. Com isso, se conseguirmos acessar a pagina de outros usurários por esse parâmetro, temos um Insecure Direct Object Reference, também conhecido como IDOR.

Em algumas aplicações são usados os GUIDs, que servem para identificar unicamente os usuários de maneira que não seja tao fácil de adivinhar seus IDs por incrementação.Porem mesmo com essa técnica, eh possível encontrar o identificador do user se ele for referenciado em outro local do site

###  Lab 1 Horizontal privilege escaltion


```
GET /my-account?id=e6f34699-c004-403f-ab38-945c62dcfcdc HTTP/2
Host: 0ac000cf049f0ddd833096b0007d0066.web-security-academy.net
Cookie: session=ku2PhC5Hyoy8aXD9QjDwsZiaUITmaaZj
Sec-Ch-Ua: "Chromium";v="158", "Not.A/Brand";v="24", "Brave";v="158"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "Linux"
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/jxl,image/avif,image/webp,image/apng,*/*;q=0.8
Sec-Gpc: 1
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://0ac000cf049f0ddd833096b0007d0066.web-security-academy.net/login
Accept-Encoding: gzip, deflate, br
Accept-Language: pt-BR,pt;q=0.9,en-US;q=0.8,en;q=0.7
Priority: u=0, i

```

logando com as credencias dadas pelo lab (wiener:peter) podemos ver os posts dentro do blog que eh nosso alvo com o ==🟢objetivo de obter a API key do user Carlos==. Navegando pelos posts encontramos um deles sendo do Carlos e ==🟢inspecionando o código front-end da pagina obtemos o ID do usuário Carlos (e6f34699-c004-403f-ab38-945c62dcfcdc).== Com a ajuda do burpsuite podemos interceptar a requisição para acessar o endpoint `/myaccount` e trocar nosso id pelo id do user Carlos. Como o site esta vulnerável a IDOR e permite referenciarmos o objeto pela URL, nos ganhamos acesso a pagina do /myaccount do Carlos e la encontramos sua API key (6DWI2PNGDaNpH3o6Wx1vqG9Ty8arzD6L), concluindo então o lab.


### Lab 2 Horizontal privilege escalation

Neste outro lab, ainda usamos a mesma aplicação, porem ==🟢agora precisávamos obter a credencial do admin e deletar o user Carlos.== Logando como wiener:peter e acessando a seguinte URL podemos reparar em um parâmetro possivelmente vulnerável `https://0a3000b70443425880df802b002500a5.web-security-academy.net/myaccount?id=wiener`. No campo do ?id, troquei o wiener pelo nickname ==🔴administrator== e obtive acesso a pagina de gerenciamento de conta do admin gracas ao IDOR no atributo ?id. Agora que tinha obtido a senha do admin eu me autentiquei como tal e deletei finalmente a conta do usuário Carlos, concluindo o ultimo lab de Access Control do treinamento da Portswigger.
