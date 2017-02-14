# Nesta página são apresentados os passos para configurar um projeto no PhpStorm com o repositório da UC
Os passos aqui descritos são específicos para a configuração pensada para a UC de LabMM4 e utilizando o PhpStorm. Pretende-se que os alunos possam clonar localmente os ficheiros disponibilizados pelos docentes num repositório GitHub. O repositório é público mas sem acesso de escrita.

## Configuração Git
Para utilizar o GitHub vai ser necessário garantir que tem o Git instalado no seu computador. Para já, os alunos que estiverem a utilizar os computadores dos laboratórios do DeCA não poderão proceder deste modo e devem falar com o docente da UC.
* Os utilizadores de MacOS e Linux já devem ter o suporte de Git instalado no computador. Verifique se já tem instalado através do seguinte comando que deve inserir no Terminal: ``git --version``
* Se já tiver instalado pode passar para o tópico seguinte
* Para instalar o Git siga as instruções em https://git-scm.com

## Configuração inicial no PhpStorm
* Abrir o PhpStorm
* Se tiver um projeto aberto deve ser fechado para voltar à janela inicial de criação de um novo projeto
* Nas opções de novo projeto escolha a opção "Check out from Version Control"->"GitHub"
* Configurar o acesso ao GitHub de acordo com as instruções. 
* *Deve escolher a opção de autenticação por "password" e criar uma conta no GitHub
* * Na janela de "Clone Repository" introduza o URL https://github.com/deca-ua/201617_labmm4
* * Escolha a pasta local no seu computador em "Parent Directory" e mantenha o valor por defeito para o "Directory Name"

## Verificação de ficheiros
* Na sua pasta local, visível através do PhPStorm, deve ter uma estrutura de duas pastas "originais" e "trabalho"
* Na pasta "originais" vai encontrar os ficheiros fornecidos pelos docentes e não deve alterar esses ficheiros nem trabalhar diretamente sobre eles
* Na pasta "trabalho" vai encontrar uma pasta "web" que deve conter todos os ficheiros onde vai trabalhar e irá enviar para o servidor Web da UC

## Se está na primeira aula prática da UC
* Abra o pdf que se encontra na pasta "originais/p_01_git_ftp
* Siga as instruções do primeiro exercício prático da UC