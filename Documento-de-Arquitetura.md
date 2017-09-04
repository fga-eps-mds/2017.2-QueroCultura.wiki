## Documento de Arquitetura

## Histórico de Revisão
-------------------------
Data|Versão|Descrição|Autor(es) 
---- |----------------------- |--------------------|-----------
25/08/2017 | 1.o | Abertura do Documento | Caio Oliveira de Moraes,	Cleber José de Castro Júnior, Iago Neres Oliveira, Igor Guimarães Veludo,	Lucas Pereira de Andrade Macêdo,	Lucas Siqueira Rodrigues, Matheus Rodrigues do Nascimento.
03/09/2017 | 1.1| Adição da Introdução, Objetivo, Escopo, Visão geral e parte da Representação arquitetural | Lucas Pereira de Andrade Macêdo

## 1. Introdução
--------------------------- 

### 1.1. Objetivo

O documento visa apresentar as principais características arquiteturais da aplicação QueroCultura, no intuito de esclarecer como vai ser modelada a arquitetura do sistema. Cada tópico formalizara e explicara decisões tomadas com base nos requisitos do sistema.

### 1.2. Escopo

Este documento destina-se a aplicação QueroCultura, sistema desenvolvido por alunos das disciplinas de Métodos de Desenvolvimento de Software[MDS] e Gestão de Projetos e Portfólios[GPP] da Faculdade Gama[FGA-UNB].

### 1.3. Visão geral

O documento é disposto através de três visões de arquitetura sendo elas visão dos casos de uso, visão lógica e visão da implementação.

## 2. Representação arquitetural
------------------------------------------

O padrão arquitetural da aplicação será o MVT(Model - View - Template) tendo em vista que ela será implementada através do framework Django que é escrito e faz uso da linguagem de programação Python, a aplicação também terá comunicação com a API Mapas Culturais que fornecera dados para alimentação da aplicação QueroCultura.

Descrição das camadas de dados do MVT:

> - **Model:** Está camada é responsável por gerir e modelar os dados tendo como principais funções controlar o estado dos dados, responder a instruções para mudança de estado de dados e modelar e gerenciar os dados do problema que se quer solucionar.
> - **View:** É a camada encarregada de interpretar entradas vindas de outros sistemas ou da interface do próprio sistema(Template), distribuindo comandos que geram atualização, busca de dados ou requisições em outras partes do próprio sistema ou de outro sistema que esteja sendo consumido fazendo uso dos objetos definidos na camada de modelo(Model), tais comandos podem ser utilizados pela camada de visualização(Template) para interação. 
> - **Template:** Camada incumbida retornar a visão para o usuário sendo responsável por todas as iterações que dizem respeito a ele. É composta de HTML, CSS e javascript, havendo possibilidade do uso de outras tecnologias menos conhecidas. Na maioria dos casos todas as tecnologias usadas são focadas na apresentação da aplicação ao usuário facilitando a iteração. 