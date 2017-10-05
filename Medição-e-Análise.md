| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 25/09/2017 | 1.0 | Abertura do Documento | Josué Nascimento da Silva |




# 1.Plano de Medição
Utilizamos para o processo de medição o framework Goal Question Metric(GQM). A abordagem GQM baseia-se na idéia de especificar primeiro os objetivos da medição para então fazer o acompanhamento desses objetivos com os dados que o definem. Abaixo, apresentam-se os objetivos de medição.

[[images/ear.PNG]]

<p align="center">GQM definido para a equipe.</p>

## 1.1. Objetivos do GQM

### 1.1.1. Qualidade de Produto


Tendo em vista que o software será mantido pela a equipe
de desenvolvimento do ministério da cultura , temos que priorizar
na produção de um código com alta manutenibilidade

|Analisar|codigo|
| :---: | :---: |
|Com o proposito de| produzir|
|Com a respeito a| Manutenabilidade|
|Aobre o ponto de vista do | desenvolvedor|
|No contexto do | projeto quero cultura|

## 1.2. Questões

Os objetivos da medição são definidos em termos da entidade, propósito, atributos de qualidade, ponto de vista e ambiente. Cada objetivo é refinado em um conjunto de perguntas que representam uma definição operacional do objetivo.

### 1.2.1. Abstraction Sheet

|||
|:---:|:---:|
|**Foco na qualidade** <br/> **- Q.1.1** O produto apresenta uma boa manutenibilidade? <br/> **- Q.1.2** O produto é confiável?|**Fatores de variação** <br/> - A produtividade não atender a expectativa; <br/> - Conhecimento da equipe limitado;|
|**Hipótese de baseline** <br/> - 30% de cobertura de teste até a primeira release; <br/> - 90% de cobertura de teste até a segunda release; <br/>Falta de coesão <br/>|**Impacto das hipóteses de base line**<br/> - Baixa qualidade do produto de software;<br/> - Baixa manutenibilidade.|

## 1.3. Métricas

Nesta seção iremos apresentar as métricas que serão aplicadas ao projeto

### 1.3.1. Ferramentas

|Ferramenta|
|:---:|
|Code climate|
|Landscape.io|
|Cloc|

### 1.3.1. Loc por método
|||
|:---:|:---:|
|Objetivo da | Melhorar a manutenibilidade|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável:** Josué Nascimento<br/>**Periodicidade:** Semanal<br/>**Procedimentos:** Clonar o repositório do Github</p>|
|Analise|**Responsavel:** Josué Nascimento |       

 

### 1.3.2. Complexidade ciclomática 
|||
|:---:|:---:|
|Objetivo da | Melhorar a documentação do codigo|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável**: Jeferson Alves <br/>**Periodicidade**:Semanal<br/>**Procedimentos:** Clonar o repositorio do github</p>|
|Analise|**Responsavel:** Jeferson Alves<br/>|

### 1.3.3. Cloc
|||
|:---:|:---:|
|Objetivo da |Melhorar a documentação do código|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável**: Pablo Diego <br/>**Periodicidade:** Semanal<br/>**Procedimentos:** Clonar o repositório do Github</p>|
|Analise|Responsável: Pablo Diego<br/>|


### 1.3.4. Cobertura de teste
|||
|:---:|:---:|
|Objetivo da |Garantir a qualidade do produto|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável:** Hugo Neves<br/>**Periodicidade:** Semanal<br/>P**rocedimentos:** Clonar o repositório do github</p>|
|Analise|**Responsavel:** Hugo Neves<br/>|

### 1.3.5. GPA
|||
|:---:|:---:|
|Objetivo da |Garantir qualidade do produto|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável:** Pablo Diego<br/>**Periodicidade:** Semanal<br/>P**rocedimentos:** Acessar o CodeClimate e anotar os resultados</p>|
|Analise|**Responsavel:** Pablo Diego<br/>|

### 1.3.6. Code Health
|||
|:---:|:---:|
|Objetivo da |Garantir qualidade do produto|
|Escala de medição|Escala Absoluta|
|Coleta|<p>**Responsável:** Rodrigo Oliveira<br/>**Periodicidade:** Semanal<br/>P**rocedimentos:** Acessar o landscape e anotar os resultados</p>|
|Analise|**Responsavel:** Rodrigo Oliveira<br/>|


# 2. Plano de Analise

O plano de Analise é um documento que simula a interpretação dos dados, para a definição das métricas,
ele fornece orientação sobre como as informações a serem coletadas precisam ser organizada para facilitar
a sua utilização e garantir a permanência do foco sobre os objetivos

### 2.1. Complexidade Ciclomática
|||
|:---:|:---:|
|INDICADOR|Complexidade ciclomática|
|RESPONSÁVEL PELA COLETA|Jeferson Alves|
|DEFINIÇÃO|Ferramenta Landscape.io|
|FORMULA||
|ANÁLISE|<p align="justify">**Bom:** Abaixo de 25.<br/>**Medidas:** Manter as práticas de desenvolvimento a fim de evitar que a complexidade dos métodos cresça.<br/>**Ruim:** Maior ou igual a 25.<br/>**Medidas:** Direcionar atenção da equipe para a complexidade do código e criar pendências e tarefas de refatoração.<br/></p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

