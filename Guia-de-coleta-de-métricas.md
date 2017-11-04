### Para a coleta de **Complexidade Ciclomática**, usa-se a ferramenta **Radon**:

* Instalação - `$ pip install radon --user`
* Utilização <br>
        1. Entrar na pasta do projeto, escolher a branch **devel** <br>
        2. Executar o radon: `$ radon cc -s -a .` <br>
       **OBS:** o ponto faz parte do comando <br>
        3. Anotar a complexidade média que aparece na última linha do output. Se a média estiver acima de A, verificar os arquivos com maior complexidade e anotar na planilha de métricas do drive. <br>
         [[images/radon.png]] <br>
        **OBS:** F, C, M, ao lado esquerdo de cada linha, significam respectivamente Função, Classe e Método. <br>

        4º - Para mais informações [Clique Aqui](http://radon.readthedocs.io/en/latest/commandline.html)
         
### Para a coleta de CLOC usa-se a ferramenta CLOC:

* Instalação - `$ sudo apt-get install cloc`
* Utilização - <br>
    
        1. Entrar na pasta do projeto, escolher a branch **devel**<br>
        2. Executar o cloc: `$ cloc .`<br>
       **OBS:** o ponto faz parte do comando<br>
         [[images/cloc.png]
        3. Anotar as a quantidade de linhas da linguagem **Python** e **JavaScript**, na coluna **code**.<br>
        4. Para mais informações [Clique Aqui](http://cloc.sourceforge.net/) 

