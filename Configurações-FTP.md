# Deverá configurar a conta FTP no seu computador.
## Gerais:

* FTP host: labmm.clients.ua.pt
* Root path: /[User]
* Login/Password: credenciais privadas de acesso ftp
* Web server root URL: http://labmm.clients.ua.pt/deca_16L4/
* Deployment path on server: /
* Web path on server: [login]
* URL: http://labmm.clients.ua.pt/deca_16L4/[login]
* Na área de opções avançadas poderá ser necessário ativar a opção "modo passivo"

## PhpStorm:
Para configurar o FTP no PhpStorm deverá aceder a (Tools- > Deployment-> Configuration)
* Clicar em ADD (+) -> Nome do FTP -> e Coloque as suas credenciais pessoais.
* Deverá ainda ir ao separador mappings e colocar em local path (trabalho/web) a sua pasta local de trabalho de forma a que corresponda à pasta do servidor.
* Em Deployment e web path deverá colocar "/"