### 2.2. AMLOC
|||
|:---:|:---:|
|INDICADOR|Loc por método|
|RESPONSÁVEL PELA COLETA|Josué Nascimento|
|DEFINIÇÃO|Ferramenta Landscape.io|
|FORMULA||
|ANÁLISE|<p align="justify">**Ótimo:** Número de linhas do método entre 1 e 20 linhas.<br/>**Medidas:** Manter as práticas de desenvolvimento a fim de controlar o tamanho dos métodos.<br/>**Bom:** Número de linhas entre 20 e 30 linhas.<br/>**Medidas:** Manter as práticas de desenvolvimento e atentar os membros da equipe quanto ao tamanho dos métodos a fim de melhorar ainda mais.<br/>**Ruim:** Número de linhas entre 30 e 45 linhas.<br/>**Medidas:** Alertar os membros da equipe quanto a este fator e direcionar esforços em atividades de refatoração.<br/>**Crítico:** Número de linhas superior à 45 linhas.<br/>**Medidas:** Definir esse problemas como um fator crítico e priorizar tarefas de refatoração a fim de diminuir o tamanho dos métodos.</p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

### 2.3. Cloc
|||
|:---:|:---:|
|INDICADOR|Cloc|
|RESPONSÁVEL PELA COLETA|Pablo Diego|
|DEFINIÇÃO|Ferramenta Landscape.io|
|FORMULA||
|ANÁLISE|<p align="justify">**Ótimo:** 1 comentário entre 10 e 25 linhas de código.<br/>**Medidas:** Manter as boas práticas do time até o presente momento.<br/>**Regular:** 1 comentário entre 26 e 49 linhas de código.<br/>**Medidas:** Incentivar o time a realização de mais comentários no código a fim de manter essa boa prática.<br/>**Ruim:** 1 comentário a cada 50 ou mais linhas de código <br/> Medidas: Focar o time na construção de código mais explicativos.</p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|


### 2.4. Cobertura de Teste
|||
|:---:|:---:|
|INDICADOR|Corbetura de Teste|
|RESPONSÁVEL PELA COLETA|Hugo Neves|
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE|<p align="justify">**Ótimo:** Porcentagem de cobertura igual ou superior à 90%, este nível de cobertura é indicado pela cor verde na ferramenta.<br/>**Medidas:** Manter nível de cobertura de código.<br/>**Bom:** Porcentagem de cobertura entre 80% e 89%, este nível de cobertura é indicado pela cor amarela na ferramenta.<br/>**Medidas:** Manter nível de cobertura de código, e se possível aumentar o nível para que este alcance o nível acima.<br/>**Médio:** Porcentagem de cobertura entre 30% e 79%, este nível de cobertura é indicado pela cor vermelha na ferramenta.<br/>**Medidas:** Direcionar esforços da equipe a fim de aumentar o nível de cobertura atual para o nível acima.<br/>**Ruim:**  Porcentagem de cobertura inferior a 30%, este nível de cobertura é indicado pela cor vermelha na ferramenta.<br/>**Medidas:** Priorizar cobertura de testes como um fator crítico na equipe, e focar todos os esforços possíveis a fim de aumentar o nível de cobertura</p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|


### 2.5. GPA
|||
|:---:|:---:|
|INDICADOR|GPA|
|RESPONSÁVEL PELA COLETA|Pablo Diego|
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE|<p align="justify">**Ótimo:** GPA - A<br/>**Medidas:** Manter qualidade de código.<br/>**Bom:** GPA - B<br/>**Medidas:** Manter a qualidade do código e buscar o nível acima<br/>**Médio:** GPA - C<br/>**Medidas:** Direcionar esforços para melhorar a qualidade do código<br/>**Ruim:** GPA - D<br/>**Medidas:** Priorizar qualidade em detrimento das demais coisas<br/>**Péssimo:** GPA - F<br/>**Medidas:** Direcionar esforços do código como fator crítico<br/></p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

### 2.6. Code Health
|||
|:---:|:---:|
|INDICADOR|CodeHealth|
|RESPONSÁVEL PELA COLETA|Rodrigo Oliveira|
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE|<p align="justify">**Ótimo:** Acima de 80%<br/>**Medidas:** Manter qualidade de código.<br/>**Bom:** De 60% a 80%<br/>**Medidas:** Manter a qualidade do código<br/>**Médio:** De 40% a 60%<br/>**Medidas:** Direcionar esforços para melhorar a qualidade do código<br/>**Ruim:** Abaixo de 30%<br/>**Medidas:** Priorizar qualidade em detrimento das demais coisas</p>|
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

## 3.Coleta das métricas

## GPA

[[images/gpa.PNG]]

## Cobertura de Testte

[[images/teste.PNG]]

## Code Health
[[images/code_health.PNG]]