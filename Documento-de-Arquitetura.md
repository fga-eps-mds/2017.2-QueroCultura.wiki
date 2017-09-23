## Histórico de Revisão
-------------------------
Data|Versão|Descrição|Autor(es) 
---- |----------------------- |--------------------|-----------
25/08/2017 | 1.0 | Abertura do Documento | Caio Oliveira de Moraes,	Cleber José de Castro Júnior, Iago Neres Oliveira, Igor Guimarães Veludo,	Lucas Pereira de Andrade Macêdo,	Lucas Siqueira Rodrigues, Matheus Rodrigues do Nascimento.
03/09/2017 | 1.1 | Adição da Introdução, Objetivo, Escopo, Visão geral e parte da Representação arquitetural | Lucas Pereira de Andrade Macêdo
05/09/2017 | 1.2 | Adição da visão de casos de uso |Lucas Siqueira Rodrigues
05/09/2017 | 1.3 | Adição das metas e restrições de arquitetura e correções de coesão textual no tópico 1.3 | Lucas Pereira de Andrade Macêdo
05/09/2017 | 1.4 | Adição do primeiro tópico das visões arquiteturais do sistema | Lucas Pereira de Andrade Macêdo
06/09/2017 | 1.5 | Adição de diagrama descritivo no tópico 2 e correções no tópico 3.3 | Cleber José de Castro Júnior
07/09/2017 | 1.6 | Correções e alterações textuais nos tópicos 1.2, 2 e 4 | Lucas Pereira de Andrade Macêdo
07/09/2017 | 1.7 | Modificações no tópico 3.1 | Cleber José de Castro Júnior
08/09/2017 | 1.8 | Adição sumário e referência bibliográficas | Caio Oliveira de Moraes
08/09/2017 | 1.9 | Adição da Visão de implementação | Lucas Pereira de Andrade Macêdo
08/09/2017 | 2.0 | Revisão textual do documento corrigindo erros relacionados ao português | Lucas Pereira de Andrade Macêdo
08/09/2017 | 2.1 | Revisão no tópico 3.3 | Cleber José de Castro Júnior
10/09/2017 | 2.2 | Revisão no tópico 3.3 | Caio Oliveira de Moraes
11/09/2017 | 2.3 | Adição diagrama de camadas | Caio Oliveira de Moraes 
11/09/2017 | 2.4 | Adição do diagrama de casos de uso | Lucas Siqueira Rodrigues
12/09/2017 | 2.5 | Correção no diagrama de casos de uso | Lucas Siqueira Rodrigues
23/09/2017 | 2.6 | Correção no diagrama de camadas | Caio Oliveira de Moraes

