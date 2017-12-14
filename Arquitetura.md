# Arquitetura do Projeto
## Introdução
O documento visa apresentar as principais características arquiteturais da aplicação QueroCultura, com intuito de esclarecer como será modelada a arquitetura do sistema.

## Diagrama
[[images/arquitetura.png]]

### Nginx
O Nginx é um servidor web rápido, leve, e com inúmeras possibilidades de configuração, ele é utilizado no projeto para redirecionamento das portas, como um proxy reverso utilizado pelo metabase e pelo django fazendo com que ambos utilizem a mesma porta 80, possibilitando o link dos gráficos do metabase em IFrame no Django.

### API connection
Cuida da comunicação com a API Mapas Culturais, gerando encapsulamento das transações e disponibilizando as outras partes do sistema os dados provenientes da API Mapas Culturais que necessitam para realizar suas funções dentro do contexto de processamento de dados, geração de indicadores e afins.

### Metabase & Postgres
O Metabase é a parte responsável por processar as informações que são salvas no MongoDB e gerar gráficos com esses dados. Para a utilização do metabase temos um banco postgres para salvar as informações respectivas à ele. Após serem criados os gráficos é gerado um embedding, que é uma forma de utilizar o gráfico em outras aplicações através de um IFrame, utilizado por nós django na camada template. 

### Celery & Redis
Celery é uma ferramenta utilizada para agendar tarefas em determinados períodos de tempo, é responsável por chamar as funções que fazem as requisições, populam e atualizam o banco de marcadores do mapa e dados dos indicadores da página. Ele utiliza o banco Redis para salvar seu funcionamento.

### Django & Mongo
O padrão arquitetural da aplicação será o MVT(Model - View - Template) tendo em vista que ela será implementada através do framework Django que é escrito e faz uso da linguagem de programação Python, contando também com um "API connection" responsável pela comunicação com a API Mapas Culturais que fornecerá dados para alimentação da aplicação QueroCultura. O banco de dados usado será o MongoDB que é NoSql e orientado a documentos, que tem o propósito de salvar os dados necessários para utilização no Metabase, sendo processados para gerar os gráficos da aplicação.
O Django é responsável pela exibição das páginas de indicadores e do mapa de atualizações da aplicação, além de também conter os métodos que são chamados através do Celery para popular o banco e atualizar os dados nos momentos adequados.