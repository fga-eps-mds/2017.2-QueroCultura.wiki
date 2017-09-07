## Documento de Arquitetura

## Histórico de Revisão
-------------------------
Data|Versão|Descrição|Autor(es) 
---- |----------------------- |--------------------|-----------
25/08/2017 | 1.0 | Abertura do Documento | Caio Oliveira de Moraes,	Cleber José de Castro Júnior, Iago Neres Oliveira, Igor Guimarães Veludo,	Lucas Pereira de Andrade Macêdo,	Lucas Siqueira Rodrigues, Matheus Rodrigues do Nascimento.
03/09/2017 | 1.1 | Adição da Introdução, Objetivo, Escopo, Visão geral e parte da Representação arquitetural | Lucas Pereira de Andrade Macêdo
05/09/2017 | 1.2 | Adição da visão de casos de uso |Lucas Siqueira Rodrigues
05/09/2017 | 1.3 | Adição das metas e restrições de arquitetura e correções de coesão textual no tópico 1.3 | Lucas Pereira de Andrade Macêdo
05/09/2017 | 1.4 | Adição do primeiro tópico das visões arquiteturais do sistema | Lucas Pereira de Andrade Macêdo

## 1. Introdução
--------------------------- 

### 1.1. Objetivo

O documento visa apresentar as principais características arquiteturais da aplicação QueroCultura, no intuito de esclarecer como vai ser modelada a arquitetura do sistema. Cada tópico formalizara e explicara decisões tomadas com base nos requisitos do sistema.

### 1.2. Escopo

Este documento destina-se a aplicação QueroCultura, sistema desenvolvido por alunos das disciplinas de Métodos de Desenvolvimento de Software[MDS] e Gestão de Projetos e Portfólios[GPP] da Faculdade Gama[FGA-UNB].

### 1.3. Visão geral

O documento é disposto de acordo com três visões de arquitetura sendo elas: a visão dos casos de uso, a visão lógica e a visão da implementação.

## 2. Representação arquitetural
------------------------------------------

O padrão arquitetural da aplicação será o MVT(Model - View - Template) tendo em vista que ela será implementada através do framework Django que é escrito e faz uso da linguagem de programação Python, a aplicação também terá comunicação com a API Mapas Culturais que fornecera dados para alimentação da aplicação QueroCultura.

Descrição das camadas de dados do MVT:

- **Model** - Está camada é responsável por gerir e modelar os dados tendo como principais funções controlar o estado dos dados, responder a instruções para mudança de estado de dados e modelar e gerenciar os dados do problema que se quer solucionar.
- **View** - É a camada encarregada de interpretar entradas vindas de outros sistemas ou da interface do próprio sistema(Template), distribuindo comandos que geram atualização, busca de dados ou requisições em outras partes do próprio sistema ou de outro sistema que esteja sendo consumido fazendo uso dos objetos definidos na camada de modelo(Model), tais comandos podem ser utilizados pela camada de visualização(Template) para interação. 
- **Template** - Camada incumbida retornar a visão para o usuário sendo responsável por todas as iterações que dizem respeito a ele. É composta de HTML, CSS e javascript, havendo possibilidade do uso de outras tecnologias menos conhecidas. Na maioria dos casos todas as tecnologias usadas são focadas na apresentação da aplicação ao usuário facilitando a iteração. 

[[images/mvt.png]]

## 3. Visão de casos de uso:
------------------------------------
### 3.1 Atores:
[[images/atores.png]]

**Cidadão:** O cidadão pode visualizar o mapa em tempo real, compartilhar indicadores em redes sociais, visualizar indicadores de projetos, espaços, eventos, museus, bibliotecas, agentes. Visualizar indicadores nacionais,estaduais, municipais e mistos.

**Sistema:** O sistema será responsável por atualizar os dados brutos do sistema e refina-los.

### 3.2 Diagrama de casos de uso:
====================================
### 3.3 Descrição dos casos de uso: 

**UC01 Visualizar o mapa em tempo real:** Essa funcionalidade permite o usuário visualizar o mapa do brasil em tempo real de acordo com edições que acontecerem em eventos, agentes, espaços e projetos da plataforma mapas culturais

