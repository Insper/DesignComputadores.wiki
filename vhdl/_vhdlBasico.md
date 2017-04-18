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
