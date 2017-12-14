.[[images/sprint-images/sprint6/metrics_sprint6.png]]

* Com a implementação do metabase por completo, boa parte do código Python foi removido da aplicação, que era responsável pelo cálculo dos indicadores e agora é apenas linkado utilizando embedding do metabase. Essa remoção em massa de código, aumentou nossa cobertura de testes de forma extrema.
* Nesta sprint houve a substituição do indicador GPA por Manutenibilidade na ferramenta Code Climate, onde nosso gpa de 3.5 virou manutenibilidade F, porém não sabemos o que este valor significa. 
* Outro problema inesperado nesta sprint é a morte da ferramenta Landscape, nenhuma build nova da aplicação é analisada, ficando travada no último valor inclusive em outros repositórios, não sabemos se irá voltar.