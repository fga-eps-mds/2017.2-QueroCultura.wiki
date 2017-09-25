__## Histórico de Revisão
-------------------------
Data|Versão|Descrição |Autor(es) 
---- |----------------------- |--------------------|-----------
25/08/2017 | 1 | Abertura do Documento | Caio Oliveira de Moraes,	Cleber José de Castro Júnior, Iago Neres Oliveira, Igor Guimarães Veludo,	Lucas Pereira de Andrade Macêdo,	Lucas Siqueira Rodrigues, Matheus Rodrigues do Nascimento.
03/09/2017 | 1.1 | UC01 | Lucas Siqueira Rodrigues
03/09/2017 | 1.2 | UC02 | Caio Oliveira de Moraes
03/09/2017 | 1.3 | UC03 | Cleber José de Castro Júnior
04/09/2017 | 1.4 | UC04 | Lucas Pereira de Andrade Macêdo
04/09/2017 | 1.5 | Correção do UC02 | Caio Oliveira de Moraes
05/09/2017 | 1.6 | UC05, UC06, UC07, UC08, UC09, UC10, UC11, UC12, UC13 | Matheus Rodrigues
06/09/2017 | 1.7 | Atualizando UC01, UC03 | Cleber José de Castro Júnior
06/09/2017 | 1.8 | Atualização UC05, UC06, UC07, UC08, UC09, UC10, UC11, UC12, UC13 | Matheus Rodrigues
07/09/2017 | 1.9 | Atualização UC02 | Iago Neres Oliveira
08/09/2017 | 2.0 | Adição do sumário | Cleber José de Castro Júnior
10/09/2017 | 2.1 | Adição UC14 | Caio Oliveira de Moraes
11/09/2017 | 2.2 | Atualização UC14 | Matheus rodrigues do Nascimento
11/09/2017 | 2.3 | Adição das Referências Bibliográficas e atualização do sumário | Lucas Pereira de Andrade Macêdo
23/09/2017 | 2.4 | Alterações nos fluxos de exceção | Lucas Siqueira Rodrigues
24/09/2017 | 2.5 | Alterações no UC02 | Lucas Siqueira Rodrigues


