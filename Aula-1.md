Objetivo:

Usaremos o Quartus Prime Lite para:

-   Criar diagramas esquemáticos (circuitos) das portas lógicas:

<!-- -->

-   -   Da porta AND;
    -   Da porta OR;
    -   Da porta NOT;
    -   Circuito combinacional envolvendo as portas acima.

-   Simular o funcionamento desses circuitos.

-   Analisar o código VHDL criado a partir desses circuitos
    esquemáticos:

    -   E inferir a sua sintaxe.

Criar projeto no Quartus Prime Lite:

-   Menu File:

    -   New Project Wizard.

-   Se aparecer a tela informativa:

    -   Next;.

-   Definir:

    -   O diretório do projeto;
    -   O nome do projeto;
    -   Qual é o “Top-Level Design” (o main da linguagem C).

-   Project Type:

    -   Empty Project.

-   Add Files:

    -   Next.

-   Family, Device & Board Settings:

    -   Cyclone IV E;
    -   EP4CE22F17C6 (a FPGA da placa DE0-nano).

-   EDA Tool Settings:

    -   Next.

-   Summary:

    -   Finish.

Criar o diagrama lógico do circuito:

-   Menu File:

    -   New:

        -   Block Diagram/Schematic File.

-   Na tela de edição que foi aberta:

    -   Use o simbolo da porta AND para abrir a biblioteca.
![Edição de Diagrama](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaEdicaoDiagrama.png)

-   No navegador da biblioteca:

    -   Primitives:

        -   Logic:

            -   and2;
            -   OK.

![](Pictures/10000201000004B8000002B10AEE2720.png){width="16.702cm"
height="9.525cm"}

Editar as entradas e saídas do circuito:

