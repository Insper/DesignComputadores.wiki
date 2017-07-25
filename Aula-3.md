<a name="inicio"></a>

## Objetivos:

1.  Rever lógica sequencial a partir do uso de Templates do Quartus.
2.  Visualização RTL.
3.  Usar projeto hierárquico (Instanciar) em VHDL.

## Conteúdo:
*   [Implementação de Flip Flop tipo D](#flip-flop);
*   [Implementação de registrador](#registrador);
*   [Projeto hierárquico](#projHierarquico).

Ir para o [fim do documento](#fimDocumento) e referências.

<a name="flip-flop"></a>
## Implementações:
### 1) Flip-Flop em VHDL.
Iremos implementar um flip-flop tipo D como mostrado na figura abaixo:

![Imagem do Flip-Flop](imagensComponentes/FF_D.png)

**Antes de iniciar a descrição do flip-flop:**

-   Crie um novo projeto no Quartus e monte o esqueleto do código:
    -   Bibliotecas;
    -   Entidade;
    -   Arquitetura.
-   Remova a declaração **generic**.
-   Adicione o template de registrador na arquitetura:
    -   Insert Template > VHDL > Logic > Registers > Basic Positive Edge Register.

>    Neste ponto, temos a [estrutura][flipflopD] do programa montada. Inspecione o código, e leia os comentários, para reconhecer os blocos construtivos.

**Personalização do código:**

Entidade:

-   Crie nomes para os sinais de entrada e saída;
-   Para ambos, utilizaremos o tipo **STD_LOGIC**.

Arquitetura:

*   Acertar os nomes das entradas e saídas de acordo com o definido na entidade.
*   Como é um circuito sequencial, a lista de sensibilidade do **process()** não deve possuir todos os sinais de entrada:
    *   Neste caso, essa lista usa somente o sinal **clock**:
        *   Ou seja, quando houver uma transição do **clock**, o processo será ativado.
*   O **process()** será ativado tanto na transição subida como na de descida do clock:
    -   Ele executará, sequencialmente, o código dentro do bloco **begin / end process**:
        -   Que contém o comando **if**.
    -   Esse comando **if**, seleciona qual a borda do **clock** que queremos utilizar:
```vhd
		if (rising_edge(<clock_signal>))   -- borda de subida.

		if (falling_edge(<clock_signal>))  -- borda de descida.
```

Neste caso, na ocorrência da borda de subida, serão executados os comandos dentro do **if**:

-   Que devem atribuir às saídas o valor da entrada naquele momento (ou seu inverso).

<!---
O código final deverá ser parecido com [este][codigoFFD].
-->

**Compilação:**

[Compile][compilacao] o circuito e verifique o circuito resultante com o  [RTL Viewer][rtlViewer]. Ele deve ser parecido com [este][rtlFFD].

**Simulação:**

Para testar o flip-flop, precisaremos de:

-   Sinal de *`clock`*;
-   Sinal de entrada de dados.

Inicie uma [simulação][simulacaoVWF] e crie esses vetores de teste. Faça com que o sinal de entrada mude aleatoriamente em relação à mudança do *`clock`*.

Verifique o resultado da sua simulação. Como referência, veja os resultados desta [simulação][simulFFD].
***
<a name="registrador"></a>

### 2) Registrador em VHDL.
Queremos implementar o registrador de 8 bits mostrado abaixo:

![Imagem do Registrador](imagensComponentes/registrador8bitsPCFS.png)

Para criar um registrador, inicialmente, criaremos o esqueleto do circuito:

-   Crie um novo arquivo com o nome *`registrador`*;
-   Adicione esse arquivo ao projeto.
-   Adicione ao arquivo a biblioteca IEEE e a cláusula de uso para: *`ieee.std_logic_1164.all`*;
-   Crie uma entidade chamada *`registrador`* ;
-   Crie uma arquitetura chamada *`comportamento`*;
-   Defina a [*Top Level Entry*][topLevelEntity] para a entidade desse arquivo;

>    É importante usar o nome *`registrador`* para o arquivo e entidade, pois reutilizaremos esse arquivo no projeto hierárquico.

**Personalização do código:**

**Entidade:**

A largura de dados do registrador será definida com:

-   O tipo de dados da biblioteca **IEEE**: ***std_logic_vector***;
-   A declaração *`generic`*:
    -   Para obter um código reutilizável e reconfigurável através da definição da largura de dados.

No nosso caso, definiremos a largura de dados do registrador em 8 bits.

Também adicionaremos um sinal de habilitação (Enable) e outro de reinicialização (Reset).

<!--
O código da *`Entity`* será similar a [este código][entidadeRegistrador].
-->
**Arquitetura:**

O funcionamento do registrador, definido dentro da *Architecture*, será feito com:

-   O template *`Basic Positive Edge Register with Asynchronous Reset and Clock Enable`*.
-   Portanto, insira esse *template* dentro da *`architecture`*:

O funcionamento é similar ao flip flop tipo D, porém, a atualização da saída é executada para o vetor todo.

Lembre que o *reset* deve ser feito em todo o vetor. Para tanto, utilize o comando:

-   DOUT <= (OTHERS => '0');

Ele faz com que todos os bits do registrador, na quantidade definida no parâmetro *`generic`*, recebam a atribuição do nível lógico '0'.

[Compile][compilacao] o circuito e verifique, com o [RTL Viewer][rtlViewer], se o resultado da compilação foi o [desejado][rtlREG].

**Simulação:**

Para testar o registrador, precisaremos de:

-   Sinal de *clock*;
-   Sinal de entrada de dados com a largura definida no *`generic`*.

Na simulação, como foi definida a largura de 8 bits para o registrador, o vetor de teste pode ser agrupado em 8 bits e exibido em hexadecimal. Veja uma opção para fazer o [vetor de estímulos][vetorREG].

Verifique o [resultado][simulREG] da simulação.

<a name="projHierarquico"></a>
### 3) Criação de um projeto hierárquico:

É a modularização dos blocos funcionais (em VHDL), onde:

-   Cada bloco funcional possui um arquivo com a sua descrição.
-   A utilização dessas funções, dentro do projeto, é feita através da instanciação dentro de um arquivo hierarquicamente superior.
-   Um bloco funcional pode instanciar outros blocos na sua construção.

Isso cria uma pirâmide de arquivos que definem os níveis de abstração do projeto. O arquivo de mais alta hierárquia é chamado de  *`top-level`*.

É possível a utilização de blocos funcionais em outras linguagens HDL:

-   Nesse caso, precisará ser feita a declaração e instanciação através de um *`Component`*:
    -   Verifique a sintaxe, e a diferença entre declarar e instanciar um *`Component`*, nos *templates* dos Quartus.

Por outro lado, se esses blocos forem descritos em VHDL:

-   Poderá ser feita a instaciação direta da entidade (veja nos *templates* dos Quartus).

Dessa forma, cada função terá o seu arquivo particular e:

-   Se colocado no mesmo diretório que o *`top-lovel`*:
    -   A ligação entre os arquivos será automática.
-   Caso não estejam no mesmo diretório:
    -   Deve ser especificado o diretório com as funções na biblioteca do usuário:
        -   No menu: Assignments > Settings > Libraries.

Como exemplo, veja a página de suporte da [Intel][IntelHierarchicalDesign].

***
**Criação do projeto:**

*   [Crie o arquivo inicial][recursosQuartus] chamado de pipelineCircuit;

*   [Adicione ao projeto][adicionarArqProjeto];

*   Adicione a biblioteca *`IEEE`* e a cláusula de uso (*`ieee.std_logic_1164.all`*)  através da [biblioteca de modelos][bibliotecaTemplates];

*   Adicione a entidade através da [biblioteca de modelos][bibliotecaTemplates];

*   Nomeie essa entidade como: pipelineCircuit;

*   Configure o *`generic`* dessa *`entity`*:

```vhd
MAX_BIT : natural := 8
```

*   Configure o *`port`* dessa *`entity`*:
```vhd
DIN : in std_logic_vector(MAX_BIT-1 downto 0);
DOUT : out std_logic_vector(MAX_BIT-1 downto 0);
ENABLE : in std_logic := '1';
CLK,RST : in std_logic);
```

*   Salve o arquivo;

*   Insira a arquitetura através da [biblioteca de modelos][bibliotecaTemplates];

*   Defina a [*Top Level Entry*][topLevelEntity] para a entidade desse arquivo;

*   Entre o *`architecture`* e o *`begin`* dessa *`entity`*, crie dois *`signals`*
 do tipo *std\_logic\_vector(MAX_BIT-1 downto 0)*:
```vhd
signal DOUT_REG1 : std_logic_vector(MAX_BIT-1 downto 0);
signal DIN_REG2  : std_logic_vector(MAX_BIT-1 downto 0);
```

*   Dentro do *`begin`* da *`architecture`* dessa *`entity`*, [instancie][instanciacao] dois *`Components`* do tipo *`registrador`* e configure o *`port map`*:

```vhd
registradorEntrada : entity work.registrador port map (DIN, DOUT_REG1, ENABLE, CLK, RST);
registradorSaida   : entity work.registrador port map (DIN_REG2, DOUT, ENABLE, CLK, RST);
```

*   Faça a conexão entre os dois registradores:

```vhd
DIN_DOUT2 <= DIN_DOUT(3 downto 0) & DIN_DOUT(7 downto 4);
```

O resultado deverá ser similar a [este código][codigoPipeline].

**Compilação:**

[Compile][compilacao] o circuito.

**Verificação:**

A verificação, com o [RTL Viewer][rtlViewer], deve levar em consideração a conexão feita entre os registradores.

**Simulação:**

A [simulação][simulacaoVWF] é parecida com a utilizada para o registrador:

-   Adicione os sinais que deseja observar. Neste caso, todos.
-   Crie o sinal de clock.
-   Faça um vetor de entrada, de 8 bits, com incremento automático e início em 0xF8.
-   Mude a exibição dos dados para hexadecimal, no vetor de entrada e no de saída.
-   Crie o sinal de reset com atuação no inicio da simulação e em outros pontos.
-   Crie o sinal de habilitação habilitado no início da simulação de durante a simulação mude para desabilitado por um período superior ao da variação do contador de entrada.

Os sinais de estimulo devem ficar parecidos com os mostrados nesta [imagem][vetoresPipeline].

Execute a simulação e verifique a relação entre os sinais de entrada, saída e controle.

<!--- TODO colocar avaliações do aprendizado, talvez pelo blackboard  -->

***
<br><br>

**Referências:**

[Página com links][linksUteis] de referências sobre VHDL, Quartus, etc ...

***

<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!--
######### (inicio dos links) ##########
#######################################
########### Links Internos ############
--->

[flipflopD]:  ./_esqueletoFlipFlopTipoD

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[bibliotecaTemplates]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[simulacaoVWF]: ./_simulacao

[instanciacao]: ./_recursosQuartus#instanciacao

[declaracao]: ./_recursosQuartus#declaracao

[topLevelEntity]: ./_recursosQuartus#configurar-a-top-level-entity

[compilacao]: ./_compilarProjetoQuartus

[rtlViewer]: ./_rtlViewerQuartus

[codigoPipeline]: ./_pipeline

[rtlFFD]: ./_flipFlopTipoD#esquema-rtl-do-flip-flop-do-c%C3%B3digo-acima

[simulFFD]: ./_simulacaoFFD

[simulREG]: ./_simulacaoRegistrador

[rtlREG]: ./_rtlRegistrador

[vetorREG]: ./_simulacaoConfigRegistrador

[vetoresPipeline]: ./_simulacaoConfigPipeline

[linksUteis]: ./Links-Úteis

[IntelHierarchicalDesign]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html

<!---
#######################################
###########Links Externos##############
####################################### --->

<!---
[novoProjeto]: ./_criarProjetoQuartus
[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates
[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse
[entidadeRegistrador]: ./_entidadeRegistrador
[inserirTemplateEscolhido]: ./_recursosQuartus#inserir-o-template-escolhido
[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse
[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse
[concurrentStatements]: ./_recursosQuartus#concurrentStatements

fim
--->
