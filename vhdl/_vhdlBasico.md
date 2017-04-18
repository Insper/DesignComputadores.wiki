<a name="inicioDocumento"></a>
# VHDL Básico #

>**Resumo do livro Free Range VHDL de 2013**
>**Escrito por Bryan Mealy e Fabrizio Tappero**

[Ir para o fim do documento](#fimDocumento).

***
### Regras de Ouro do VHDL: ###
* VHDL é uma descrição, ou projeto, do hardware e não uma programação dele.
	* As linhas de código não são executadas sequencialmente com exeção de algumas construções da linguagem.
	* As linhas de código serão executadas simultaneamente.
* Deve-se possuir uma visão de como o circuito final será.

***
### Invariantes do VHDL: ###

-  Não distingue maiúscas de minúsculas (not case sensitive);
-  Não é sensível as espaços e tabulações;
-  Comentários iniciam com dois sinais de menos: `--`;
-  O uso de parenteses nas operações é uma boa prática. Existe precedência entre as operações.
-  Os comandos VHDL terminam com ponto e vírgula: `;`;

***
### Unidades de projeto: ###


#### Bibliotecas: ####


#### Entidades: ####
Define as entradas e saídas do circuito, ou seja, sua interface.
São os sinais que os circuitos externos a essa `Entity`utilizam para interagir com ela.

**Estrutura básica:**




#### Arquiteturas: ####
Descreve o funcionamento do circuito.
Um mesmo circuito pode ser implementado com diferentes modelos de funcionamento:

* Data\-Flow (fluxo de dados):
* Behavioral (comportamental):
* Structural (estrutural):
* Híbrido:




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

***
### Laços: ###


***
### Palavras Reservadas: ###
São identificadores reservados da linguagem VHDL.
Possuem propósito especial e não devem ser utilizadas para declarar identificadores no código sendo escrito.


| Palavra  | Motivo   |  
|--|---|
| abs | operador, valor absoluto do operando à direita. Não precisa de (). |
| access | usado para definir um tipo de acesso, ponteiro |
| after | specifies a time after NOW |
| alias | create another name for an existing identifier |
| all | dereferences what precedes the .all |
| and | operador, logical "and" of left and right operands |
| architecture | architecture  a secondary design unit |
| array | define um array, vetor ou matriz |
| assert | used to have a program check on itself |
| attribute | used to declare attribute functions |
| begin | start of a  begin  end  pair |
| block | start of a block structure |
| body | designates a procedure body rather than declaration |
| buffer | a mode of a signal, holds a value |
| bus | a mode of a signal, can have multiple drivers |
| case | part of a case statement |
| component | starts the definition of a component |
| configuration | ation a primary design unit |
| constant | declares an identifier to be read only |
| disconnect | signal driver condition |
| downto | middle of a range  31 downto 0 |
| else | part of "if" statement, if cond then ... else ... end if; |
| elsif | part of "if" statement, if cond then ... elsif cond ... |
| end | part of many statements, may be followed by word and id |
| entity | a primary design unit |
| exit | sequential statement, used in loops |
| file | used to declare a file type |
| for | start of a for type loop statement |
| function | starts declaration and body of a function |
| generate | make copies, possibly using a parameter |
| generic | introduces generic part of a declaration |
| group | collection of types that can get an attribute |
| guarded | causes a wait until a signal changes from False to True |
| if | used in "if" statements |
| impure | an impure function is assumed to have side effects |
| in | indicates a parameter in only input, not changed |
| inertial | signal characteristic, holds a value |
| inout | indicates a parameter is used and computed in and out |
| is | used as a connective in various statements |
| label | used in attribute statement as entity specification |
| library | context clause, designates a simple library name |
| linkage | age       a mode for a port, used like buffer and inout |
| literal | used in attribute statement as entity specification |
| loop | sequential statement, loop ... end loop; |
| map | used to map actual parameters, as in  port map |
| mod | operador, left operand modulo right operand |
| nand | operador, "nand" of left and right operands |
| new | allocates memory and returns access pointer |
| next | sequential statement, used in loops |
| nor | operador, "nor" of left and right operands |
| not | operador, complement of right operand |
| null | sequential statement and a value |
| of | used in type declarations, of Real ; |
| on | used as a connective in various statements |
| open | initial file characteristic |
| or | operador, logical "or" of left and right operands |
| others | fill in missing, possibly all, data |
| out | indicates a parameter is computed and output |
| package | ackage       a design unit, also  package body |
| port | interface definition, also  port map |
| postponed | make process wait for all non postponed process to suspend |
| procedure | typical programming procedure |
| process | sequential or concurrent code to be executed |
| pure | a pure function may not have side effects |
| range | used in type definitions, range 1 to 10; |
| record | used to define a new record type |
| register | signal parameter modifier |
| reject | clause in delay mechanism, followed be a time |
| rem | operador, remainder of left operand divided by right op |
| report | statement and clause in assert statement, string output |
| return | statement in procedure or function |
| rol | operador, left operand rotated left by right operand |
| ror | operador, left operand rotated right by right operand |
| select | used in selected signal assignment statement |
| severity | used in assertion and reporting, followed by a severity |
| signal | declaration that an object is a signal |
| shared | used to declare shared objects |
| sla | operador, left operand shifted left arithmetic by right op |
| sll | operador, left operand shifted left logical by right op |
| sra | operador, left operand shifted right arithmetic by right |
| srl | operador, left operand shifted right logical by right op |
| subtype | declaration to restrict an existing type |
| then | part of  if condition then ... |
| to | middle of a range  1 to 10 |
| transport | signal characteristic |
| type | declaration to create a new type |
| unaffected | used in signal waveform |
| units | used to define new types of units |
| until | used in wait statement |
| use | make a package available to this design unit |
| variable | declaration that an object is a variable |
| wait | sequential statement, also used in case statement |
| when | used for choices in case and other statements |
| while | kind of loop statement |
| with | used in selected signal assignment statement           |
| xnor | operador, exclusive "nor" of left and right operands |
| xor | operador, exclusive "or" of left and right operands |




| Palavra  | Utilização |  
|--|---|
| abs | Operador, valor absoluto do operando direito. Não () necessário. |
| access | Usado para definir um tipo de acesso, um ponteiro |
| after | Especifica um tempo após NOW |
| alias | Criar outro nome para um identificador existente |
| all | Dereferences o que precede o .all |
| and | Operador, lógico "e" de operandos esquerdo e direito |
| architecture | Arquitetura uma unidade de design secundário |
| array | Usado para definir um array, vetor ou matriz |
| assert | Costumava ter uma verificação de programa em si mesma |
| attribute | Usado para declarar funções de atributo |
| begin | Início de um par de início final |
| block | Início de uma estrutura de bloco |
| body | Designa um corpo de procedimento em vez de declaração |
| buffer | Um modo de um sinal, mantém um valor |
| bus | Um modo de um sinal, pode ter vários drivers |
| case | Parte de uma declaração de caso |
| component | Inicia a definição de um componente |
| configuration | Uma unidade de projeto primária |
| constant | Declara que um identificador deve ser somente leitura |
| disconnect | Condição do driver de sinal |
| downto | Meio de um intervalo de 31 downto 0 |
| else | Parte da declaração "if", se cond então ... else ... end if; |
| elsif | Parte da declaração "if", se cond então ... elsif cond ... |
| end | Parte de muitas declarações, pode ser seguido por palavra e id |
| entity | Uma unidade de projeto primária |
| exit | Instrução seqüencial, usada em loops |
| file | Usado para declarar um tipo de arquivo |
| for | Início de uma instrução loop de tipo |
| function | Inicia declaração e corpo de uma função |
| generate | Fazer cópias, possivelmente usando um parâmetro |
| generic | Introduz uma parte genérica de uma declaração |
| group | Coleção de tipos que podem obter um atributo |
| guarded | Causa uma espera até que um sinal mude de Falso para Verdadeiro |
| if | Usado em declarações "if" |
| impure | Uma função impura é assumida como tendo efeitos colaterais |
| in | Indica um parâmetro somente na entrada, não alterado |
| inertial | Sinal, mantém um valor |
| inout | Indica que um parâmetro é usado e calculado dentro e fora |
| is | Usado como um conectivo em várias declarações |
| label | Usado na declaração de atributo como especificação de entidade |
| library | Contexto, designa um nome de biblioteca simples |
| linkage | Um modo para uma porta, usado como buffer e inout |
| literal | Usado na declaração de atributo como especificação de entidade |
| loop | Instrução seqüencial, loop ... loop final; |
| map | Usado para mapear os parâmetros reais, como no mapa de porta |
| mod | Operador, operando à esquerda modulo direito operando |
| nand | Operador, "nand" de operandos esquerdo e direito |
| new | Aloca memória e retorna ponteiro de acesso |
| next | Instrução seqüencial, usada em loops |
| nor | Operador ", nem" de operandos esquerdo e direito |
| not | Operador, complemento de operando à direita |
| null | Uma instrução seqüencial e um valor |
| of | Usado em declarações de tipo, de Real; |
| on | Usado como um conectivo em várias declarações |
| open | Característica inicial do arquivo |
| or | Operador, lógico "ou" de operandos esquerdo e direito |
| others | Preencher os dados em falta, possivelmente todos |
| out | Indica que um parâmetro é calculado e |
| package | Ackage uma unidade de projeto, também pacote corpo |
| port | Definição de interface, também mapa de porta |
| postponed | Fazer o processo esperar por todos os processos não adiados para suspender |
| procedure | Procedimento de programação típico |
| process | Código sequencial ou concorrente a ser executado |
| pure | Uma função pura pode não ter efeitos secundários |
| range | Utilizado nas definições de tipo, gama 1 a 10; |
| record | Usado para definir um novo tipo de registro |
| register | Modificador de parâmetro de sinal |
| reject | Cláusula no mecanismo de atraso, seguido ser um tempo |
| rem | Operador, restante do operando esquerdo dividido por |
| report | Instrução e cláusula na instrução assert, saída de string |
| return | Declaração em procedimento ou função |
| rol | Operando esquerdo operado à esquerda pelo operando à direita |
| ror | Operando esquerdo operado à direita pelo operando à direita |
| select | Usado na instrução de atribuição de sinal selecionada |
| severity | Utilizado na afirmação e no relato, seguido de uma |
| signal | Declaração de que um objeto é um sinal |
| shared | Usado para declarar objetos compartilhados |
| sla | Operador, operando esquerdo deslocado aritmética esquerda por op direito |
| sll | Operador, operando esquerdo deslocado esquerdo lógico por direito op |
| sra | Operador, operando à esquerda deslocado aritmética direita por direito |
| srl | Operador, operando esquerdo deslocado direito lógico por direito op |
| subtype | Declaração para restringir um tipo existente |
| then | Parte de se condição então ... |
| to | Meio de um intervalo de 1 a 10 |
| transport | Característica do sinal |
| type | Declaração para criar um novo tipo |
| unaffected | Usado na forma de onda do sinal |
| units | Usado para definir novos tipos de unidades |
| until | Usado na instrução de espera |
| use | Disponibilizar um pacote para esta unidade de projeto |
| variable | Declaração de que um objeto é uma variável |
| wait | Instrução seqüencial, também usada na instrução caso |
| when | Usado para escolhas no caso e outras declarações |
| while | Tipo de instrução loop |
| with | Usado na instrução de atribuição de sinal selecionada |
| xnor | Operador, exclusivo "nem" de operandos esquerdo e direito |
| xor | Operador, exclusivo "ou" de operandos esquerdo e direito |

<a name="fimDocumento"></a>
[Ir para o início do documento](#inicioDocumento).
