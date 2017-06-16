<a name="inicioDocumento"></a>
# VHDL Básico #

>**Resumo do livro Free Range VHDL de 2013**
>**Escrito por Bryan Mealy e Fabrizio Tappero**

[Ir para o fim do documento](#fimDocumento).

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
O VHDL utiliza uma abstração do tipo caixa-preta com uma estrutura hierárquica que permite:
-   Agrupar unidades funcionais básicas para criar um circuito mais complexo e:
    -   Disponibilizar seu uso através de uma interface desse módulo;
    -   Que esconde os detalhes do circuito que executa a funcionalidade desejada (a caixa-preta).
-   A cada nível hierárquico agrupam-se:
    -   Mais módulos e cria-se um circuito cada vez mais complexo;
    -   Que será disponibilizado, para o nível superior, através de uma nova interface de uso (ou seja, um novo módulo, mais complexo, composto de módulos mais simples).
-   Variar a quantidade de detalhes disponíveis a cada nível hierárquico.

Essa abordagem permite:
-   Reutilizar o código criado anteriormente pelos projetistas;
-   Facilitar a compreenção do circuito através de análise da interligação dos blocos (nomeados adequadamente). Ao invés de analisar o circuito com uma grande quantidade de portas lógicas.  

Para isso, os dois principais blocos construtivos de qualquer circuito em VHDL são:
-   A entidade (`entity`), que descreve
-   A arquitetura (`architecture`), que descreve o funcionamento interno do


**PAREI AQUI**


"And here's to you, <span style="background-color:yellow">Mrs. Robinson</span>, Jesus loves you more than you will know."

#### Bibliotecas: ####


#### Entidades: ####
Define as entradas e saídas do circuito, ou seja, sua interface.
São os sinais que os circuitos externos a essa `Entity` utilizam para interagir com ela.

**Estrutura básica:**




#### Arquiteturas: ####
Descreve o funcionamento do circuito.
Um mesmo circuito pode ser implementado com diferentes modelos de funcionamento:

*   Data\-Flow (fluxo de dados):
*   Behavioral (comportamental):
*   Structural (estrutural):
*   Híbrido:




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


### Generics ###

### Generate if ###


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
