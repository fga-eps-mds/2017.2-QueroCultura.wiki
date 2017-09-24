# 1.Plano de Projeto

O plano de projeto se encontra [aqui](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Plano-de-Gerenciamento-do-Projeto)

# 2.Plano de Medição

### 2.1.Definir objetivos

### 2.1.1Qualidade de Produto

Tendo em vista que o software será mantido pela a equipe
de desenvolvimento do ministério da cultura , temos que priorizar
na produção de um código com alta manutenibilidade

|Analisar|codigo|
| :---: | :---: |
|Com o proposito de| produzir|
|Com a respeito a| Manutenabilidade|
|Aobre o ponto de vista do | desenvolvedor|
|No contexto do | projeto quero cultura|

## 2.2.Questões

Os objetivos da medição são definidos em termos da entidade, propósito, atributos de qualidade, ponto de vista e ambiente. Cada objetivo é refinado em um conjunto de perguntas que representam uma definição operacional do objetivo.

### 2.2.1.Abstraction Sheet

|||
|:---:|:---:|
|**Foco na qualidade** <br/> **- Q.1.1** O produto apresenta uma boa manutenibilidade? <br/> **- Q.1.2** O produto é confiável?|**Fatores de variação** <br/> - A produtividade não atender a expectativa; <br/> - Conhecimento da equipe limitado;|
|**Hipótese de baseline** <br/> - 30% de cobertura de teste até a primeira release; <br/> - 90% de cobertura de teste até a segunda release; <br/>Falta de coesão <br/>|**Impacto das hipóteses de base line**<br/> - Baixa qualidade do produto de software;<br/> - Baixa manutenibilidade.|

## 2.3.Métricas

Nesta seção iremos apresentar as métricas que serão aplicadas ao projeto

### 2.3.1.Loc por método
|||
|:---:|:---:|
|Objetivo da | Melhorar a manutenibilidade|
|Formula|Loc = Sloc - comentários - String Multilinha|
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel: |       

 

### 2.3.2.Complexidade ciclomática 
|||
|:---:|:---:|
|Objetivo da | Melhorar a documentação do codigo|
|Formula||
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel:<br/>Procedimentos|

### 2.3.3.Cloc
|||
|:---:|:---:|
|Objetivo da |Melhorar a documentação do código|
|Formula||
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel:<br/>Procedimentos: |


### 2.3.3.Cobertura de teste
|||
|:---:|:---:|
|Objetivo da |Garantir qualidade do produto|
|Formula||
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel:<br/>Procedimentos: |


### 2.3.3.Conexões Aferentes media por classe(Acc)

|||
|:---:|:---:|
|Objetivo da |Garantir que não existem dependências demais entre as classes|
|Formula||
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel:<br/>Procedimentos: |

### 2.3.3.Fator acoplamento (COF)
|||
|:---:|:---:|
|Objetivo da |Garantir que não existem dependências demais entre as classes|
|Formula||
|Escala de medição|Escala Absoluta|
|Coleta|<p>Responsável:<br/>Periodicidade:<br/>Procedimentos</p>|
|Analise|Responsavel:<br/>Procedimentos: |


# 3.Plano de Analise

O plano de Analise é um documento que simula a interpretação dos dados, para a definição das métricas,
ele fornece orientação sobre como as informações a serem coletadas precisam ser organizada para facilitar
a sua utilização e garantir a permanência do foco sobre os objetivos

### 3.1.complexidade ciclomática
|||
|:---:|:---:|
|INDICADOR|Complexidade ciclomática|
|RESPONSÁVEL PELA COLETA||
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE||
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

### 3.2.LOC
|||
|:---:|:---:|
|INDICADOR|Loc por método|
|RESPONSÁVEL PELA COLETA||
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE||
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

### 3.3.Cloc
|||
|:---:|:---:|
|INDICADOR|Cloc|
|RESPONSÁVEL PELA COLETA||
|DEFINIÇÃO||
|FORMULA||
|ANÁLISE||
|FREQUÊNCIA|Acada interação|
|ORIGEM|Repositório do Github|

## 4.Coleta das métricas