## Sumário
1. [**UC01: Visualizar o mapa de atualizações culturais em tempo real**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc01-visualizar-o-mapa-de-atualiza%C3%A7%C3%B5es-culturais-em-tempo-real)
2. [**UC02: Requisitar dados brutos para o sistema**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc02-requisitar-dados-brutos-para-o-sistema)
3. [**UC03: Atualizar dados refinados**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc03-atualizar-dados-refinados)
4. [**UC04: Compartilhar indicadores em redes sociais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc04-compartilhar-indicadores-em-redes-sociais)
5. [**UC05: Visualizar indicadores de Projetos culturais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc05-visualizar-indicadores-de-projetos-culturais)
6. [**UC06: Visualizar indicadores de Pontos de Cultura**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc06-visualizar-indicadores-de-pontos-de-cultura)
7. [**UC07: Visualizar indicadores de Eventos**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc07-visualizar-indicadores-de-eventos)
8. [**UC08: Visualizar indicadores de Museus**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc08-visualizar-indicadores-de-museus)
9. [**UC09: Visualizar indicadores de Bibliotecas**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc09-visualizar-indicadores-de-bibliotecas)
10. [**UC10: Visualizar indicadores de Agentes Culturais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc10-visualizar-indicadores-de-agentes-culturais)
11. [**UC11: Visualizar indicadores nacionais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc11-visualizar-indicadores-nacionais)
12. [**UC12: Visualizar indicadores estaduais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc12-visualizar-indicadores-estaduais)
13. [**UC13: Visualizar indicadores municipais**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc13-visualizar-indicadores-municipais)
14. [**UC14: Visualizar indicadores mistos**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc14-visualizar-indicadores-mistos)
15. [**Referências Bibliográficas**](https://github.com/fga-gpp-mds/2017.2-QueroCultura/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#15-refer%C3%AAncias-bibliogr%C3%A1ficas)


## UC01: Visualizar o mapa de atualizações culturais em tempo real
-----------------------------------------
**Descrição:** Este caso de uso permite ao usuário visualizar o mapa do Brasil, com interações de acordo com as atualizações em tempo real de informações culturais.

**Ator Principal:** Cidadão.

**Pré Condições:** Conexão com a internet.

**Fluxo Principal:** Este caso de uso é iniciado quando o cidadão abre a pagina principal da aplicação em seu navegador web.

> - **1.** A aplicação exibe informações atualizadas em tempo real.
  
**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC02: Requisitar dados brutos para o sistema
-----------------------------------------

**Descrição:** Neste caso de uso, o sistema irá requisitar dados da API QueroCultura.

**Ator Principal:** Sistema.

**Pré Condições:** Conexão com API da plataforma mapas culturais.

**Fluxo Principal:** Este caso de uso é iniciado durante as atualizações dos dados refinados do sistema.

> - **1.** O sistema se conecta com a API do Mapas Culturais.[FE]
> - **2.** - O sistema faz a requisição dos dados necessários para geração ou atualização de dados refinados do sistema.
> - **3.** - Retorna para o sistema os dados de resposta da requisição.
> - **4.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há.

**Fluxo de Exceção:** Se o sistema não conseguir se conectar a nenhuma API.
> - **1.** Retornará um erro de conexão. 

**Pós Condição:** Dados Atualizados

## UC03: Atualizar dados refinados
--------------------

**Descrição:** Este caso de uso permite ao sistema atualizar os dados que foram refinados com fundamentos na base de dados do QueroCultura.

**Ator Principal:** Sistema.

**Pré Condições:** Deve-se estar conectado á internet e o banco de dados do QueroCultura deve ter sido atualizado.

**Fluxo Principal:** Este caso de uso se inicia quando um novo dado refinado torna-se disponível para o sistema.

> - **1.** O sistema requere da API do Mapas Culturais os dados que serão refinados.
> - **2.** - O caso de uso é encerrado.

**Fluxo de Alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo de exceção..

**Pós Condição:** Dados refinados atualizados.

## UC04: Compartilhar indicadores em redes sociais
-----------------------------------------
**Descrição:** Este caso de uso permite ao usuário compartilhar os indicadores culturais fornecidos pela aplicação em suas redes sociais.

**Ator Principal:** Cidadão.

**Pré Condições:** A tela de visualização do indicador deve ter sido carregada.

**Fluxo Principal:** Este caso de uso é iniciado quando o cidadão clica no botão "Compartilhar" na tela de visualização do indicador que ele deseja compartilhar.

> - **1.** O sistema abre um modal de compartilhamento em redes sociais. [FA]
> - **2.** O cidadão clica sobre o ícone da rede social que deseja usar para compartilhar o indicador cultural. [FA]
> - **3.** O sistema abre uma nova guia ou aba redirecionando o cidadão para página da rede social já preparada para compartilhar o indicador cultural.[FE]
> - **4.** O modal é fechado e o caso de uso é encerrado.
  
**Fluxo alternativo:**
 
> - **1.** O cidadão clica no botão "X" ou "Fechar" do modal ou clica fora da área de tela que o modal ocupa.
> - **2.** O sistema vai para o passo 4 do fluxo principal.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC05: Visualizar indicadores de Projetos culturais
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores de projetos culturais.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Projetos".

**Fluxo principal:** Este caso se inicia quando o usuário clica na aba "Projetos", localizado abaixo do nome da aplicação.

> - **1.** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2.** - Um indicador é selecionado.
> - **3.** - O indicador selecionado é apresentado na tela.
> - **4.** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC06: Visualizar indicadores de Pontos de Cultura
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores de pontos de cultura.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Espaços" e selecionado a opção "Pontos de cultura", no menu dropdown.

**Fluxo principal:** Este caso se inicia quando o usuário clica na aba "Pontos de cultura", localizado no menu dropdown de "Espaços".

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC07: Visualizar indicadores de Eventos
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores relacionados aos eventos culturais.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Eventos".

**Fluxo principal:** Este caso se inicia quando o usuário clica na aba "Eventos", localizado abaixo do nome da aplicação.

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC08: Visualizar indicadores de Museus
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores relacionados aos museus.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Espaços" e selecionado a opção "Museus" do menu dropdown.

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Museus", localizado no menu dropdown "Espaços".

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC09: Visualizar indicadores de Bibliotecas
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores relacionados ás bibliotecas.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deve ter clicado na aba "Espaços" e selecionado a opção "Bibliotecas", no menu dropdown.

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Bibliotecas", localizado no menu dropdown "Espaços".

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC10: Visualizar indicadores de Agentes Culturais
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores relacionados aos agentes.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Agentes Culturais".

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Agentes Culturais", localizado abaixo do nome da aplicação.

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC11: Visualizar indicadores nacionais
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores nacionais.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Indicadores Nacionais".

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Indicadores Nacionais", localizado abaixo do nome da aplicação.

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC12: Visualizar indicadores estaduais
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores estaduais.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Indicadores Estaduais".

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Indicadores Estaduais", localizado abaixo do nome da aplicação.

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC13: Visualizar indicadores municipais
-----------------------------------------

**Descrição:** Este caso de uso permite ao cidadão visualizar os indicadores municipais.

**Ator principal:** Cidadão.

**Pré Condições:** O usuário deverá ter clicado na aba "Indicadores Municipais".

**Fluxo principal:** Este caso se inicia quando o usuário clica na opção "Indicadores Municipais", localizado abaixo do nome da aplicação.

> - **1** - O sistema abre uma nova guia ou aba que mostrará as opções de indicadores, para visualização.
> - **2** - Um indicador é selecionado.
> - **3** - O indicador selecionado é apresentado na tela.
> - **4** - O caso de uso é encerrado.

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## UC14: Visualizar indicadores mistos
---
**Descrição:** Este caso permite que o usuário visualize indicadores relacionados ás combinações de categorias.

**Ator Principal:** Cidadão.

**Fluxo Principal:** O fluxo começa quando o usuário clica na aba de indicadores mistos.
> - **1.** O sistema abre uma nova guia ou aba que mostrará as opções de categorias combinadas, para visualização.
> - **2.**  O indicador é selecionado.
> - **3.** O indicador é apresentado na tela.  
> - **4.** O caso de uso é encerrado.  

**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Não há fluxo de exceção.

## 15. Referências Bibliográficas:
-------------------------
> Artefato - Documento de Casos de Uso.
Disponível em: < https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki/Especifica%C3%A7%C3%A3o-de-caso-de-uso >
Acesso em: 3 de setembro de 2017.
