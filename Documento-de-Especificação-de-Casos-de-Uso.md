## Documento de especificações de casos de uso

## Histórico de Revisão
-------------------------
Data|Versão|Descrição|Autor(es) 
---- |----------------------- |--------------------|-----------
25/08/2017 | 1 | Abertura do Documento | Caio Oliveira de Moraes,	Cleber José de Castro Júnior, Iago Neres Oliveira, Igor Guimarães Veludo,	Lucas Pereira de Andrade Macêdo,	Lucas Siqueira Rodrigues, Matheus Rodrigues do Nascimento.
3/09/2017 | 1.1| UC01 | Lucas Siqueira Rodrigues
3/09/2017 | 1.2| UC02 | Caio Oliveira de Moraes
3/04/2017 | 1.3| UC03 | Cleber José de Castro Júnior

## UC01: Visualizar o mapa em tempo real
-----------------------------------------
**Descrição:** Este caso de uso permite ao usuário visualizar o mapa do brasil interagindo com novas atualizações.

**Ator Principal:** Cidadão.

**Pré Condições:** Sem pré condições.

**Fluxo Principal:** Este caso de uso é iniciado quando o cidadão abre a pagina principal da aplicação em seu navegador web.
  
**Fluxo alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de exceção:** Se não for estabelecido uma conexão com a internet a pagina não será inicializada.

## UC02: Atualizar dados brutos do sistema
-----------------------------------------

**Descrição:** Neste caso o sistema irá obter dados da API do Ministério da Cultura para a API do QueroCultura. 

**Atores Pricipais:** Sistema.

**Pré Condição:** Conexão com API da plataforma mapas culturais.

**Fluxo Principal:** Estabelecer conexão com API dos mapas culturais .

**Fluxo Secundário:** Não há.

**Pós Condição:** Dados Atualizados

## UC03: Atualizar dados refinados
--------------------

**Descrição:** Este caso de uso permite ao sistema atualizar os dados que foram refinados.

**Ator Principal:** Sistema.

**Pré Condições:** Dados refinados devem estar prontos para serem atualizados.

**Fluxo Principal:** Este caso de uso se inicia quando um novo dado refinado torna-se disponível para o sistema.

**Fluxo de Alternativo:** Este caso de uso não possui fluxo alternativo.

**Fluxo de Exceção:** Se não for estabelecido conexão com a rede, não serão atualizados os dados.

**Pós Condições:** Dados refinados atualizados.
