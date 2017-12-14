>># Pontos Positivos:
- Cliente feliz com a integração do metabase
Desafios aceitos e concluídos

># Pontos Negativos:
- Histórias com alta complexidade de implementação técnica
- Baixa produtividade
- Membros dispersos
- Poucas histórias entregues
- Varnish com configuração complexa
- Mudanças arquiteturais não previstas

># Melhorias
- Maior integração da equipe
- Maior compromisso com os rituais

># Histórias não Entregues
- [US17 - Microserviço para queries](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/81)
- [US19 - Refatorar acesso a Bibliotecas e Museus](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/82)
- [US20 - Criar Documentação para o BD e sua Arquitetura](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/83)

#># Burndown

[[images/sprint-images/sprint5/burndown_sprint05.png |width = 550px]]

#># Velocity

[[images/sprint-images/sprint5/velocity_sprint05.png |width = 550px]]

#># Commits diários 

[[images/commits/sprint 5.png |width = 550px]]

#># Acompanhamento diario

[[images/commits/contribuicao5.png |width = 650px]]

># Resultados


No planejamento da sprint, o cliente sugeriu mudanças arquiteturais no projeto.
A primeira delas diz respeito à ferramenta utilizada para renderizar os gráficos exibidos na `QueroCultura`.
Acordou-se, migrar a exibição dos gráficos para a plataforma `metabase`.

A segunda mudança refere-se à adição de um cache na aplicação, para diminuir o número de solicitações à API do ministério.
A sugestão do cliente sobre a ferramenta que auxiliaria nesta atividade foi o `varnish-cache`.

Essas mudanças, usando tecnologias desconhecidas pela equipe, explica a alta pontuação das histórias
e consequentemente a pontuação planejada para a sprint.

Uma outra demanda do cliente foi sobre uma documentação arquitetura do projeto.

Devido à falta de conhecimento, houve grande dificuldade da equipe. Especialmente em relação ao cache que se mostrou bastante complexo.
As mudanças arquiteturais exigiram outras mudanças para suporte, gerando reação em cadeia.
Alguns membros se desmotivaram frente às novas tecnologias a contribuição diminuiu consequentemente.

Mas, apesar das dificuldades, outros se empenharam e não tiveram receio de enfretar novas tecnologias,
usando a oportunidade para aumentar seu conhecimento.

Ao final da sprint apenas a história relacionada ao `metabase` foi entregue. Porém, esta era a que mais
gerava expectativa no cliente, que se demostrou muito contente com o resultado.
O cliente convidou diversas pessoas do ministério para ver o funcionamento do `metabase` e discutiu-se bastante sobre o assunto.