**UC02 Compartilhar indicadores em redes sociais:** Essa funcionalidade permite o usuário compartilhar informações sobre um indicador cultural.

**UC03 Visualizar indicadores de projetos:** Essa funcionalidade permite ao usuário visualizar informações relacionadas aos projetos.

**UC04 Visualizar indicadores de espaços:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos espaços.

**UC05 Visualizar indicadores de eventos:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos eventos.

**UC06 Visualizar indicadores de museus:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos museus.

**UC07 Visualizar indicadores de bibliotecas:** Essa funcionalidade permite ao usuário visualizar informações relacionas as bibliotecas.

**UC08 Visualizar indicadores de agentes:** Essa funcionalidade permite ao usuário visualizar informações relacionas aos agentes.

**UC09 Visualizar indicadores nacionais:** Essa funcionalidade permite ao usuário visualizar informações nacionais relacionadas a cultura.

**UC10 Visualizar indicadores estaduais:** Essa funcionalidade permite ao usuário visualizar informações estaduais relacionas a cultura.

**UC11 Visualizar indicadores municipais:** Essa funcionalidade permite ao usuário visualizar informações municipais relacionas a cultura.

**UC12 Atualizar dados brutos do sistema:** Essa funcionalidade tem o objetivo manter os dados brutos que são coletados da plataforma mapas culturais atualizados.

**UC13 Atualizar dados refinados do sistema:** Essa funcionalidade tem o objetivo manter os dados que forem refinados, para serem utilizados nos outros casos de uso atualizados.

## 4. Metas e restrições de arquitetura
--------------------------------------------------
O sistema será funcional em navegadores de internet que tenham suporte as tecnologias HTML5, CSS3, JavaScript 1.8.x, (a designar)... . O Ambiente de desenvolvimento será o terminal de uma distribuição Linux com o auxílio de editores de texto, neste ambiente faremos uso da linguagem de programação Python além de tecnologias e ferramentas que nos permitam gerar uma visão agradável ao usuário, por exemplo CSS e JavaScript. A aplicação funcionará 100% online não sendo possível acessa-la offline, as funcionalidades serão implementadas por meio da comunicação com uma API que irá interagir com o sistema por meio de requisições para atualização e requisição de dados a base.

O padrão MVT nos proporcionar uma organização que é essencial pois como a equipe é grande e tem conhecimentos bastante variados seguir um padrão é imprescindível para o sucesso do projeto. Outro ponto positivo é que na fase de desenvolvimento o MVT permitirá a todos ter um conhecimento total do que está sendo feito facilitando assim a manutenção do sistema que em tese poderá ser feita por qualquer membro da equipe dês de que ele tenha se dedicado a aprender a tecnologia.

## 5. Visões arquiteturais
--------------------------------------------------
### 5.1. Visão lógica

Pode-se repartir a visão lógica em quatro fardos sendo eles: Model, View, Template e uma especie de DAO para controlar as transações com a API MapasCulturais.

- **Model** - Será a representação das entidades que fazem parte do sistema como por exemplo classes que irão representar os indicadores, a classe que vai simbolizar o mapa de atualizações em tempo real, entre outras necessidades de  representação dentro do projeto.

- **"DAO"** - Contará com as com as classes que farão a comunicação da aplicação com a API MapasCulturais encapsulando as operações e oferecendo ao resto da aplicação acesso aos dados que requisitarem.

- **Template** - Responsável pela iteração com o usuário, conterá as telas de apresentação dos indicadores, tela de apresentação do mapa de atualizações em tempo real e as demais páginas do sistema. 

- **View** - Vai ser incumbida de gerenciar e fazer a comunicação entre as demais parte do sistema, alimentando as classes da Model através dos dados recebidos da "DAO" para que se possa por meio dos Templates apresentar as informações que o usuário deseja.  

Destacando que como estamos utilizando o framework Django para desenvolver o projeto podemos ter aplicações desenvolvidas para a maioria dos indicadores e o mapa, o que nos levaria a ter uma estrutura de fardos como a descrita a cima para cada aplicação. 
