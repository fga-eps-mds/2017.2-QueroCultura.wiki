# Política de Git

## Commits
* Commits devem ser feitos em inglês
* Devem ser simples de entender, títulos curtos e simples.
* Iniciar com Letras Maiúsculas.
* Devem começar com um verbo no infinitivo dizendo o que aquele commit faz. Ex: "Create new home Screen"

## Branches
<p text-align="justify">

As branches do projeto seguirão o padrão de desenvolvimento baseado no [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html), padrão desenvolvido por Vincent Driessen para facilitar a escalabilidade do time de desenvolvimento, fator importante para nosso projeto durante a junção das equipes de GPP e MDS.

Temos duas branches importantes, **Devel** e **Master**. Nenhuma dessas deve ser commitada diretamente pelo time de desenvolvimento de nenhuma Feature ou Correção.

Para cada **Feature** uma nova branch deve ser criada com base no último commit da Devel. O nome da branch deve seguir o modelo: **UC_[NomeDoCasoDeUsoEmCamelCase]**
  
Para branches de **Correção** de algum defeito ou configuração de ferramentas, estas deverão seguir o seguinte padrão de nomenclatura: **FIX_[NomeDaCorrecaoOuConfiguracao]**

Quando uma feature ou correção estiver terminada deverá ser feito um Pull Request para a Devel, se e apenas se a build no [TravisCI](https://travis-ci.org/fga-gpp-mds/2017.2-QueroCultura) estiver com o status passing e a análise de saúde do código feita pelo [Landscape](https://landscape.io/github/fga-gpp-mds/2017.2-QueroCultura) for maior que 70%. O pull request deve ser então aceito por outro membro que não tenha trabalhado naquela branch.
</p>

## Conflitos
Se um pull request causar algum tipo de conflito, deve ser resolvido primeiro pela equipe que desenvolveu o que está causando conflito, e então deve ser refeito o pedido para avaliação do merge.

## Integração Contínua
TravisCI vai estar criando Builds e testando nosso projeto e commits do Github, se algum teste falhar ou seu código não seguir a Stylesheet (pep8), o build do seu commit irá falhar e ele não será mergeado na devel até estar resolvido.