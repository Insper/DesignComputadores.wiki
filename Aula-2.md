## Objetivos:

1.  Rever lógica sequencial a partir do uso de Templates do Quartus.
2.  Usar Template do Quartus.
3.  Visualização RTL.
4.  Usar projeto hierárquico (Instanciar) em VHDL.

[Ir para o fim do documento](#fimDocumento).

### Recursos do Quartus Prime Lite que utilizaremos:

#### Criar um novo arquivo:
-   Menu File > Design Files > VHDL File;
-   Com esse novo arquivo selecionado:
    -   Menu File > Save As;
    -   Nomeie o arquivo e salve.

#### Adicionar um arquivo ao projeto:
-   Com esse arquivo selecionado:
    -   Menu Project > Add Current File to Project.
#### Configurar a Top Level Entity:
-   Selecione o arquivo que possui a entidade desejada e:
    -   Vá ao Menu Project > Set as Top Level Entity.
-   Ou, vá em:
    -   Menu Assignments > Settings > General > Top-Level Entity;
    -   E escolha a Top-Level Entity desejada.
#### Acessar a biblioteca de modelos (Templates):
-   Clique com o botão esquerdo do mouse no editor de texto e escolha:
    -   Insert Template.
-   Ou, vá em Menu Edit:
    -   Insert Template.
#### Escolher os templates de interesse:
**Na tela de Insert Template > VHDL:**

- Em Constructs > Design Units, veja a sintaxe para:
	- Library Clause;
	- Use Clause;
	- Entity;
	- Architecture.
<a name="declaracao"></a>
- Em Constructs > Declarations, veja a sintaxe para:
	- Signal Declaration;
	- Variable Declaration;
	- Constant Declaration;
	- Component Declaration.
	
- Em Constructs > Concurrent Statements, veja a sintaxe para:
	- Combinational Process;
	- Sequencial Process.
<a name="instanciacao"></a>
- Em Constructs > Concurrent Statements > Instances, veja a sintaxe para:
	- Component Instantiation;
	- Direct Entity Instantiation;
	- Direct Entity Instantiation w/ Architecture.

- Em Constructs > Sequential Statements, veja a sintaxe para:
	- If Statement.

- Em Constructs > Expressions, veja a sintaxe para:
	- Unary Operators;
	- Binary Operators.

- Em Logic > Registers, veja a sintaxe para:
	- Basic Positive Edge Register;
	- Basic Positive Edge Register with Asynchronous Reset and Clock Enable;
	- Full-Featured Positive Edge Register with All Secondary Signals.

#### Inserir o template escolhido:
-   Com o cursor na posição do arquivo onde deseja inserir o template:
    -   Escolha o template desejado e no canto direito inferior da tela de templates, pressione o Insert.

## Implementações:
Crie um novo projeto, que será utilizado em todas as implementações a seguir, com o nome de revisaoLogicaSequencial:
* [Os passos estão na atividade anterior.][AULA1] 
>* Três dicas para facilitar a organização e reutilização de código:\
>        -- Use um arquivo para cada Entidade/Arquitetura(s);\
>        -- Organize os blocos funcionais e tente manter as funções relacionadas em uma entidade;\
>        -- Para os blocos que podem ser reutilizados em outros projetos, tente mantê-los em sua própria entidade. 

***
## 1) Flip-Flop em VHDL.

#### Adicionar arquivo ao projeto:
- Crie o arquivo inicial com o nome: flipFlopCircuit. Adicione esse arquivo ao projeto.

## Estrutura do código: 
[//]: #({#estruturaCodigo})

**Utilizaremos os modelos VHDL, disponíveis na opção Insert Template, para criar a estrutura do código:**

- Adicione uma cláusula de biblioteca (***Library Clause***) com o nome da biblioteca definido para *IEEE*.
-   Defina o que irá usar dessa biblioteca (***Use Clause***): *ieee.std_logic_1164.all*.
-   Crie uma entidade (***Entity***) com o nome: *flip_flop*.
-   Modifique a cláusula *end* para *end entity.*
-   Crie uma arquitetura (***Architecture***), para essa entidade, com o nome: *comportamento*.
-   Modifique a cláusula *end* para *end architecture.*



**Ainda com os modelos do VHDL, criaremos o funcionamento da arquitetura:**

-   Com o cursor na primeira linha após o *begin* do *architecture*;
-   Insira o código do flip-flop: Insert Template > VHDL > Logic > Registers > Basic Positive Edge Register.

> Neste ponto, temos a [estrutura][flipflopD] do programa montada. Inspecione o código, e leia os comentários, para reconhecer os blocos construtivos.

## Personalização do código:

**A personalização possui os seguintes passos:**

* Definir a interface do circuito (suas portas de entrada e saída):
    *   Precisamos de duas entradas do tipo **STD_LOGIC**: clock e dado;
    *   E duas saídas do tipo **STD_LOGIC** : Q e Qbarra (Qbarra é opcional);
    *   Não temos nenhuma porta bidirecional.

* Definir o funcionamento da arquitetura usando a interface definida:
    * O comando **process()** possui uma lista de sensibilidade que deve conter os sinais que ativam o processo no evento da sua transição de estado:
         * Neste caso, essa lista usa somente o sinal **_clock_**.
    *   Quando o **process()** é ativado, tanto na subida como descida do clock, ele executará o código dentro do bloco **begin / end process**. 
        * O comando **if**, dentro desse bloco, define qual a borda do clock que queremos utilizar:
		      **if (rising_edge(<clock_signal>))** ou **if (falling_edge(<clock_signal>))**
    *   Assim, na ocorrência da borda de subida, devemos atualizar as saídas:
        *   Q <= dado;
        *   Qbarra <= NOT(dado);

O código final deverá ser do tipo:
```vhd
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity flip_flop is
port 
(
    -- Input ports
    dado: in STD_LOGIC;
    clock: in STD_LOGIC; -- := <default_value>;
    -- Output ports
    Q: out STD_LOGIC;
    Qbarra : out STD_LOGIC);
end flip_flop;

architecture comportamento of flip_flop is
-- Declarations (optional)
begin
    -- Update the variable only when updates are enabled
    process(clock)
    begin
        if (rising_edge(clock)) then
            Q <= dado;
            Qbarra <= NOT(dado);
        end if;
    end process;
end comportamento;
```
## Compilação:

Antes de compilar, devemos definir que somente o arquivo atual será compilado. Isso é feito [definindo a Top-Level Entity para](#configurar-a-top-level-entity)  para a entidade que testaremos. Neste caso: *flip_flop*. 


Utilize o *Start Analysis & Synthesis* para compilar o projeto.

> **Start Analysis & Synthesis**: Analisa o projeto procurando por erros de sintaxe e semântica. Faz a extração da netlist e cria um banco de dados com todos arquivos do projeto. Sintetiza e faz o mapeamento da tecnologia para a lógica existente no projeto.

>**Start Analysis & Elaboration**: Analisa o projeto procurando por erros de sintaxe e semântica. Após a execução é possível utilizar o RTL Viewer e navegar pelos arquivos no Project Navigator. 

<a name="rtlviewer"></a>**Para verificar o circuito resultante da compilação, use:**

- Tools > Net List Viewers > RTL Viewer

## Simulação: 
**Inicie uma simulação e crie os vetores de teste:**

- File > New > Verification/Debugging Files > University Program VWF

Para testar o flip-flop, precisaremos de:
- Sinal de clock;
- Sinal de entrada de dados.

[Veja, na Aula 1, os detalhes sobre como criar a simulação.][A1simulacao]

#### Resultado da simulação:

**Colocar os resultados aqui:**

***
## 2) Registrador em VHDL.

Para criar um registrador, inicialmente, criaremos o esqueleto do circuito:

- [Crie um novo arquivo](#criar-um-novo-arquivo) com o nome *registrador*;
- [Adicione](#adicionar-um-arquivo-ao-projeto) ao projeto.
- Adicione ao arquivo a [biblioteca IEEE](#escolher-os-templates-de-interesse) e a clausula de uso para: *ieee.std_logic_1164.all*;
- [Crie uma *Entity*](#escolher-os-templates-de-interesse) chamada **registrador** ;
- [Crie uma *Architecture*](#escolher-os-templates-de-interesse) chamada **comportamento**;
- [Defina a Top Level Entry](#configurar-a-top-level-entity) para a entidade desse arquivo;

## Personalização do código:

### Entity: ###

Para descrever a interface do **registrador**, a sua *Entity*, usaremos o tipo de dados da biblioteca **IEEE**: ***std_logic_vector***. Assim, tanto a entrada quanto a saída do registrador serão um vetor.
 
Além disso, para obter um código reconfigurável, utilizaremos a configuração  **generic**, dentro da *Entity*, para definir a largura de dados do registrador.

Também adicionaremos um sinal de habilitação (Enable) e outro de reinicialização (Reset).

O código da *Entity* será similar ao código abaixo:

```vhd
entity registrador is
generic (
    MAX_BIT : natural := 8
);
port (DIN : in std_logic_vector(MAX_BIT-1 downto 0);
     DOUT : out std_logic_vector(MAX_BIT-1 downto 0);
     ENABLE : in std_logic;
     CLK, RESET : in std_logic); 
end registrador;
```

### Architecture: ###

O funcionamento do registrador, definido dentro da *Architecture*, será feito com o [Template](#escolher-os-templates-de-interesse): *Basic Positive Edge Register with Asynchronous Reset and Clock Enable*. Portanto, [insira esse Template](#inserir-o-template-escolhido) dentro da *Architecture*:

O funcionamento é similar ao flip flop tipo D, porém, a atualização da saída é executada para o vetor todo.

```vhd
architecture comportamento of registrador is
 begin
     process(CLK,RESET)
     begin
         -- reset ativo em ALTO
         if RESET = '1' then
            --DOUT <= "00000000";
	    DOUT <= (others => '0');
         -- ativo na subida do CLK
         elsif CLK'event and CLK = '1' then
             if ENABLE='1' then
                 DOUT <= DIN;
             else
                 null;
             end if;
         end if;
     end process;
 end architecture
```
Compilação:

Verifique se o [resultado](#rtlviewer) da compilação foi o desejado.

## Simulação: 
**Inicie uma simulação e crie os vetores de teste:**

- File > New > Verification/Debugging Files > University Program VWF

Para testar o registrador, precisaremos de:
- Sinal de clock;
- Sinal de entrada de dados com a largura definida no *generic*.

[Veja, na Aula 1, os detalhes sobre como criar a simulação.][A1simulacao]

Como o registrador será de 8 bits, o vetor de teste pode ser agrupado em 8 bits e exibido em hexadecimal.



#### Resultado da simulação:

**Colocar os resultados aqui:**


## 3) Criação de um projeto hierárquico:

O projeto hierárquico é a modularização das funções lógicas em VHDL e a utilização de dessas funções dentro do projeto. Para criar a hierarquia, utiliza-se um arquivo, o  *top-level*, para instanciar as funções lógicas (com a [instância de um Component](#instanciacao) dentro da architecture) e interligar essas funções da forma desejada. Na instância (e na declaração) do *Component* é feita a definição das portas da função sendo utilizada. 

>Existe uma diferença entre [instanciar](#instanciacao) um *Component* e [declarar](#declaracao) um *Component*. Veja a dirferença nos referidos templates.

Cada função terá o seu arquivo particular e, se colocado no mesmo diretório que o *top-lovel*, a ligação entre os arquivos será automática. Caso não estejam no mesmo diretório, deve ser especificado o didretório com as funções na biblioteca do usuário (no menu: Assignments > Settings > Libraries).

Como exemplo, veja a página de suporte da [Intel][IntelHierarchicalDesign].

***
**Criação do projeto:**

* [Crie o arquivo inicial](#criar-um-novo-arquivo) chamado de pipelineCircuit;

* [Adicione ao projeto](#adicionar-um-arquivo-ao-projeto);

* Adicione a biblioteca *IEEE* e a cláusula de uso (*ieee.std_logic_1164.all*)  através da [biblioteca de modelos](#acessar-a-biblioteca-de-modelos-templates);

* Adicione a entitade através da [biblioteca de modelos](#acessar-a-biblioteca-de-modelos-templates);

* Nomeie essa entidade como: pipelineCircuit;

* Configure o *generic* dessa *entity*:
	* MAX_BIT : natural := 8
	
*  Configure o *port* dessa *entity*:
	*  DIN : in std_logic_vector(MAX_BIT-1 downto 0);
	*  DOUT : out std_logic_vector(MAX_BIT-1 downto 0);
	*  ENABLE : in std_logic := '1';
	*  CLK,RST : in std_logic);
		  
* Salve o arquivo;

* Insira a arquitetura através da [biblioteca de modelos](#acessar-a-biblioteca-de-modelos-templates);

* [Defina a *Top Level Entry*](#configurar-a-top-level-entity) para a entidade desse arquivo;

* Entre o *architecture* e o *begin* dessa *entity*, crie dois *signals*
 do tipo *std\_logic\_vector*(MAX_BIT-1 downto 0):
	* signal DIN_DOUT : std_logic_vector(MAX_BIT-1 downto 0);
	* signal DIN_DOUT2: std_logic_vector(MAX_BIT-1 downto 0);
	 
* Dentro do *begin* da *architecture* dessa *entity*, [instancie dois Components](#instanciacao)  do tipo **registrador** e configure o *port map*:

	* reg1 : entity work.registrador port map (DIN, DIN_DOUT, ENABLE, CLK, RST);

```vhd
library IEEE; 
use IEEE.STD_LOGIC_1164.ALL;

entity pipelineCircuit is
	generic (
		MAX_BIT : natural := 8
	);
	port (DIN : in std_logic_vector(MAX_BIT-1 downto 0);
		  DOUT : out std_logic_vector(MAX_BIT-1 downto 0);
		  ENABLE : in std_logic := '1';
		  CLK,RST : in std_logic);
end entity;

architecture comportamento of pipelineCircuit is
	-- Declarations (optional)
	signal DIN_DOUT : std_logic_vector(MAX_BIT-1 downto 0);
	signal DIN_DOUT2: std_logic_vector(MAX_BIT-1 downto 0);
begin
	-- Component Instantiation Statement (optional)
	-- O mapa de portas precisa ser na mesma posição (ordem)
	--  da definição da entidade no arquivo dela:
	reg1 : entity work.registrador port map (DIN, DIN_DOUT, ENABLE, CLK, RST);
	reg2 : entity work.registrador port map (DIN_DOUT2, DOUT, ENABLE, CLK, RST);
	-- Conexão entre os registradores:
	DIN_DOUT2 <= DIN_DOUT(3 downto 0) & DIN_DOUT(7 downto 4);
end architecture;
```
## Compilação:

## Simulação:

***

Referências:

[Suporte da Intel (Altera) para VHDL][intelVHDLSupport].

[VHDL Language Reference Guide][renertaVHDLRefGuide]

[VHDL Tutorial: Learn by Example][VHDL-LearnByExample]

[Intel Design Examples][designExamplesIntel]

[VHDL Tutorial (site da Elsevier)][VHDLTutorialElsevier]

***

<a name="fimDocumento"></a> [Ir para o início do documento](#objetivos).

[//]: # (inicio dos links)

[AULA1]: https://github.com/Insper/DesignComputadores/wiki/Aula-1

[A1simulacao]: https://github.com/Insper/DesignComputadores/wiki/Aula-1#para-simular-o-circuito-crie-uma-nova-simula%C3%A7%C3%A3o

[A2estruturaCodigo]: https://github.com/Insper/DesignComputadores/wiki/Aula-2#estrutura-do-c%C3%B3digo-estruturacodigo

 [IntelHierarchicalDesign]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html
 
[intelVHDLSupport]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl.html#using

[renertaVHDLRefGuide]: http://vhdl.renerta.com

[VHDL-LearnByExample]: http://esd.cs.ucr.edu/labs/tutorial/

[designExamplesIntel]: https://www.altera.com/support/support-resources/design-examples.html

[VHDLTutorialElsevier]: http://booksite.elsevier.com/9780124077263/downloads/VHDL_Tutorials/vhdl-tutorial.pdf

[CODptbr]: http://www.loja.elsevier.com.br/site/produtos/Detalhe-produto.aspx?tid=3919&seg=3&cat=274&tit=Organizacao%20e%20Projeto%20de%20Computadores%20-%204%20EDI%c3%87%c3%83O

[flipflopD]: https://github.com/Insper/DesignComputadores/wiki/esqueletoFlipFlopTipoD#esqueleto-vhdl-de-um-flip-flop-tipo-d