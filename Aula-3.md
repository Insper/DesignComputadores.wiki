<a name="inicio"></a>

## Objetivos:

1.  Projetar máquinas de estados finitos (MEF ou FSM) para controlar circuitos digitais.
2.  Usar o assistente do Quartus para criação de FSMs.
3.  Visualização dos estados e das regras de transição entre estados através da opção: _State Machine Viewer_.
4.  Simular o funcionamento dos circuitos.
5.  Programar o kit de desenvolvimento com o circuito final.


## Conteúdo:
*   [Implementação de Flip Flop tipo D](#1-flip-flop-em-vhdl);
*   [Implementação de registrador](#2-registrador-em-vhdl);
*   [Projeto hierárquico](#projHierarquico).

[Ir para o fim do documento](#fimDocumento).

## Implementações:
Crie um [novo projeto][novoProjeto], que será utilizado em todas as implementações a seguir, com o nome de .


>*   Três dicas para facilitar a organização e reutilização de código:
>     -   Use um arquivo para cada Entidade/Arquitetura(s);
>     -   Organize os blocos funcionais e tente manter as funções relacionadas em uma entidade;
>     -   Para os blocos que podem ser reutilizados em outros projetos, tente mantê-los em sua própria entidade.


## 1) Máquina de estados.
A primeira máquina de estados será um contador de 0 até 3. A interface entre a máquina de estadocom a :

Os sinais de estimulo devem ficar parecidos com os mostrados nesta [imagem][vetoresPipeline].

Execute a simulação e verifique a relação entre os sinais de entrada, saída e controle.

<!--- TODO colocar avaliações do aprendizado, talvez pelo blackboard  -->

***
<br><br><br>

**Referências:**

[Suporte da Intel (Altera) para VHDL][intelVHDLSupport].

[VHDL Language Reference Guide][renertaVHDLRefGuide]

[VHDL Tutorial: Learn by Example][VHDL-LearnByExample]

[Intel Design Examples][designExamplesIntel]

[VHDL Tutorial (site da Elsevier)][VHDLTutorialElsevier]

[Livro (open source) sobre VHDL][freeRangeVHDL]

[Referência Rápida VHDL](./_vhdlBasico)

***

<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!---
######### (inicio dos links) ##########
#######################################
########### Links Internos ############
--->

[flipflopD]:  ./_esqueletoFlipFlopTipoD

[novoProjeto]: ./_criarProjetoQuartus

[codigoFFD]:  ./_flipFlopTipoD

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[bibliotecaTemplates]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse

<!--- [concurrentStatements]: ./_recursosQuartus#concurrentStatements --->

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
