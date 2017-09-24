Histórico de Revisão


## 1 - Contexto do Problema

O ministério da cultura, disponibiliza atualmente da plataforma mapas culturais que é 
um software livre para mapeamento colaborativo e gestão da cultura que contribui tanto para qualificar a gestão pública, ao promover mais eficiência, quanto para a sua atualização frente às novas Tecnologias da Informação e Comunicação. O sistema é alimentado de duas formas: pelo poder público, que insere na plataforma informações sobre os equipamentos culturais, programações oficiais, editais, etc.; e pela população em geral, que se cadastra como agente de cultura (individual ou coletivo) e pode divulgar suas próprias programações.
Os mapas culturais geram uma grande quantidade de dados, atualmente o ministério da cultura tem 1.5 TB  de dados 
provenientes desta plataforma, só que são apenas dados, não tem um significado comercial.
O ministério da cultura deseja transforma esses dados em informações para a população através de indicadores de cultura, onde qualquer cidadão possa acompanhar o desenvolvimento cultural brasileiro.


## 2 - Elicitação de Requisitos

## 3 - Necessidades

| ID | Nome | Necessidade | Solução atual |
|----|------|-------------|---------------|
| NE 01 |Visualização| Extrair informação dos dados gerados pelas plataformas dos mapas culturais| inexistente |
| NE 02 |  Monitoramento de Eventos|Compreender os índices de eventos| inexistente |
| NE 03 |Monitoramento de Pontos de cultura|Compreender ações em pontos de cultura|inexistente |
| NE 04 |Monitoramento de Agente de cultura|Compreender  as ações de agentes|inexistente |
| NE 05 |Monitoramento Ações culturais nos estados|Compreender as ações culturais nos estados|inexistente |
| NE 06 |Monitoramento Ações culturais no Pais|Compreender as ações culturais no pais|inexistente |

## 4 - Requisitos do sistema

## 4.1 - Requisitos Funcionais

| ID    | Requisito Funcional |
|-------|---------------------|
| RF 01 | O usuário deve visualizar indicadores de agentes | 
| RF 02 | O usuário deve visualizar indicadores de Projetos|
| RF 03 | O usuário deve visualizar indicadores de Eventos| 
| RF 04 | O usuário deve visualizar indicadores de Museus| 
| RF 05 | O usuário deve visualizar indicadores de Bibliotecas| 
| RF 06 | O usuário deve visualizar Relações entre agente e pontos de cultural | 
| RF 07 | O usuário deve visualizar atualizações culturais em tempo real| 


## 4.2 - Requisitos Não-Funcionais
| ID    | Requisito Não-Funcional |
|-------|-------------------------------|
| RNF 01 | Portabilidade |
| RNF 02 | Desempenho|
| RNF 03 |Confiabilidade |
| RNF 04 | Usabilidade |

## 5 - Casos de Uso

|Identificador|Nome|
|-------------|----|
|UC01|Visualizar o mapa de atualizações culturais em tempo real|
|UC02|Atualizar dados brutos do sistema|
|UC03|Atualizar dados refinados|
|UC04|Compartilhar indicadores em redes sociais|
|UC05|Visualizar indicadores de Projetos culturais|
|UC06|Visualizar indicadores de Pontos de Cultura|
|UC07|Visualizar indicadores de Eventos|
|UC08|Visualizar indicadores de Museus|
|UC09|Visualizar indicadores de Bibliotecas|
|UC10|Visualizar indicadores de Agentes Culturais|
|UC11|Visualizar indicadores nacionais|
|UC12|Visualizar indicadores estaduais|
|UC13|Visualizar indicadores municipais|
|UC14|UC14: Visualizar indicadores mistos|

## 6 - Matriz de rastreabilidade


### 6.1 - Necessidade 

|        | NE01 | NE02 | NE 03 | NE04 |NE05 |NE06 |
|--------|------|------|-------|------|------|------|
|RF 01|  X   |       |      |   X   | x  |    x   |
|RF 02|  X   |       |      |      |  x  |   x   |
|RF 03|  X    |   X    |     |      |  x  |  x    |
|RF 04|  X    |      |    X  |     |   x   |x|
|RF 05|  X    |       |   X   |     |   x   |x|
|RF 06|  X    |       |      |   X   |   x  |x|
|RF 07|  X   |       |      |      |    x  |x|



### 6.3 - RF X Caso de uso

| |RF01|RF02|RF03|RF04|RF05|RF06|RF07|
|-|----|----|----|----|----|----|----|
|**UC01**|x | | | | | | x|
|**UC02**|x | | | |X| | |
|**UC03**|x | | | |X| | |
|**UC04**|x | | | | | ||
|**UC05**|X| x| | | | | |
|**UC06**|x | || | | x| |
|**UC07**|x | |x |X| | | |
|**UC08**|x | | |x |x | | |
|**UC09**|x |X| | | | | |
|**UC10**|x | | | | |X| |
|**UC11**|x | | | | || |
|**UC12**|x |X| | | | | |
|**UC13**|x | | | | | | |
|**UC14**|x | |x | | | | |