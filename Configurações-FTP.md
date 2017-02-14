# Configuração FTP para o servidor da UC
Estas configurações são descritas de acordo com os menus e labels do PhpStorm mas podem ser utilizadas noutros clientes de FTP

# Deverá configurar a conta FTP no seu computador.

## PhpStorm:
Para configurar o FTP no PhpStorm deverá aceder a (Tools- > Deployment-> Configuration)
* Clicar em ADD (+) -> Nome de identificação do servidor (Por exemplo, "Lab4")

## Separador Connection:
* FTP host: labmm.clients.ua.pt
* User name e Password: credenciais privadas de acesso ftp
* Root path: /[login] (pode clicar no botão "Autodetect"
* Web server root URL: http://labmm.clients.ua.pt/deca_16L4/
* URL a introduzir no browser: http://labmm.clients.ua.pt/deca_16L4/[login]
* Na área de opções avançadas poderá ser necessário ativar a opção "modo passivo"

## Separador Mappings
* Local path: indicar a pasta local de trabalho até ao caminho "../trabalho/web". Esta pasta local deverá corresponder à raiz da sua pasta no servidor.
* Deployment path on server: /
* Web path on server: /