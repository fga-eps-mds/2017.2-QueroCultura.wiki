# Política de Git

## Commits
* Commits devem ser feitos em inglês
* Devem ser simples de entender, títulos curtos e simples.
* Iniciar com Letras Maiúsculas.
* Devem começar com um verbo no infinitivo dizendo o que aquele commit faz. Ex: "Create new home Screen"

## Branches
Temos duas branches importantes, Devel e Master. Nenhuma dessas deve ser commitada diretamente pelo time de desenvolvimento de nenhuma Feature.  
  
Para cada Feature uma nova branch deve ser criada com base no último commit da Devel. O nome da branch deve seguir o modelo: UC_[NomeDoCasoDeUsoEmCamelCase]  
  
Quando a feature estiver terminada e a build no TravisCI estiver marcada com OK, um pull request deve ser criado para a Devel e aceito por outro membro que não tenha trabalhado naquela feature.

## Conflitos
Se um pull request causar algum tipo de conflito, deve ser resolvido primeiro, então um novo pull request deve ser criado.

## Integração Contínua
TravisCI vai estar criando Builds e testando nosso projeto e commits do Github, se algum teste falhar ou seu código não seguir a Stylesheet (pep8), o build do seu commit irá falhar e ele não será mergeado na devel até estar resolvido.