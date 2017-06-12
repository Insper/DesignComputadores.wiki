<a name="inicio"></a>

## Objetivos:

1.  Rever lógica sequencial a partir do uso de Templates do Quartus.
2.  Usar Template do Quartus.
3.  Visualização RTL.
4.  Usar projeto hierárquico (Instanciar) em VHDL.

## Conteúdo:
*   [Implementação de Flip Flop tipo D](#1-flip-flop-em-vhdl);
*   [Implementação de registrador](#2-registrador-em-vhdl);
*   [Projeto hierárquico](#projHierarquico).

[Ir para o fim do documento](#fimDocumento).

## Implementações:
Crie um [novo projeto][novoProjeto], que será utilizado em todas as implementações a seguir, com o nome de revisaoLogicaSequencial.


>*   Três dicas para facilitar a organização e reutilização de código:
>     -   Use um arquivo para cada Entidade/Arquitetura(s);
>     -   Organize os blocos funcionais e tente manter as funções relacionadas em uma entidade;
>     -   Para os blocos que podem ser reutilizados em outros projetos, tente mantê-los em sua própria entidade.


## 1) Flip-Flop em VHDL.
Iremos implementar o flip-flop tipo D mostrado na figura abaixo:

![Imagem do Flip-Flop](imagensComponentes/FF_D.png)

**Adicionar arquivo ao projeto:**
-   [Crie o arquivo inicial][recursosQuartus] com o nome: flipFlopCircuit.
-   [Adicione esse arquivo ao projeto][adicionarArqProjeto].

**Estrutura do código:**

**Utilizaremos os modelos VHDL, disponíveis na opção [Insert Template][bibliotecaTemplates], para criar a estrutura do código:**

-   Adicione uma cláusula de biblioteca ([*Library Clause*][clausulaBiblioteca]) com o nome da biblioteca definido para *`IEEE`*.
-   Defina o que irá usar dessa biblioteca ([*Use Clause*][clausulaUse]): *`ieee.std_logic_1164.all`*.
-   Crie uma entidade ([*Entity*][entidade]) com o nome: *`flip_flop`*.
-   Modifique a cláusula *`end`* para *`end entity`*.
-   Crie uma arquitetura ([*Architecture*][arquitetura]), para essa entidade, com o nome: *`comportamento`*.
-   Modifique a cláusula *`end`* para *`end architecture`*.

**Ainda com os modelos do VHDL, criaremos o funcionamento da arquitetura:**

-   Com o cursor na primeira linha após o *begin* do *architecture*;
-   Insira o código do flip-flop:
    -   Insert Template > VHDL > Logic > Registers > Basic Positive Edge Register.

>Neste ponto, temos a [estrutura][flipflopD] do programa montada. Inspecione o código, e leia os comentários, para reconhecer os blocos construtivos.

**Personalização do código:**

A personalização possui os seguintes passos:

*   Definir a interface do circuito (suas portas de entrada e saída):
    *   Precisamos de duas entradas do tipo **STD_LOGIC**: clock e dado;
    *   E duas saídas do tipo **STD_LOGIC** : Q e Qbarra (Qbarra é opcional);
    *   Não temos nenhuma porta bidirecional.

*   Definir o funcionamento da arquitetura usando a interface definida:
    *   O comando **process()** possui uma lista de sensibilidade que deve conter os sinais que ativam o processo no evento da sua transição de estado:
        *   Neste caso, essa lista usa somente o sinal **clock**.
    *   Quando o **process()** é ativado, tanto na subida como descida do clock, ele executará o código dentro do bloco **begin / end process**.
        *   O comando **if**, dentro desse bloco, define qual a borda do clock que queremos utilizar:

```vhd
		if (rising_edge(<clock_signal>))

		if (falling_edge(<clock_signal>))
```

Assim, na ocorrência da borda de subida, devemos atualizar as saídas:

*   Q <= dado;
*   Qbarra <= NOT(dado);

O código final deverá ser parecido com [este][codigoFFD].

**Compilação:**

Antes de compilar, devemos definir que somente o arquivo atual será compilado. Isso é feito definindo a [Top-Level Entity][topLevelEntity]  para a entidade que testaremos. Neste caso: *`flip_flop`*.

[Compile][compilacao] o circuito.

Para verificar o circuito resultante da compilação utilize o [RTL Viewer][rtlViewer]. O resultado deve ser parecido com [este][rtlFFD].

**Simulação:**

Para testar o flip-flop, precisaremos de:
-   Sinal de *`clock`*;
-   Sinal de entrada de dados.

Inicie uma [simulação][simulacaoVWF] e crie esses vetores de teste. Faça com que o sinal de entrada mude aleatoriamente em relação à mudança do *`clock`*.

Verifique o resultado da sua simulação. Como referência, veja os resultados desta [simulação][simulFFD].
***
## 2) Registrador em VHDL.
Queremos implementar o registrador de 8 bits mostrado abaixo:

![Imagem do Registrador](imagensComponentes/registrador8bitsPCFS.png)

Para criar um registrador, inicialmente, criaremos o esqueleto do circuito:

-   [Crie um novo arquivo][recursosQuartus]  com o nome *`registrador`*;
-   [Adicione][adicionarArqProjeto] esse arquivo ao projeto.
-   Adicione ao arquivo a [biblioteca IEEE][clausulaBiblioteca] e a [cláusula de uso][clausulaUse] para: *`ieee.std_logic_1164.all`*;
-   Crie uma [*Entity*][entidade] chamada *`registrador`* ;
-   Crie uma [*Architecture*][arquitetura] chamada *`comportamento`*;
-   Defina a [*Top Level Entry*][topLevelEntity] para a entidade desse arquivo;

**Personalização do código:**

**Entity:**

Para descrever a interface do *`registrador`*, a sua *`Entity`*, usaremos o tipo de dados da biblioteca **IEEE**: ***std_logic_vector***. Assim, tanto a entrada quanto a saída do registrador serão um vetor.

Além disso, para obter um código reconfigurável, utilizaremos a configuração  *`generic`*, dentro da *`Entity`*, para definir a largura de dados do registrador (utilizaremos 8 bits):
```vhd
    generic (
        MAX_BIT : natural := 8
    );
```

Também adicionaremos um sinal de habilitação (Enable) e outro de reinicialização (Reset).

O código da *`Entity`* será similar a [este código][entidadeRegistrador].

**Architecture:**

O funcionamento do registrador, definido dentro da *Architecture*, será feito com o [Template][bibliotecaTemplates] *`Basic Positive Edge Register with Asynchronous Reset and Clock Enable`*. Portanto, [insira esse Template][inserirTemplateEscolhido] dentro da *`Architecture`*:

O funcionamento é similar ao flip flop tipo D, porém, a atualização da saída é executada para o vetor todo.

Lembre que o reset deve ser feito em todo o vetor. Para tanto, utilize o comando:

-   DOUT <= (OTHERS => '0');

Ele faz com que todos os bits do registrador, na quantidade definida no generics, recebam a atribuição do nível lógico '0'.

[Compile][compilacao] o circuito e verifique, com o [RTL Viewer][rtlViewer], se o resultado da compilação foi o [desejado][rtlREG].

**Simulação:**

Para testar o registrador, precisaremos de:
-   Sinal de clock;
-   Sinal de entrada de dados com a largura definida no *`generic`*.

Inicie uma [simulação][simulacaoVWF].

Como foi definida a largura, de 8 bits, para o registrador, o vetor de teste pode ser agrupado em 8 bits e exibido em hexadecimal.

Veja uma opção para fazer o [vetor de estímulos][vetorREG].

Verifique o [resultado][simulREG] da simulação.

<a name="projHierarquico"></a>
## 3) Criação de um projeto hierárquico:

O projeto hierárquico é a modularização das funções lógicas em VHDL e a utilização de dessas funções dentro do projeto.
Para criar a hierarquia, utiliza-se um arquivo, o  *`top-level`*, para instanciar as funções lógicas (com a [instância][instanciacao] de um *`Component`* dentro da *`architecture`*) e interligar essas funções da forma desejada.
Na instância (e na declaração) do *`Component`* é feita a definição das portas da função sendo utilizada.

>Existe uma diferença entre [instanciar][instanciacao] um *`Component`* e [declarar][declaracao] um *`Component`*. Veja a diferença nos referidos templates.

Cada função terá o seu arquivo particular e, se colocado no mesmo diretório que o *`top-lovel`*, a ligação entre os arquivos será automática. Caso não estejam no mesmo diretório, deve ser especificado o diretório com as funções na biblioteca do usuário (no menu: Assignments > Settings > Libraries).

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
<br><br><br>

**Referências:**

[Suporte da Intel (Altera) para VHDL][intelVHDLSupport].

[VHDL Language Reference Guide][renertaVHDLRefGuide]

[VHDL Tutorial: Learn by Example][VHDL-LearnByExample]

[Intel Design Examples][designExamplesIntel]

[VHDL Tutorial (site da Elsevier)][VHDLTutorialElsevier]

[Livro (open source) sobre VHDL][freeRangeVHDL]

[Referência Rápida VHDL](./_vhdlBasico)

***

<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!---
######### (inicio dos links) ##########
#######################################
########### Links Internos ############
--->

[flipflopD]:  ./_esqueletoFlipFlopTipoD

[novoProjeto]: ./_criarProjetoQuartus

[codigoFFD]:  ./_flipFlopTipoD

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[bibliotecaTemplates]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse

<!--- [concurrentStatements]: ./_recursosQuartus#concurrentStatements --->

[inserirTemplateEscolhido]: ./_recursosQuartus#inserir-o-template-escolhido

[simulacaoVWF]: ./_simulacao

[instanciacao]: ./_recursosQuartus#instanciacao

[declaracao]: ./_recursosQuartus#declaracao

[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse

[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse

[topLevelEntity]: ./_recursosQuartus#configurar-a-top-level-entity

[compilacao]: ./_compilarProjetoQuartus

[rtlViewer]: ./_rtlViewerQuartus

[entidadeRegistrador]: ./_entidadeRegistrador

[codigoPipeline]: ./_pipeline

[rtlFFD]: ./_flipFlopTipoD#esquema-rtl-do-flip-flop-do-c%C3%B3digo-acima

[simulFFD]: ./_simulacaoFFD

[simulREG]: ./_simulacaoRegistrador

[rtlREG]: ./_rtlRegistrador

[vetorREG]: ./_simulacaoConfigRegistrador

[vetoresPipeline]: ./_simulacaoConfigPipeline
<!---
#######################################
###########Links Externos##############
####################################### --->

 [IntelHierarchicalDesign]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html

[intelVHDLSupport]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl.html#using

[renertaVHDLRefGuide]: http://vhdl.renerta.com

[VHDL-LearnByExample]: http://esd.cs.ucr.edu/labs/tutorial/

[designExamplesIntel]: https://www.altera.com/support/support-resources/design-examples.html

[VHDLTutorialElsevier]: http://booksite.elsevier.com/9780124077263/downloads/VHDL_Tutorials/vhdl-tutorial.pdf

[freeRangeVHDL]: http://github.com/fabriziotappero/Free-Range-VHDL-book
<!---
[CODptbr]: http://www.loja.elsevier.com.br/site/produtos/Detalhe-produto.aspx?tid=3919&seg=3&cat=274&tit=Organizacao%20e%20Projeto%20de%20Computadores%20-%204%20EDI%c3%87%c3%83O

//]: # (http://www.freerangefactory.org)
--->