## Sumário
1. [**Introdução**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#1-introdu%C3%A7%C3%A3o)
2. [**Representação Arquitetural**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#2-representa%C3%A7%C3%A3o-arquitetural)
3. [**Visão de casos de uso**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#3-vis%C3%A3o-de-casos-de-uso)
4. [**Metas e restrições da arquitetura**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#4-metas-e-restri%C3%A7%C3%B5es-de-arquitetura)
5. [**Visões Arquiteturais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#5-vis%C3%B5es-arquiteturais)
6. [**Referências bibliográficas**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Arquitetura#6-refer%C3%AAncias-bibliogr%C3%A1ficas)
 

## 1. Introdução
--------------------------- 

### 1.1. Objetivo

O documento visa apresentar as principais características arquiteturais da aplicação QueroCultura, com intuito de esclarecer como será modelada a arquitetura do sistema. Cada tópico formalizará e explicará decisões tomadas com base nos requisitos do sistema.

### 1.2. Escopo

Este documento destina-se a aplicação QueroCultura, sistema desenvolvido por alunos das disciplinas de Métodos de Desenvolvimento de Software[MDS] e Gestão de Projetos e Portfólios[GPP] da Universidade de Brasília - Campus Gama[FGA-UNB].

### 1.3. Visão geral

O documento é disposto de acordo com três visões de arquitetura, sendo elas: a visão dos casos de uso, a visão lógica e a visão da implementação.

## 2. Representação arquitetural
------------------------------------------

O padrão arquitetural da aplicação será o MVT(Model - View - Template) tendo em vista que ela será implementada através do framework Django que é escrito e faz uso da linguagem de programação Python, contando também com uma espécie de "DAO" responsável pela comunicação com a API Mapas Culturais que fornecerá dados para alimentação da aplicação QueroCultura.

Descrição das camadas de dados do MVT:

- **Model** - Está camada é responsável por gerir e modelar dados tendo como principais funções controlar o estado dos dados, responder a instruções para mudança de estado dos dados e cuidar das regras de negócio da aplicação.
- **View** - É a camada encarregada de interpretar entradas vindas de outros sistemas ou da interface do próprio sistema(Template), distribuindo comandos que geram atualização, busca de dados ou requisições em outras partes do próprio sistema ou de outro sistema que esteja sendo consumido fazendo uso das classes definidas na camada de modelo(Model), tais comandos podem ser utilizados pela camada de visualização(Template) para realizar interação do usuário com sistema atendendo suas demandas de busca, visualização de dados, entre outras demandas.
- **Template** - Camada incumbida de ser a interface do sistema sendo responsável por toda a comunicação entre usuário e aplicação, contém por trás de suas telas um uso intenso das camadas View e Model(De forma indireta) que podemos considerar como o "coração" e o "corpo" do sistema respectivamente. É composta de HTML, CSS e javascript, havendo possibilidade do uso de outras tecnologias menos conhecidas. Na maioria dos casos todas as tecnologias usadas nesta camada do sistema são voltadas a iteração com o usuário procurando gerar uma interface agradável, bonita e fácil de usar, um fluxo de dados leve visando um tempo de resposta curto, entre outros requisitos que uma camada de apresentação deve ter para ser considerada excelente.


Descrição da camada "DAO":

- **"DAO"** - Desempenhará um papel semelhante ao de um pacote DAO tendo a responsabilidade de cuidar da comunicação com uma API, gerando encapsulamento das transações e disponibilizando as outras partes do sistema os dados provenientes de uma API que necessitam para realizar suas funções dentro do contexto de processamento de dados, geração de indicadores e atualizações em tempo real. Tem iteração direta com a camada View e indireta com as demais através da camada View.        

[[images/diagrama_de_camadas_4.png]]

**Figura 1** - Diagrama de Camadas.

## 3. Visão de casos de uso:
------------------------------------
### 3.1. Atores:
[[images/atores.png]]

**Figura 2** - Diagrama de Atores.

Ator | Descrição
----------|-----------------
**Cidadão** |O cidadão pode visualizar o mapa em tempo real, compartilhar indicadores em redes sociais, visualizar indicadores de projetos, espaços, eventos, museus, bibliotecas, agentes. Visualizar indicadores nacionais,estaduais, municipais e mistos.
**Sistema** |O sistema será responsável por atualizar os dados obtidos na API Mapas Culturais e refiná-los.

### 3.2. Diagrama de casos de uso:
[[images/UseCase Diagram2.png]]
**Figura 3** - Diagrama de Casos de Uso.

### 3.3. Descrição dos casos de uso: 

- **UC01 Visualizar o mapa de atualizações culturais em tempo real:** Essa funcionalidade permite o usuário visualizar o mapa do Brasil em tempo real de acordo com edições que acontecerem em eventos, agentes, espaços e projetos da plataforma mapas culturais

- **UC02 Atualizar dados brutos do sistema:** Essa funcionalidade tem o objetivo manter os dados brutos que são coletados da plataforma mapas culturais atualizados.

- **UC03 Atualizar dados refinados do sistema:** Essa funcionalidade tem o objetivo manter os dados que forem refinados, para serem utilizados nos outros casos de uso atualizados.

- **UC04 Compartilhar indicadores em redes sociais:** Essa funcionalidade permite o usuário compartilhar informações sobre um indicador cultural.

- **UC05 Visualizar indicadores de projetos:** Essa funcionalidade permite ao usuário visualizar informações relacionadas aos projetos.

- **UC06 Visualizar indicadores de espaços:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos espaços.

- **UC07 Visualizar indicadores de eventos:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos eventos.

- **UC08 Visualizar indicadores de museus:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos museus.

- **UC09 Visualizar indicadores de bibliotecas:** Essa funcionalidade permite ao usuário visualizar informações relacionas as bibliotecas.

- **UC10 Visualizar indicadores de agentes:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos agentes.

- **UC11 Visualizar indicadores nacionais:** Essa funcionalidade permite ao usuário visualizar informações nacionais relacionadas a cultura.

- **UC12 Visualizar indicadores estaduais:** Essa funcionalidade permite ao usuário visualizar informações estaduais relacionas a cultura.

- **UC13 Visualizar indicadores municipais:** Essa funcionalidade permite ao usuário visualizar informações municipais relacionas a cultura.

- **UC14 Visualizar indicadores mistos:** Essa funcionalidade permite que o usuário visualize um indicador de uma combinação de categorias.

## 4. Metas e restrições de arquitetura
--------------------------------------------------
O sistema será funcional em navegadores de internet que tenham suporte as tecnologias HTML5, CSS3, JavaScript 1.8.x entre outras. O Ambiente de desenvolvimento será o terminal de uma distribuição Linux com o auxílio de editores de texto, neste ambiente faremos uso da linguagem de programação Python junto ao framework Django além de tecnologias e ferramentas que nos permitam gerar uma interface agradável ao usuário, como por exemplo CSS e JavaScript. A aplicação só será funcional com conexão ativa a internet não sendo possível acessá-la offline, as funcionalidades serão implementadas por meio da comunicação com uma API que irá interagir com o sistema por meio de requisições para atualização e requisição de dados a base.

O padrão MVT vai nos proporcionar uma organização, manutenibilidade e reutilização de código que é essencial levando em consideração que a equipe é grande e tem conhecimentos variados, nos conduzindo a conclusão de que seguir um padrão é imprescindível para o sucesso do projeto. Por todos esses motivos acreditamos que o MVT é adequando a nossas demandas de aprendizagem e desenvolvimento, como os conceitos de boas práticas de programação, o conhecimento mais a fundo da linguagem de programação, entre outras necessidades. 

## 5. Visões arquiteturais
--------------------------------------------------
### 5.1. Visão lógica

Pode-se repartir a visão lógica em quatro fardos sendo eles: Model, View, Template e uma especie de DAO para controlar as transações com a API MapasCulturais.

- **Model** - Será a representação das entidades que fazem parte do sistema como por exemplo classes que irão representar os indicadores, a classe que vai simbolizar o mapa de atualizações em tempo real, entre outras necessidades de  representação dentro do projeto.

- **"DAO"** - Contará com as com as classes que farão a comunicação da aplicação com a API MapasCulturais encapsulando as operações e oferecendo ao resto da aplicação acesso aos dados que requisitarem.

- **Template** - Responsável pela iteração com o usuário, conterá as telas de apresentação dos indicadores, tela de apresentação do mapa de atualizações em tempo real e as demais páginas do sistema. 

- **View** - Vai ser incumbida de gerenciar e fazer a comunicação entre as demais parte do sistema, alimentando as classes da Model através dos dados recebidos da "DAO" para que se possa por meio dos Templates apresentar as informações que o usuário deseja.  

Destacando que como estamos utilizando o framework Django para desenvolver o projeto podemos ter aplicações desenvolvidas para a maioria dos indicadores e o mapa, o que nos levaria a ter uma estrutura de fardos como a descrita a cima para cada aplicação. 

### 5.2. Visão de implementação

Para realizar a implementação do projeto desenvolveremos aplicativos Django para os casos de uso do sistema que necessitam de backend, teremos uma estrutura MVT juntamente com uma "DAO" dentro de cada aplicativo. Haverá também um aplicativo "abstrato" que conterá o que há de comum em todos os apps evitando repetição de código.

Descrição da distribuição das camadas do MVT e da nossa "DAO" nos aplicativos Django:

- **Arquivo models.py** - Implementando a camada Model temos o arquivo models.py, que é o lugar onde definimos as entidades, regras de negócio e validações do app.

- **Arquivo dao.py** - Implementando nossa "DAO" teremos o arquivo dao.py, que é onde cuidamos de toda a comunicação entre o app e a API que alimenta o sistema, a comunicação é feita através de requisições, o resultado das solicitações é capturado por componentes da "DAO" e repassado a camada solicitante. 

- **Pasta templates** - Guardará nossos arquivos .html, os arquivos podem ser divididos em partes que desempenham funções especificas e juntados com a ferramenta **template extending** disponibilizada pelo Django, os demais arquivos usados como os .css ficam em uma pasta separada chamada **static** que é destinada somente a arquivos estáticos. Toda nossa interface de usuário é implementada nessa pasta.

- **Arquivo views.py** - Implementado a camada View temos o arquivo views.py, que é onde implementaremos a interação entre as camadas Template, "DAO" e Model.

As camadas do nosso aplicativo "abstrato" serão importadas pelas camadas dos apps que se encaixam na generalização criada, os recurso de herança e sobrescrita cuidaram da especialização dos apps que fizerem uso do app "abstrato".  

## 6. Referências bibliográficas 
--------------------------------------------------
> Documentação oficial do Django disponível em : https://docs.djangoproject.com/pt-br/1.11/ Acesso em : Dia 03 de setembro de 2017

> Página "Padrões Arquiteturais MVC x Arquitetura Django da wiki de fga-gpp-mds disponível em: https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais Acesso em: Dia 05 de setembro de 2017


