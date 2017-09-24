### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 21/09/17 | 1.0 | Criação do documento| Pablo Diego Silva da Silva|

# 1. Objetivo
["Custo é tudo aquilo que incide e afeta diretamente no preço de aquisição e/ou produção de um produto."](https://consulting.blog.br/wp/demonstrativo-do-resultado-do-exercicio/)  

O plano de gerenciamento de custos é o responsável por garantir que o projeto seja terminado dentro do orçamento planejado. Neste serão descritas as atividades de estimativas, orçamentos, acompanhamento de atividades, financiamentos e principalmente os custos que incidem sobre este projeto.

# 2. Estimar Custos
Para estimarmos os custos de cada atividade será utilizada a técnica de 3 pontos. Onde para cada atividade um especialista deve definir três estimativas de tempo em horas para a realização da mesma, sendo estas:

* Uma **Otimista** onde é definido um custo ótimo;
* Uma mais **Provável** onde temos uma duração realista da atividade;
* Uma **Pessimista** para representar o pior cenário daquela atividade.

Este processo permite através da experiência e do conhecimento diminuir as incertezas e riscos relacionados aos custos, as atividades e do projeto.

Para aprimorar a precisão deste planejamento, serão coletadas estimativas individualmente para cada membro da equipe de Gestão de Portifólio e Projetos (GPP), utilizando então a média do grupo para representar as estimativas do grupo para os custos e duração de cada atividade.

A estimativa de duração das atividades será calculada utilizando a <b>PERT</b> (Técnica de Revisão e Avaliação de Programa), através da fórmula : </p>

![formula](http://www.sciweavers.org/upload/Tex2Img_1506105749/render.png)

# 3. Controlar Custos
Após definidas as estimativas de custo para cada atividade, será realizado o controle e monitoramento das atividades para podermos mensurar os valores reais de orçamento e mudanças para o projeto.

Utilizaremos neste processo a técnica de **GVA**(Gerenciamento de Valor Agregado), composta por três elementos e aplicada sobre as estimativas para cada atividade:
* **Valor Planejado**: Quanto foi planejado para ser gasto até agora.
* **Custo Real**: Qual o esforço realizado até o momento.
* **Valor Agregado**: Qual o valor orçado para as tarefas já realizadas

Estes três elementos nos permitem calcular então os indicadores que utilizaremos para definir a situação do projeto.

| Sigla | Significado |
| :---: | :---: |
| **VC** | Variação de Custos |
| **VP** |Variação de Prazos |
| **IDC** | Índice de Desempenho de Custos |
| **IDP** | Índice de Desempenho de Prazos |

## 3.1. Variação de Custos

<p align="justify"> A quantidade de déficit ou excedente orçamentário em um determinado momento, expressa como a diferença entre o valor agregado e o custo real (PMBOK</a>, pág. 224). </p>

Fórmula: **VC = VA – CR**

### Interpretação

| Resultado | Interpretação do Resultado |
| :---: | :---: |
| *VC > 0* | Custo mais baixo que o planejado |
| *VC < 0* | Custo mais alto que o planejado |
| *VC = 0* | Custo conforme planejado |

## 3.2. Variação de Prazos

<p align="justify"> A quantidade de tempo em que o projeto está adiantado ou atrasado em relação à data de entrega planejada, em um determinado momento, expressa como a diferença entre o valor agregado e o valor planejado (PMBOK, pág. 224). </p>

Fórmula: **VP = VA – VP**

### Interpretação

| Resultado | Interpretação do Resultado |
| :---: | :---: |
| *VP > 0* | Adiantado |
| *VP < 0* | Atrasado |
| *VP = 0* | No prazo |

## 3.3. Índice de Desempenho de Custos

<p align="justify"> Uma medida da eficiência de custos dos recursos orçados expressa como a relação valor agregado/custo real (PMBOK, pág. 224). </p>

Fórmula: **IDC = VA/CR**

### Interpretação

| Resultado | Interpretação do Resultado |
| :---: | :---: |
| *IDC > 1* | Custo mais baixo que o planejado |
| *IDC < 1* | Custo mais alto que o planejado |
| *IDC = 1* | Custo conforme planejado |

## 3.4. Índice de Desempenho de Prazos

<p align="justify"> Uma medida de eficiência do cronograma expressa como a relação do valor agregado/valor planejado (PMBOK, pág. 224). </p>

Fórmula: **IDP= VA/VP**

### Interpretação

| Resultado | Interpretação do Resultado |
| :---: | :---: |
| *IDP > 1* | Adiantado |
| *IDP < 1* | Atrasado |
| *IDP = 1* | No prazo |

# 4. Análise Tempo X Orçamento

<p align="justify"> Com a obtenção dos índices de <i>Desempenho de Custos</i> e de <i>Desempenho de Prazos</i> é possível fazer a relação deles e, consequentemente, avaliar o projeto perante isso, como pode ser observado no quadro abaixo: </p>

| :---: | Atraso no Cronograma | Dentro do Prazo | Adiantado no Cronograma |
| :---: | :---: | :---: | :---: |
| **Abaixo do Orçamento**| Faltam Dados | Bom | Bom |
| **Dentro do Orçamento** | Ruim | Bom | Bom |
| **Acima do Orçamento**  | Ruim | Ruim | Faltam Dados |

# 5. Controle de atividades

O acompanhamento das atividades será feito periodicamente, garantindo que as atividades previstas estejam sendo executadas. Para o um bom andamento deste acompanhamento, foram definidos 3 índices:

|Porcentagem de conclusão|Descrição|
|:---------:|:-------:|
|0%|Atividade ainda não iniciada|
|50%|Atividade já iniciada porém incompleta|
|100%|Atividade concluída e revisada|

Para casos de antecipação, deve-se verificar no cronograma qual a próxima atividade direcionada à responsabilidade do membro, caso ela esteja em dependência com outra atividade não concluida o membro deve procurar estudar, revisar, auxiliar nas demais atividades.

Para os casos de atraso na entrega, a tarefa em questão deverá ser replanejada no cronograma de forma que cause o menor impacto possível no prazo final de entrega, ou em algum caminho crítico. Nos casos em que o atraso é justamente em um destes caminhos, deve-se alocar maior quantidade de recursos para a execução da tarefa de forma a não comprometer o prazo final estabelecido.

# 6. Referências

* PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013
* **Escola-X**. Plano de Gerenciamento de Custos. Disponível em <[https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Custos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Custos)>
* **PlafatormaJogosUnB**. Plano de Gerenciamento de Tempo. Disponível em
<[https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Tempo](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Tempo)>