-   []{#anchor}Na tela de edição:

    -   Use o simbolo “In”:

        -   Selecione como entrada:

            -   Insira os pinos de entrada;

        -   Selecione como saída:

            -   Insira os pinos de saída.

![](Pictures/10000201000002D8000000AE3391B140.png){width="17cm"
height="4.064cm"}

-   Modifique os nomes dos sinais de entrada e de saída:

    -   Com duplo clique nos nomes atuais:

        -   []{#anchor-1}Mude para Entrada\_1;
        -   Mude para Entrada\_2;
        -   Mude para Saida;

![](Pictures/1000020100000275000000F8869AD8AB.png){width="16.641cm"
height="6.56cm"}

Para simular é preciso compilar o circuito:

-   Clique no ícone 'Start Compilation'[]{#anchor-2}:

    -   E aguarde a finalização do processo;
    -   E verifique se ocorreu algum erro.

![](Pictures/10000201000002D8000000AE0B489BC0.png){width="17cm"
height="4.064cm"}

[]{#anchor-3}Para simular o circuito, crie uma nova simulação:

[]{#anchor-4}

-   ![](Pictures/100002010000012C0000022072C2BB24.png){width="7.047cm"
    height="12.778cm"}Menu File:

    -   New:

        -   Verification/Debug Files:

            -   University Program VWF;
            -   OK.

-   Abrirá uma nova tela com o simulador:

    -   []{#anchor-5}Simulation Waveform Editor.

A tela 'Simulation Waveform Editor':

![](Pictures/1000020100000744000004246F7299C9.png){width="17cm"
height="9.687cm"}

[]{#anchor-6}Selecione os sinais do circuito que deseja ver na
simulação:

[]{#anchor-7}

-   Menu Edit:

    -   Insert:

        -   'Insert Node or Bus'.

-   Na tela de 'Insert Node or Bus':

    -   Clique em 'Node Finder'.

-   Na tela de 'Node Finder':

    -   Clique em List:

        -   Escolha os sinais para simular;
        -   OK.

    -   OK.

![](Pictures/1000020100000387000001D365C9A1B8.png){width="17cm"
height="8.791cm"}

Crie os estímulos (sinais) de entrada para a simulação:

[]{#anchor-8}

-   Selecione a primeira entrada no seu ícone 'In':

    -   Selecione o ícone de 'Count Value':

        -   Em 'Transitions occour', digite 10 e escolha a unidade de
            “ns” (nanosegundos).
        -   OK.

![](Pictures/10000201000002950000025E11760587.png){width="17cm"
height="15.584cm"}

-   Faça o mesmo para a segunda entrada e escolha 20 ns.
-   Note que foi criada a sequência binária da tabela da verdade.
-   Salve a sua simulação.

Ajus[]{#anchor-9}te a janela de tempo para simulação:

[]{#anchor-10}

-   Caso queira diminuir a janela de tempo mostrada:

    -   Edit:

        -   Set End Time...

            -   Digite 40 (ns).

![](Pictures/1000020100000229000001A8D4A9CEEB.png){width="14.63cm"
height="11.217cm"}

Execute a simulação:

-   Clique no ícone:

    -   Run Functional Simulation.

![](Pictures/10000201000002D50000011AECEF29FE.png){width="17cm"
height="6.611cm"}

-   Caso não haja erros, deverá aparecer uma *nova tela *com a
    simulação.

![](Pictures/100002010000074100000111EC2C2F4F.png){width="17cm"
height="2.498cm"}

-   Verifique se o resultado é coerente com a tabela da verdade dessa
    porta.

Faça o mesmo para as outras portas lógicas.

Geração de código VHDL:

-   Menu File:

    -   Create / Update:

        -   Create HDL Design File from Curret File...

            -   Selecione VHDL;
            -   OK.

-   Vá no diretório do projeto e abra o arquivo “.VHD” no editor de
    texto.

Para a porta AND o programa será similar ao seguinte:

LIBRARY ieee;

USE ieee.std\_logic\_1164.all;

LIBRARY work;

ENTITY portaAND IS

PORT

(

entrada1 : IN STD\_LOGIC;

entrada2 : IN STD\_LOGIC;

saida : OUT STD\_LOGIC

);

END portaAND;

ARCHITECTURE bdf\_type OF portaAND IS

BEGIN

saida &lt;= entrada1 AND entrada2;

END bdf\_type;

Discussão sobre a sintaxe/semântica.

Como correlacionar “*ENTITY*“ e “*ARCHITECTURE*” com o chip físico?

O que está sendo definido no código abaixo?

![](Pictures/100000000000013A000000CF70B94531.png){width="5.763cm"
height="3.493cm"}

LIBRARY ieee;

USE ieee.std\_logic\_1164.all;

LIBRARY work;

**

**

*entrada1 : IN STD\_LOGIC;*

Circuito combinacional:

-   Crie o seguinte circuito combinacional:

![](Pictures/10000201000004510000013276328FAC.png){width="17cm"
height="4.706cm"}

-   Compile e crie o código VHDL.

O programa deverá ser similar ao seguinte:

LIBRARY ieee;

USE ieee.std\_logic\_1164.all;

LIBRARY work;

ENTITY circuitoCombinacional IS

PORT

(

entrada1 : IN STD\_LOGIC;

entrada2 : IN STD\_LOGIC;

entrada3 : IN STD\_LOGIC;

entrada4 : IN STD\_LOGIC;

entrada5 : IN STD\_LOGIC;

entrada6 : IN STD\_LOGIC;

saida : OUT STD\_LOGIC

);

END circuitoCombinacional;

ARCHITECTURE bdf\_type OF circuitoCombinacional IS

SIGNALSYNTHESIZED\_WIRE\_0 : STD\_LOGIC;

SIGNALSYNTHESIZED\_WIRE\_1 : STD\_LOGIC;

SIGNALSYNTHESIZED\_WIRE\_2 : STD\_LOGIC;

BEGIN

SYNTHESIZED\_WIRE\_2 &lt;= entrada1 AND entrada2;

SYNTHESIZED\_WIRE\_0 &lt;= entrada3 AND entrada4;

SYNTHESIZED\_WIRE\_1 &lt;= entrada5 AND entrada6;

saida &lt;= SYNTHESIZED\_WIRE\_0 OR SYNTHESIZED\_WIRE\_1 OR
SYNTHESIZED\_WIRE\_2;

END bdf\_type;

Discussão sobre a sintaxe/semântica.

Como correlacionar o uso de “*SIGNAL*” com uma placa de circuito
impresso?

Na definição abaixo, não está declarado se é entrada ou saída, por quê?

[]{#anchor-11}SIGNALSYNTHESIZED\_WIRE\_0 : STD\_LOGIC;

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/pcb-1A-cortado.jpg){width="7.594cm" height="4.101cm"}
