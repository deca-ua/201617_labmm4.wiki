# Dicas para o desenho dos modelos lógico e físico
http://www.sqlstyle.guide/

## Nomenclatura
### Nome de tabelas
* sugestivo da informação a ser armazenada
* Plural
* smallcaps (minúsculo)
	
### Nome dos atributos
* sugestivo da informação a ser armazenada
* singular
* quando é composto por mais de uma palavra utilizar underscore para separar as palavras (exemplo data_nascimento). também é comum a utilização de camelCaps (exemplo dataNascimento)
* evitar definir o nome do atributo igual ao nome da tabela
	
### Chave primária
* evitar a primária ter apenas id como nome
* especificar por exemplo a chave primária como id_nometabela
		
### Chave estrangeira
* referi o nome da tabela com a chave primária
* especificar por exemplo a chave estrangeira como ref_nome_tabela_chave_primaria
	
## CHAVES
* a chave primária nunca pode ser nula

* as chaves estrangeiras devem ser do mesmo tipo de dados da chave primária

* uma chave estrangeira não deve ser AI
* 	
* numa relação do tipo 1-N a chave estrangeira é criada no lado do N

## RELAÇÕES
* só em casos muito, muito, muito exepcionais é que existem tabelas isoladas, ou seja, sem relações com outras tabelas
* 	
* uma relação N-M existe apenas no modelo lógico. No modelo físico esta relação dá origem a uma nova tabela
	
## identifying
* a linha da relação é representada a cheio

* a chave estrangeira é chave primária
* 	
* na tabela que resulta do desdobramento da relação N-M a chave primária é composta pelo conjunto das chaves estrangeiras