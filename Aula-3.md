<a name="inicio"></a>

## Objetivos:

1.  Projetar máquinas de estados finitos (MEF ou FSM) para controlar circuitos digitais.
2.  Usar o assistente do Quartus para criação de FSMs.
3.  Visualização dos estados e das regras de transição (entre estados) através da opção: _State Machine Viewer_.
4.  Programar o kit de desenvolvimento com o circuito final.

<!--- TODO acertar os itens abaixo:  -->

## Conteúdo:
*   [Implementação de detector de sequência](#1-detector-de-sequencia);
*   [Implementação de contador sequêncial](#2-contador-com-máquina-de-estados);
*   [Controlar uma ULA simplificada](#3-controlar-uma-ula-simples).

[Ir para o fim do documento](#fimDocumento).

## Implementações:
Para se familiarizar com o posicionamento das entradas e saídas da placa DE2-115, acesse esta [página][placaDE2-115].

Crie um [novo projeto][novoProjeto], com a FPGA da placa DE2-115. Ele será utilizado nas duas implementações a seguir.



## 1) Detector de sequência.
A primeira máquina de estados será um detector de sequência que reconheça uma sequência determinada de apertos dos botões.

Esse circuito está organizado de forma hierárquica e dividido em três módulos:

-   O _top level_, que faz a interligação entre os módulos e a conexão aos pinos da FPGA;
-   O fluxo de dados (FD), que possui o circuito a ser controlado. Inicialmente será um _display_ de 7 segmentos. O código do controlador do _display_ está em um arquivo separado.
-   A máquina de estados (FSM), que será implementada de acordo com o funcionamento de cada circuito.

A descrição desses arquivos está disponível [aqui][maqEstados].

Para definir nomes para os pinos da FPGA, temos que utilizar um arquivo [.qsf para a placa DE2-115][qsf-DE2-115].

A interface entre a máquina de estado e o circuito controlado deverá utilizar o seguinte padrão:

```vhd
COMPONENT testeFSM is
  PORT (
    reset		:	 IN STD_LOGIC;
    clock		:	 IN STD_LOGIC;
    bt1		:	 IN STD_LOGIC; -- Primeiro
    bt2		:	 IN STD_LOGIC;
    bt3		:	 IN STD_LOGIC;
    saida	:	 OUT STD_LOGIC_VECTOR(3 DOWNTO 0)
  );
```
No módulo do fluxo de dados, os sinais estão conectados da seguinte forma:
-   reset, conectado ao bt0, que por sua vez é conectado com a chave de contato momentâneo KEY0 (está na extrema direita da placa);
-   clock, conectado ao Sinal CLOCK_50 (entrada de clock de 50MHz);
-   bt1, conectado à segunda chave de contato momentâneo: KEY1;
-   bt2, conectado a KEY2;
-   bt3, conectado a KEY3;
-   saida, conectada ao fluxo de dados e enviada ao decodificador do _display_.

Para usar o assistente de criação de máquina de estados, visite esta [página][assistenteFSM].

Devemos criar uma máquina de estado que execute a sequência mostrada neste diagrama:

![Digrama de estados](./imagensQuartus/sequenciadorFSM-1.png)

Após criada a FSM, gere o código VHDL e adicione esse arquivo ao projeto.

[Compile][compilar] o projeto para gerar o arquivo _assembly_ e [grave][gravarFPGA] o resultado na placa DE2-115.

Teste o funcionamento digitando a sequência correta. Reinicie a FSM e tente teste uma sequência incorreta.

<!--- TODO colocar avaliações do aprendizado utilizando o socrative  -->

***

## 2) Contador com máquina de estados.
Para um mesmo circuito a ser controlado (FD), podemos alterar o seu funcionamento através da mudança da máquina de estados.

Com o FD da implementação anterior iremos implementar um contador, com incremento e decremento, de 0 até 3 .

![Digrama de estados](./imagensQuartus/contadorSobeDesce-1.png)

Compile o projeto para gerar o arquivo assembly e grave o resultado na placa DE2-115.

Faça o teste usando os botões KEY1 (incrementa) e KEY3 (decrementa).


## 3) Controlar uma ULA simples.
Utilizando um novo fluxo de dados, faremos o controle de uma ULA com as funções:
-   Somar;
-   Subtrair;
-   XOR lógico;
-   AND lógico.


<br><br>

**Referências:**

[Página com links][linksUteis] de referências sobre VHDL, Quartus, etc ...
<!---
[Suporte da Intel (Altera) para VHDL][intelVHDLSupport].

[VHDL Language Reference Guide][renertaVHDLRefGuide]

[VHDL Tutorial: Learn by Example][VHDL-LearnByExample]

[Intel Design Examples][designExamplesIntel]

[VHDL Tutorial (site da Elsevier)][VHDLTutorialElsevier]

[Livro (open source) sobre VHDL][freeRangeVHDL]

[Referência Rápida VHDL](./_vhdlBasico)

***
-->
<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!---
######### (inicio dos links) ##########
#######################################
########### Links Internos ############
--->
[placaDE2-115]:  ./_layoutDE2_115

[novoProjeto]: ./_criarProjetoQuartus

[maqEstados]: ./_maquinaEstados

[assistenteFSM]: ./_assistenteCriacaoFSM

[linksUteis]: ./Links-Úteis

[gravarFPGA]: ./_gravacaoFPGA

[compilar]: ./_compilarProjetoQuartus

[qsf-DE2-115]: ./_qsfDE2_115
