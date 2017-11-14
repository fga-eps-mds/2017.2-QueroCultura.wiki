# Arquitetura do Banco de Dados
O banco da aplicação quero cultura é usada exclusivamente para guardar os dados dos indicadores.
A opção de usar um banco não relacional se deve pois, os dados coletados de cada indicador não tem relação entre si, por isso optamos por usar o  [mongoDB](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura-do-Banco-de-Dados#mongo-db), com [mongoengine](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura-do-Banco-de-Dados#mongoengine).

### Models
As models são os locais onde é feito a modelagem e a persistência dos dados. Como o mongoDB não possui esquemas então é possível fazer a remodelagem dos dados quando necessário, por isso usamos a mongoenine  que faz  com que classes das models se tornem uma coleção. 

### Views
Na camada view de cada app do django é feita a coleta dos dados para os indicadores, de acordo com o diagrama de camadas a seguir pode-se  ver como é feito.

[[images/diagrama_de_camadas_final.png]]

**Figura 1** - Diagrama de Camadas.

Após os dados serem requisitados da API dos mapas culturais e suas instancias, os dados brutos vão para a view e depois de serem refinados o valor final é passado para a model onde foi feita a modelagem dos indicadores e então é salvo no banco de dados.

## Django ORM
ORM (object relational mapping) é uma técnica utilizada para automatizar a transferência de dados, transformando classes em tabelas e os objetos em uma tupla do banco de dados.
As vantagens do ORM está no poder de abstração, pois permite o programador desenvolver em python e não se preocupar com as instruções SQL. 

## Mongoengine
O mongo engine é uma _Object-Document Mapper_, é como uma ORM porém é usada para banco de dados orientados a documentos, o  mongoDB não precisa de esquemas, ou seja você pode adicionar ou remover campos sem que o banco de erros. Do mesmo jeito de uma ORM o mongoengine cria "documentos" de acordo com a classe e esses dados são salvos em coleções. A grande facilidade de usar uma ORM é que não é passado nenhum esquema para o banco, será tudo modelado no nível de aplicação.

## Mongo DB
Mongo DB é um banco de dados orientado a documentos, isso quer dizer que o banco não usa esquemas,  e sim coleções e documentos. Um documento guarda todas as informações de um objeto em uma única instancia, em vez de separar em tabelas como bancos relacionais, outra diferença do mongo e outros bancos não relacionais é que ele guarda os dados em um formato de json, chave e valor.