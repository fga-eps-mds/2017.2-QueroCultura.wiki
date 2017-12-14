># 1. Planejamento da Sprint
O cache com Redis + Celery teve um bom andamento porém ainda precisa de refinamento e provavelmente será suficiente para a aplicação, planejamos então terminar os spikes criados nesta sprint.
Os Gráficos complexos (Gráficos utilizando várias tabelas, cumulativo separados por instância) da plataforma se mostraram um desafio utilizando Agregation do MongoDB, porém este tipo de gráfico agrega alto valor para o cliente e iremos insistir na solução do problema.
Além disto, o proxy reverso utilizando o Nginx se mostrou mais complexo que o esperado, porém, indispensável para a plataforma, pois não é possível visualizar os gráficos embeds do metabase no deploy da aplicação.

**Duração:** 28 de Novembro à 5 de Dezembro.

**Scrum Master**: Josué 


>## 1.1. Backlog da Sprint
Para essa sprint foram planejadas as seguintes histórias :

- `TS-21` - [Spike: Redis + Celery](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/72)  
- `US-25` - [Gráficos complexos Metabase](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/90)  
- `US-26` - [Nginx e link do metabase](https://github.com/fga-gpp-mds/2017.2-QueroCultura/issues/91)

>## 1.2. Quadro de pareamento

[[images/sprint-images/sprint8/pareamento8.png]]

>## 1.3. Quadro de Conhecimento 

[[images/sprint-images/sprint8/conhecimento_sprint08.png |width = 550px]]
