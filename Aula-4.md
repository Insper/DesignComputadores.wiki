<a name="inicio"></a>

## Objetivos:

1.  Aplicar o tipo de dados *`array`* do VHDL.
2.  Implementar memória RAM em VHDL.
3.  Implementar memória ROM em VHDL..


## Conteúdo:
*   [Memória RAM](#memRAM);
*   [Memória RAM](#memRAM);
*   [Arquivo de Registradores](#arqREG).


<!--
4.  Usar projeto hierárquico (Instanciar) em VHDL.
*   [Projeto hierárquico](#projHierarquico).
*   [Codificadores](#???)
*   [Decodificadores](#???);  -->

[Ir para o fim do documento](#fimDocumento) e referências.

## Implementações:
#### ** Para auxiliar, utilize:
-   Os [templates do Quartus][bibliotecaTemplates];
-   A [ajuda interna][vhdlBasico];
-   O site da Renerta, ou qualquer outro, que está listado nos [links úteis][linksUteis];
-   O livro sobre lógica digital (free pdf) Digital McLogic Design de Mealy & Mealy no fim da página dos [links úteis][linksUteis];

#### Dicas:
-   Pense qual resultado que deseja obter;
    -   Esboce no papel um diagrama representando esse objetivo;
    -   Ou uma tabela da verdade. Ou o que for mais adequado.
-   Monte a estrutura básica do VHDL no seu arquivo de trabalho:
    -   Utilize um componente por arquivo;
    -   O nome do arquivo deve ser o nome da entidade desse componente;
    -   Assim é mais fácil de reutilizá-lo no futuro.
-   Para alguns casos, o uso da configuração com *generics* permite:
    -   Criar componentes mais versáteis, com largura de entrada/saída configuráveis.
    -   Aumentando a possibilidade de reutilização desse código.
-   Verifique se o esquema RTL é funcionalmente similar ao seu objetivo de implementação.
-   Simule o funcionamento do seu circuito. Se houver uma tabela da verdade:
    -   Ela já indica os vetores de entrada e os resultados na saída.
    -   Caso não exista ou a quantidade de possibilidades é muito grande:
        -   Fique atento para os casos nos extremos da sua faixa de valores de entrada.
***
### Lógica sequencial e memórias.
A lógica combinacional permite criar uma variedade de circuitos. Porém, em termos de


***
<a name="memRAM"></a>
## 1) Multiplex 2x1 em VHDL (usando *generics*).
### Contextualização:
O multiplex, também chamado de MUX, é um componente combinacional muito utilizado em circuitos digitais. Ele permite a seleção de uma entrada, dentre as suas "n" entradas, que será direcionada para a saída. Abaixo, temos o símbolo, circuito e tabela da verdade de um Mux 2x1 (2 entradas e 1 saída).


### Objetivo:
A ideia é implementar um Mux 2x1 que possua dois vetores (de bits) de entrada e um vetor de saída. O que permitirá a reutilização do componente é a possibilidade de configurar a largura (total de bits) desses vetores para o valor desejado, de forma simples.


<a name="criaprojeto"></a>
Antes de começar a descrever o circuito:


***
<a name="ula"></a>
## 2) Circuitos aritméticos em VHDL.
### Contextualização:
Outro circuito combinacional muito utilizado é a Unidade Lógica e Aritmética (ULA).

Ela é composta de:

-   Duas entradas para os operandos em uso;
-   Uma unidade funcional para cada operação executada;
-   Um seletor entre os resultados das operações executadas.


### Objetivo:
Criar um segundo componente, utilizando um arquivo próprio, e implementar uma ULA com as seguintes funções:


Se sobrar tempo, adicione estas funções:

-   Rodar 1 bit para a esquerda (dica: pesquise sobre *barrel-shifter*).
-   Comparação entre as duas entradas, indicando somente quando forem iguais:
    -   Adicione um *flag* para indicar valores iguais.

<br>

Crie um novo projeto, como [descrito acima](#criaprojeto), e inicie a sua codificação.

Para um chute inicial:

> No Quartus, existe um exemplo de somador/subtrator dentro de: *templates, VHDL, full designs*.

Usando esse *template* como base, ainda falta adicionar as outras funções e implementar o seletor.

[Compile o seu projeto][compilacao] e verifique a implementação através do [RTL Viewer][rtlViewer]. Para testar, use a [simulação][simulacaoVWF]. Não esqueça de definir vetores de teste significativos e as saídas correspondentes.

<br>

***

Se, mesmo assim, sobrou tempo:
-   Implemente o Mux usando um processo e uma construção *if* interna a esse processo.

<!--
### Exemplo de um somador completo para um bit:

![Somador](imagensComponentes/somadorCompleto.png)

--->

<!--- TODO colocar avaliações do aprendizado, talvez pelo blackboard  -->

***
<br><br>

**Referências:**

[Página com links][linksUteis] de referências sobre VHDL, Quartus, etc ...

***

<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!---
######### (inicio dos links) ##########
#######################################
########### Links Internos ############
--->

[vhdlBasico]:  ./__vhdlBasico

[bibliotecaTemplates]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[simulacaoVWF]: ./_simulacao

[compilacao]: ./_compilarProjetoQuartus

[rtlViewer]: ./_rtlViewerQuartus

[novoProjeto]: ./_criarProjetoQuartus

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse

[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse

[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse

[topLevelEntity]: ./_recursosQuartus#configurar-a-top-level-entity

<!--
[concurrentStatements]: ./_recursosQuartus#concurrentStatements
<!--
[inserirTemplateEscolhido]: ./_recursosQuartus#inserir-o-template-escolhido

[instanciacao]: ./_recursosQuartus#instanciacao

[declaracao]: ./_recursosQuartus#declaracao

[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse

[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse

[entidadeRegistrador]: ./_entidadeRegistrador

[codigoPipeline]: ./_pipeline

[rtlFFD]: ./_flipFlopTipoD#esquema-rtl-do-flip-flop-do-c%C3%B3digo-acima

[simulFFD]: ./_simulacaoFFD

[simulREG]: ./_simulacaoRegistrador

[rtlREG]: ./_rtlRegistrador

[vetorREG]: ./_simulacaoConfigRegistrador

[vetoresPipeline]: ./_simulacaoConfigPipeline
-->
<!---
#######################################
###########Links Externos##############
####################################### --->

[linksUteis]: ./Links-Úteis

<!--
[IntelHierarchicalDesign]: https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html
-->
<!---
fim
--->
