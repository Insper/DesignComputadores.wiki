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

## Compilar o circuito:
-   Clique no ícone 'Start Compilation':
    -   E aguarde a finalização do processo;
    -   E verifique se ocorreu algum erro.

![](https://github.com/Insper/DesignComputadores/blob/master/imagens/aula1/TelaAnalysisElaboration.png)

## Simular o circuito: criar uma nova simulação:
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

<a name="fimDocumento"></a> [Ir para o início do documento](#criar-projeto-no-quartus-prime-lite).

[//]: # (inicio dos links)


