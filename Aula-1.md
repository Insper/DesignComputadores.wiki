## Objetivos:

#### Usaremos o Quartus Prime Lite para:

-   Criar diagramas esquemáticos (circuitos) das portas lógicas:
	-   Da porta AND;
	-   Da porta OR;
	-   Da porta NOT;
	-   Circuito combinacional envolvendo as portas acima.
-   Simular o funcionamento desses circuitos.
-   Analisar o código VHDL criado a partir desses circuitos esquemáticos:
    -   E inferir a sua sintaxe.
    
    [Ir para o fim do documento](#fimDocumento).
    
***
## Criar projeto no Quartus Prime Lite:

-  Menu File:
   -  New Project Wizard.
    
- Se aparecer a tela informativa:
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
***
## Criar o diagrama lógico do circuito:
-   Menu File:
    -   New:
        -   Block Diagram/Schematic File.
-   Na tela de edição que foi aberta:
    -   Use o simbolo da porta AND para abrir a biblioteca.

![Edição de Diagrama](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaEdicaoDiagrama.png)

![Edição de Diagrama](imagens/aula1/TelaEdicaoDiagrama.png)

-   No navegador da biblioteca:
    -   Primitives:
        -   Logic:
            -   and2;
            -   OK.

![biblioteca de simbolos](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaBibliotecaSimbolosLogicos.png)

## Editar as entradas e saídas do circuito:
-   Na tela de edição:
    -   Use o simbolo “In”:
        -   Selecione como entrada:
            -   Insira os pinos de entrada;
        -   Selecione como saída:
            -   Insira os pinos de saída.

![edicaoPinos](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaEdicaoDiagramasEntradaSaida.png)


-   Modifique os nomes dos sinais de entrada e de saída:
    -   Com duplo clique nos nomes atuais:
        -   Mude para Entrada_1;
        -   Mude para Entrada_2;
        -   Mude para Saida;

![renomearPinos](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaRenomearPinos.png)

## Para simular é preciso compilar o circuito:
-   Clique no ícone 'Start Compilation':
    -   E aguarde a finalização do processo;
    -   E verifique se ocorreu algum erro.

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaAnalysisElaboration.png)

## Para simular o circuito, crie uma nova simulação:
-   Menu File:
    -   New:
        -   Verification/Debug Files:
            -   University Program VWF;
            -   OK.
![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaNovaSimulacao-1.png)

-   Abrirá uma nova tela com o simulador:
    -   Simulation Waveform Editor.

## A tela 'Simulation Waveform Editor':

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaSimuladorVazia-1.png)

## Selecione os sinais do circuito que deseja ver na simulação:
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

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaNodeFinder-1.png)

## Crie os estímulos (sinais) de entrada para a simulação:
-   Selecione a primeira entrada no seu ícone 'In':
    -   Selecione o ícone de 'Count Value':
        -   Em 'Transitions occour', digite 10 e escolha a unidade de “ns” (nanosegundos).
        -   OK.

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaEstimulosSimulacao-2.png)

-   Faça o mesmo para a segunda entrada e escolha 20 ns.
-   Note que foi criada a sequência binária da tabela da verdade.
-   Salve a sua simulação.

## Ajuste a janela de tempo para simulação:
-   Caso queira diminuir a janela de tempo mostrada:
    -   Edit:
        -   Set End Time...
            -   Digite 40 (ns).

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaSimulacaoSetEndTime.png)

## Execute a simulação:
-   Clique no ícone:
    -   Run Functional Simulation.

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaRunFunctionalSimulation.png)

-   Caso não haja erros, deverá aparecer uma **nova tela** com a simulação.

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaResultadoSimulacao-1.png)

-   Verifique se o resultado é coerente com a tabela da verdade dessa porta.

## Faça o mesmo para as outras portas lógicas.
***
## Geração de código VHDL:
-   Menu File:
    -   Create / Update:
        -   Create HDL Design File from Curret File...
            -   Selecione VHDL;
            -   OK.
-   Vá no diretório do projeto e abra o arquivo “.VHD” no editor de texto.

Para a porta AND o programa será similar ao seguinte:

```vhd
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
LIBRARY work;

ENTITY portaAND IS
PORT (
    entrada1 : IN STD_LOGIC;
    entrada2 : IN STD_LOGIC;
    saida : OUT STD_LOGIC
);
END portaAND;

ARCHITECTURE bdf_type OF portaAND IS
BEGIN
	saida  <=  entrada1  AND  entrada2;
END bdf_type;
```

***
## Discussão sobre a sintaxe/semântica.
Como correlacionar “*ENTITY*“ e “*ARCHITECTURE*” com o chip físico?

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/74LS08.PNG)

O que está sendo definido no código abaixo?
```vhd
LIBRARY ieee;
USE ieee.std_logic_1164.all;
LIBRARY work;

entrada1 : IN STD_LOGIC;
```
***

## Circuito combinacional:
-   Crie o seguinte circuito combinacional:

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/CircuitoCombinacional-1.png)

-   Compile e crie o código VHDL.

O programa deverá ser similar ao seguinte:
```vhd
LIBRARY ieee;
USE ieee.std_logic_1164.all;
LIBRARY work;
ENTITY circuitoCombinacional IS
PORT
(
	entrada1 : IN STD_LOGIC;
	entrada2 : IN STD_LOGIC;
	entrada3 : IN STD_LOGIC;
	entrada4 : IN STD_LOGIC;
	entrada5 : IN STD_LOGIC;
	entrada6 : IN STD_LOGIC;
	saida : OUT STD_LOGIC
);
END circuitoCombinacional;

ARCHITECTURE bdf_type OF circuitoCombinacional IS
	SIGNALSYNTHESIZED_WIRE_0 : STD_LOGIC;
	SIGNALSYNTHESIZED_WIRE_1 : STD_LOGIC;
	SIGNALSYNTHESIZED_WIRE_2 : STD_LOGIC;
BEGIN
	SYNTHESIZED_WIRE_<= entrada1 AND entrada2;
	SYNTHESIZED_WIRE_0 <= entrada3 AND entrada4;
	SYNTHESIZED_WIRE_1 <= entrada5 AND entrada6;
	saida <= SYNTHESIZED_WIRE_0 OR SYNTHESIZED_WIRE_1 OR SYNTHESIZED_WIRE_2;
END bdf_type;
```
## Discussão sobre a sintaxe/semântica.

Como correlacionar o uso de “*SIGNAL*” com uma placa de circuito impresso?

Na definição abaixo, não está declarado se é entrada ou saída, por quê?

SIGNALSYNTHESIZED_WIRE_0 : STD_LOGIC;

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/pcb-1A-cortado.jpg)

















<a name="fimDocumento"></a> [Ir para o início do documento](#objetivos).

[//]: # (inicio dos links)


