<a name="inicio"></a>

## Objetivos:

1.  Projetar máquinas de estados finitos (MEF ou FSM) para controlar circuitos digitais.
2.  Usar o assistente do Quartus para criação de FSMs.
3.  Visualização dos estados e das regras de transição entre estados através da opção: _State Machine Viewer_.
4.  Simular o funcionamento dos circuitos.
5.  Programar o kit de desenvolvimento com o circuito final.

<!--- TODO acertar os itens abaixo:  -->

## Conteúdo:
*   [Implementação de detector de sequência](#1-detector-de-sequencia);
*   [Implementação de contador sequêncial](#2-registrador-em-vhdl);
*   [Projeto hierárquico](#projHierarquico).

[Ir para o fim do documento](#fimDocumento).

## Implementações:
Crie um [novo projeto][novoProjeto], que será utilizado em todas as implementações a seguir, com o nome de .

## 1) Detector de sequência.
A primeira máquina de estados será um detector de sequência. Esse circuito está organizado de forma hierárquica e dividido em três módulos:

-   O _top level_, que faz a interligação entre os módulos e a conexão aos pinos da FPGA;
-   O fluxo de dados (FD), que possui o circuito a ser controlado. Inicialmente será um _display_ de 7 segmentos. O código do controlador do _display_ está em um arquivo separado.
-   A máquina de estados (FSM), que será implementada de acordo com o funcionamento de cada circuito.

A descrição desses arquivos está disponível [aqui][maqEstados].

Para se familiarizar com o posicionamento das entradas e saídas da placa DE2-115, acesse esta [página][placaDE2-115].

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
-   reset, conectado ao bt0, que por sua vez é conectado com a chave de contato momentâneo KEY0, está na extrema direita da placa;
-   clock, conectado ao Sinal CLOCK_50 (entrada de clock de 50MHz);
-   bt1, conectado à segunda chave de contato momentâneo: KEY1;
-   bt2, conectado a KEY2;
-   bt3, conectado a KEY3;
-   saida,

Devemos criar uma máquina de estado que execute a sequência mostrada neste diagrama.

Execute a simulação e verifique a relação entre os sinais de entrada, saída e controle.

<!--- TODO colocar avaliações do aprendizado utilizando o socrative  -->

***

## 1) Contador com máquina de estados.
A primeira máquina de estados será um detector de sequência. contador de 0 até 3. Esse circuito está dividido em: FSM e Fluxo de Dados (FD). O programa com a descrição do fluxo de dados está disponível para download em **? ??? ??? ?? ?**


<br><br><br>

**Referências:**

Página com [links][linksUteis] de referências sobre VHDL, Quartus, etc ...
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

[linksUteis]: ./Links-Úteis
<!---
[codigoFFD]:  ./_flipFlopTipoD

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[bibliotecaTemplates]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse

<!--- [concurrentStatements]: ./_recursosQuartus#concurrentStatements --->
<!---
[inserirTemplateEscolhido]: ./_recursosQuartus#inserir-o-template-escolhido

[simulacaoVWF]: ./_simulacao

[instanciacao]: ./_recursosQuartus#instanciacao

[declaracao]: ./_recursosQuartus#declaracao

[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse

[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse

[topLevelEntity]: ./_recursosQuartus#configurar-a-top-level-entity

[compilacao]: ./_compilarProjetoQuartus

[rtlViewer]: ./_rtlViewerQuartus

[entidadeRegistrador]: ./_entidadeRegistrador

[codigoPipeline]: ./_pipeline

[rtlFFD]: ./_flipFlopTipoD#esquema-rtl-do-flip-flop-do-c%C3%B3digo-acima

[simulFFD]: ./_simulacaoFFD

[simulREG]: ./_simulacaoRegistrador

[rtlREG]: ./_rtlRegistrador

[vetorREG]: ./_simulacaoConfigRegistrador

[vetoresPipeline]: ./_simulacaoConfigPipeline
<!---
#######################################
###########Links Externos##############
####################################### --->
<!---
 [IntelHierarchicalDesign]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html

[intelVHDLSupport]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl.html#using

[renertaVHDLRefGuide]: http://vhdl.renerta.com

[VHDL-LearnByExample]: http://esd.cs.ucr.edu/labs/tutorial/

[designExamplesIntel]: https://www.altera.com/support/support-resources/design-examples.html

[VHDLTutorialElsevier]: http://booksite.elsevier.com/9780124077263/downloads/VHDL_Tutorials/vhdl-tutorial.pdf

[freeRangeVHDL]: http://github.com/fabriziotappero/Free-Range-VHDL-book
<!---
[CODptbr]: http://www.loja.elsevier.com.br/site/produtos/Detalhe-produto.aspx?tid=3919&seg=3&cat=274&tit=Organizacao%20e%20Projeto%20de%20Computadores%20-%204%20EDI%c3%87%c3%83O

//]: # (http://www.freerangefactory.org)
--->
