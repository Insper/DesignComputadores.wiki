<a name="inicioDocumento"></a>
# VHDL Básico #

>**Resumo do livro Free Range VHDL de 2013**
>**Escrito por Bryan Mealy e Fabrizio Tappero**

</br>
[Ir para o fim do documento](#fimDocumento).
</br>
***
### Regras de Ouro do VHDL: ###
* VHDL é uma descrição, ou projeto, do hardware e não uma programação dele.
	* As linhas de código não são executadas sequencialmente com exeção de algumas construções da linguagem.
	* As linhas de código serão executadas simultaneamente.
* Deve-se possuir uma visão de como o circuito final será.
	* 
 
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

abs
access
after
alias
all
and
architecture
array
assert
attribute

begin
block
body
buffer
bus

case
component
configuration
constant

disconnect
downto

else
elsif
end
entity
exit

file
for
function

generate
generic
group
guarded

if
impure
in
inertial
inout
is

label
library
linkage
literal
loop

map
mod

nand
new
next
nor
not
null

of
on
open
or
others
out

package
port
postponed
procedure
process
pure

range
record
register
reject
rem
report
return
rol
ror

select
severity
signal
shared
sla
sll
sra
srl
subtype

then
to
transport
type

unaffected
units
until
use

variable

wait
when
while
with

xnor
xor 

<a name="fimDocumento"></a> [Ir para o início do documento](#inicioDocumento).