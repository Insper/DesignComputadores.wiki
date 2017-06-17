<a name="inicioDocumento"></a>
# VHDL Básico #

>**Baseado no livro Free Range VHDL, de 2013, escrito por Bryan Mealy e Fabrizio Tappero.**

[Ir para o fim do documento](#fimDocumento).

**Conteúdo:**
-   [Regras de Ouro do VHDL](#regras-de-ouro-do-vhdl);
-   [Invariantes do VHDL](#invariantes-do-vhdl);
-   [Unidades de projeto](#unidades-de-projeto);
-   [Entidades](#entidades);
-   [Arquiteturas](#arquiteturas);
-   [Sinais e Variáveis](#sinais-e-variáveis);
-   [Estilos usados nas Arquiteturas](#estilos-usados-nas-arquiteturas);
***
## Regras de Ouro do VHDL: ##
*   VHDL é uma descrição, ou projeto, do hardware e não uma programação dele.
    *   As linhas de código não são executadas sequencialmente com exeção de algumas construções da linguagem.
    *   As linhas de código serão executadas simultaneamente.
*   Deve-se possuir uma visão de como o circuito final será.
    *   Se ele for muito complexo, use uma divisão em blocos menores até chegar às unidades construtivas básicas.

***
## Invariantes do VHDL: ##

-   Não distingue maiúscas de minúsculas (case insensitive).
-   Não é sensível as espaços e tabulações.
-   Comentários iniciam com dois sinais de menos: `--`.
-   O uso de parenteses nas operações é uma boa prática. Apesar de existir precedência entre as operações, o uso de parenteses aumenta a legibilidade.
-   Os comandos VHDL terminam com ponto e vírgula: `;`.
-   O comando _if_ necessita que:
    -   Cada _if_ deve ter os seus correspondentes comandos: _then_  e _end if;_.
    -   No caso do _else if_, no VHDL, ele é chamado de _elsif_.
-   Os comandos _case_ e _loop_ possuem um comando de término:
    -   O _end case_ e o _end loop_.
-   Os identificadores são os nomes dados às variáveis, sinais, portas, entre outros.
    -   Eles não podem limite de comprimento.
    -   Esses nomes só podem utilizar uma combinação dos seguintes conjuntos de caracteres:
        -   Letras (A-Z e a-z);
        -   Números (0-9);
        -   O caractere de sublinhado: "\_".
    -   Os identificadores precisam iniciar com uma letra.
    -   Eles não podem terminar com o caractere de sublinhado. E não podem usar dois caracteres de sublinhado consecutivos.

-   Existe um conjunto de [palarvas reservadas](#tabelaPalavrasReservadas) que não podem ser utilizadas como identificadores.
***
## Unidades de projeto: ##
O VHDL utiliza uma abstração do tipo "caixa-preta" com uma estrutura hierárquica que permite:
-   Agrupar unidades funcionais básicas para criar um circuito mais complexo e:
    -   Disponibilizar seu uso através de uma interface desse módulo;
    -   Que esconde os detalhes do circuito que executa a funcionalidade desejada (a caixa-preta).
-   A cada nível hierárquico agrupam-se:
    -   Mais módulos e cria-se um circuito cada vez mais complexo;
    -   Que será disponibilizado, para o nível superior, através de uma nova interface de uso (ou seja, um novo módulo, mais complexo, composto de módulos mais simples).
-   Variar a quantidade de detalhes disponíveis a cada nível hierárquico.

Essa abordagem permite:
-   Reutilizar o código criado anteriormente pelos projetistas;
-   Facilitar a compreenção do circuito através da análise da interligação dos módulos (nomeados adequadamente). O que é mais simples do que analisar o circuito com uma grande quantidade de portas lógicas interligadas.  

**Principais elementos de projeto:**

Os principais elementos de projeto da linguagem VHDL são:
-   Entidades (`entity`);
-   Arquiteturas (`architecture`);
-   Configurações (`configuration`);
-   Pacotes (`package`). Juntamente com corpos de pacotes (`package bodies`).

Os dois blocos construtivos de qualquer circuito em VHDL são:
-   A entidade (`entity`), que descreve os pinos de acesso à "caixa-preta". Ou seja, a interface de uso do circuito.
-   A arquitetura (`architecture`), que descreve o funcionamento interno do circuito definido pela entidade correspondente.

![Estrutura Básica](imagensVHDL/VHDL1-Wikipedia.png)

#### Entidades: ####
As entidades podem ser correlacionadas com o encapsulamento de um chip, onde temos os pinos de entrada, saída e eventualmente bidirecionais.

A construção mínima da entidade deve possuir uma seção declarativa, chamada de `port();`. Nela são definidos os nomes dos pinos, sua direção, o tipo de dados relacionado a ele e, opcionalmente, um valor de inicialização.

Além da seção `port();` pode existir uma seção chamada de `generic();`, onde são definidos parâmetros configuráveis em tempo de compilação.

Essa seção simula a passagem de argumentos que serão utilizados na compilação. Pode-se definir, por exemplo, o número de _bits_ utilizados como entrada ou saída daquele módulo. Em tempo de execução a parametrização não pode ser alterada, já que os circuitos foram criados na compilação. Lembre que estamos criando circuitos e não executando uma rotina de programa.

Os [tipos de dados](#tiposDados) que existem na linguagem VHDL estão definidos em uma seção mais à frente.

![Entidade](imagensVHDL/entidade.png)

# <<<<< _PAREI AQUI_ >>>>> #

Para criar um módulo simples, falar das bibliotecas e use

**Estrutura básica:**

```vhdl
-- A library clause declares a name as a library.  It
-- does not create the library; it simply forward declares
-- it.
library <library_name>;
```

```vhdl
-- Use clauses import declarations into the current scope.
-- If more than one use clause imports the same name into the
-- the same scope, none of the names are imported.

-- Import all the declarations in a package
use <library_name>.<package_name>.all;

-- Import a specific declaration from a package
use <library_name>.<package_name>.<object_name>;

-- Import a specific entity from a library
use <library_name>.<entity_name>;

-- Import from the work library.  The work library is an alias
-- for the library containing the current design unit.
use work.<package_name>.all;

-- Commonly imported packages:
	-- STD_LOGIC and STD_LOGIC_VECTOR types, and relevant functions
	use ieee.std_logic_1164.all;

	-- SIGNED and UNSIGNED types, and relevant functions
	use ieee.numeric_std.all;
```

```vhdl
entity <entity_name> is
	generic
	(
		<name>	: <type>  :=	<default_value>;
		<name>	: <type>  :=	<default_value>
	);

	port
	(
		-- Input ports
    -- "in" indica que é uma porta de entrada. O valor de inicialização é opcional.
		<name>	: in  <type>;  
		<name>	: in  <type> := <default_value>;  

		-- Inout ports
    -- "inout" indica que é uma porta bidirecional. Não existe valor de inicialização.
		<name>	: inout <type>;

		-- Output ports
    -- "out" indica que é uma porta de saída. O valor de inicialização é opcional.
		<name>	: out <type>;
		<name>	: out <type> := <default_value>
	);
end <entity_name> ;   -- Também pode ser utilizado: "end entity";
```

**Exemplos:**




Define as entradas e saídas do circuito, ou seja, sua interface.
São os sinais que os circuitos externos a essa `Entity` utilizam para interagir com ela.






#### Arquiteturas: ####
Descreve o funcionamento do circuito.
Um mesmo circuito pode ser implementado com diferentes modelos de funcionamento:

*   Data\-Flow (fluxo de dados):
*   Behavioral (comportamental):
*   Structural (estrutural):
*   Híbrido:

```vhdl
-- Library Clause(s) (optional)
-- Use Clause(s) (optional)

architecture <arch_name> of <entity_name> is

	-- Declarations (optional)

begin

	-- Process Statement (optional)

	-- Concurrent Procedure Call (optional)

	-- Concurrent Signal Assignment (optional)

	-- Conditional Signal Assignment (optional)

	-- Selected Signal Assignment (optional)

	-- Component Instantiation Statement (optional)

	-- Generate Statement (optional)

end architecture;

```


#### Sinais e Variáveis: ####

***
### Estilos usados nas Arquiteturas: ###

#### Comportamental: ####

#### Fluxo de Dados: ####

#### Estrutural?????: ####

#### Comando `Process`: ####

***
### Operadores VHDL: ###

***
### Objetos de Dados: ###
<a name="tiposDados"></a>
***
### Laços: ###


### Generics ###

### Generate if ###

#### Bibliotecas: ####




***
<a name="tabelaPalavrasReservadas"></a>
### Palavras Reservadas: ###
São identificadores reservados da linguagem VHDL.
Possuem propósito especial e não devem ser utilizadas para declarar identificadores no código sendo escrito.

| Palavra  | Utilização |  
|--|---|
| abs | Operador. Valor absoluto do operando à direita. Não usa: () |
| access | Usado para definir um tipo de acesso, um ponteiro |
| after | Especifica um atraso |
| alias | Criar outro nome para um identificador existente |
| all | Desreferencia o que precede o .all |
| and | Operador lógico "e". Operandos ficam à esquerda e direita |
| architecture | Unidade de projeto |
| array | Usado para definir um array, vetor ou matriz |
| assert | Verificação do programa feita por ele mesmo |
| attribute | Usado para declarar atributos de funções |
| begin | Início de um trecho definido por begin/end |
| block | Início de uma estrutura de bloco |
| body | Utilizado na declaração de pacote: "package body" |
| buffer | Um modo de um sinal |
| bus | Um modo de um sinal, pode ter vários sinais internos |
| case | Parte do comando case |
| component | Inicia a definição de um componente |
| configuration | Uma unidade de projeto primária |
| constant | Declara que um identificador é somente de leitura |
| disconnect | Condição de um sinal |
| downto | Indica um intervalo decrescente: 31 downto 0 |
| else | Parte do comando "if" |
| elsif | Parte do comando "if" |
| end | Parte de muitos comandos, pode ser seguido por palavra reservada ou identificador |
| entity | Uma unidade de projeto primária |
| exit | Instrução sequencial, usada em laços |
| file | Usado para declarar um arquivo |
| for | Início de um comando de laço |
| function | Inicia declaração e corpo de uma função |
| generate | Fazer cópias, possivelmente usando um parâmetro |
| generic | Introduz uma parte genérica de uma declaração |
| group | Coleção de tipos que podem receber um atributo |
| guarded | Causa uma espera até que um sinal mude de Falso para Verdadeiro |
| if | Usado no comando "if" |
| impure | Uma função impura é suposta como tendo efeitos colaterais |
| in | Indica um parâmetro de entrada |
| inertial | Característica de um sinal |
| inout | Indica que um parâmetro é de entrada e saída |
| is | Usado como um conectivo em várias declarações |
| label | Nome de atributo usado como especificação de entidade |
| library | Designa um nome de biblioteca |
| linkage | Um modo para uma porta, usado como buffer e inout |
| literal | Usado na declaração de atributo de grupos |
| loop | Instrução sequencial: loop ... end loop; |
| map | Usado para mapear parâmetros, como no _port map_ |
| mod | Operador. Módulo do operando à esquerda pelo operando da direita |
| nand | Operador. "NAND" entre operandos da esquerda e direita |
| new | Aloca memória e retorna ponteiro de acesso |
| next | Instrução sequencial, usada em laços (loop) |
| nor | Operador. "NOR" de operandos à esquerda e direita |
| not | Operador. complemento de operando à direita |
| null | Pode ser uma instrução sequencial que não faz nada ou um valor |
| of | Usado em declarações de tipo: nome "of" TIPO; |
| on | Usado como um conectivo em várias declarações |
| open | Trabalhar com arquivo |
| or | Operador. "OU" lógico entre operandos da esquerda e direita |
| others | Preencher os dados faltantes, pode até ser todos |
| out | Indica que um que é uma saída |
| package | Uma unidade de projeto contendo subprogramas, funções, componentes, etc... Também pode ser: package body |
| port | Definição de interface. Também pode ser: port map |
| postponed | Faz o "process" esperar por todos os processos não adiados |
| procedure | Um procedimento de programação |
| process | Define o código sequencial ou concorrente a ser executado |
| pure | Uma função pura pode não ter efeitos secundários |
| range | Utilizado nas definições de tipo: range 1 to 10; |
| record | Define um novo tipo de registro |
| register | Modificador de parâmetro do sinal |
| reject | Cláusula no mecanismo de atraso (delay). Deve ser seguido por um valor de tempo |
| rem | Operador. Resto da divisão do operando da esquerda pelo da direita |
| report | Instrução e cláusula utilizada na instrução "assert". Envia uma "string" para a saída |
| return | Declaração usada em procedimento ou função |
| rol | Operando da esquerda é rotacionado à esquerda o total de vezes indicado no operando da direita |
| ror | Operando da esquerda é rotacionado à direita o total de vezes indicado no operando da direita |
| select | Instrução de seleção para atribuição de valor a um sinal |
| severity | Utilizado com o "assert" e "report" |
| signal | Declaração de que um objeto é um sinal |
| shared | Usado para declarar objetos compartilhados |
| sla | Operador. Operando da esquerda sofre deslocamento aritmético para a esquerda o total de vezes indicado no operando da direita |
| sll | Operador. Operando da esquerda sofre deslocamento lógico para a esquerda o total de vezes indicado no operando da direita |
| sra | Operador. Operando da esquerda sofre deslocamento aritmético para a direita o total de vezes indicado no operando da direita |
| srl | Operador. Operando da esquerda sofre deslocamento lógico para a direita o total de vezes indicado no operando da direita |
| subtype | Declaração que restringe um tipo existente |
| then | Parte do teste de condição "if" |
| to | Indicador intermediário de um intervalo: range 1 to 10 |
| transport | Característica do sinal |
| type | Declaração para criar um novo tipo |
| unaffected | Indica, dentro de uma condicional, que um sinal não deve ser receber um novo valor |
| units | Usado para definir novos tipos de unidades |
| until | Usado na instrução "wait" |
| use | Define a utilização de um pacote para a unidade de projeto atual |
| variable | Declaração de que um objeto é uma variável |
| wait | Instrução sequencial. Também é usada na instrução "case" |
| when | Usado para escolhas na instrução "case" e outras |
| while | Tipo da instrução "loop" |
| with | Usado na instrução "select" para definir o sinal usado na seleção |
| xnor | Operador. "XNOR" entre operandos da esquerda e direita |
| xor | Operador. "XOR" entre operandos da esquerda e direita |

<a name="fimDocumento"></a>
[Ir para o início do documento](#inicioDocumento).
