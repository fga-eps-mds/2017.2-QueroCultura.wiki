# Arquitetura do Projeto
## Introdução
O padrão arquitetural da aplicação será o MVT(Model - View - Template) tendo em vista que ela será implementada através do framework Django que é escrito e faz uso da linguagem de programação Python, contando também com um "API connection" responsável pela comunicação com a API Mapas Culturais que fornecerá dados para alimentação da aplicação QueroCultura. O banco de dados usado será o MongoDB que é NoSql e orientado a documentos, que será utilizado para salvar os dados necessários para os indicadores, dados esses que serão utilizados pelo Metabase, após serem processados pelo mesmo serão gerados os gráficos da aplicação.

## Diagrama
[[images/arquitetura.png]]

### Nginx
O Nginx é um servidor web rápido, leve, e com inúmeras possibilidades de configuração, ele é utilizado no projeto para redirecionamento das portas utilizadas pelo metabase e pelo django fazendo com que ambos utilizem a mesma porta.

### Metabase & Postgres
O Metabase a parte responsável por processar as informações que são salvas no MongoDB e gerar gráficos com esses dados. Para a utilização do metabase é utilizado o banco postgres para salvas as informações respectivas à ele.

### Celery & Redis
### Django & Mongo

## Funcionamento