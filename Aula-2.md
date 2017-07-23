<a name="inicio"></a>

## Objetivos:

1.  Rever blocos construtivos combinacionais.
2.  Usar Template do Quartus.
3.  Visualização RTL.


## Conteúdo:
*   [Multiplex](#mux);
*   [Circuitos aritméticos](#ula);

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
<a name="mux"></a>
## 1) Multiplex 2x1 em VHDL (usando *generics*).
### Contextualização:
O multiplex, também chamado de MUX, é um componente combinacional muito utilizado em circuitos digitais. Ele permite a seleção de uma entrada, dentre as suas "n" entradas, que será direcionada para a saída. Abaixo, temos o símbolo, circuito e tabela da verdade de um Mux 2x1 (2 entradas e 1 saída).

![MUX_2x1](imagensComponentes/circuitoSimboloMultiplex_2-to-1-svg.png)

Sel|Y
--|--
0 |A
1 |B

Pode-se pensar no Mux como sendo um componente com:
-   2^N portas de entrada;
-   Uma porta de saída;
-   Onde, a cada instante, a seletividade entre uma dada entrada "X" e a saída:
    -   Seja definida por um decodificador binário para decimal de N para 2^N;
    -   Que possui na sua entrada o valor binário do "endereço" da porta X.
-   Permitindo que o sinal da entrada X alcance a saída.

### Objetivo:
A ideia é implementar um Mux 2x1 que possua dois vetores (de bits) de entrada e um vetor de saída. O que perimitirá a reutilização do componente é a possibilidade de configurar a largura (total de bits) desses vetores para o valor desejado, de forma simples.

Uma forma prática de reutilizar os circuitos criados é através da declaração *generics* - pesquise a sua sintaxe e funcionamento.

Escolha a declaração (concorrente) VHDL que mais se adequa (use o [*template*][bibliotecaTemplates]) a essa finalidade e codifique o seu Mux. Lembre-se das dicas acima.

[Compile o projeto][compilacao] e verifique a implementação através do [RTL Viewer][rtlViewer]. No início, é um pouco complicado entender o diagrama RTL, não se assuste  :-) .

Para testar o funcionamento utilize a [simulação][simulacaoVWF]. Um ponto importante na simulação é saber quais os vetores de entrada que são significativos e qual a saída relativa a cada um deles.

***
<a name="ula"></a>
## 2) Circuitos aritméticos em VHDL.
### Contextualização:
Outro circuito combinacional muito utilizado é a Unidade Lógica e Aritmética (ULA).

Ela é composta de:
-   Duas entradas para os operandos em uso;
-   Uma unidade funcional para cada operação executada;
-   Um seletor entre os resultados das operações executadas.

O símbolo da ULA está mostrado abaixo, onde:
-   N: é a largura do vetor de bits para as entradas (A e B) e saída (Y).
-   m: é o seletor de função e depende da quantidade funções implementadas (#func):
    -   Sendo que a quantidade #func deve ser menor ou igual a 2^m.
-   Z: é o *flag* indicador de resultado igual a ZERO.

<br>

![Somador](imagensComponentes/aluAula2.png)


### Objetivo:
Criar um segundo componente, utilizando um arquivo próprio, e implementar uma ULA com as seguintes funções:
-   Soma (A + B)   (tipo *unsigned*);
-   Subtração (A - B) (tipo *unsigned*);
-   AND (A and B);
-   OR (A and B);
-   NOT (not A)
-   Indicador (*flag*) de que o resultado é igual a ZERO.

Não trataremos o caso de *overflow* na soma e subtração.

Para padronizar, utilizaremos o seguinte código de escolha da função executada:

 função  | código  
---------|------
 Soma    | 0
 Subtrai | 1
 AND     | 2
 OR      | 3
 NOT     | 4
 reserva | 5
 reserva | 6
 reserva | 7

Para quem achou fácil, adicione estas funções:
-   Rodar 1 bit para a esquerda (dica: pesquise sobre *barrel-shifter*).
-   Comparação entre as duas entradas, indicando somente quando forem iguais:
    -   Adicione um *flag* para indicar valores iguais.

<br>

Para um chute inicial no seu projeto:

> No Quartus, existe um exemplo de somador/subtrator dentro de: *templates, VHDL, full designs*.

Usando esse *template* como base, ainda falta adicionar as outras funções e implementar o seletor.

[Compile o seu projeto][compilacao] e verifique a implementação através do [RTL Viewer][rtlViewer]. Para testar, use a [simulação][simulacaoVWF]. Não esqueça de definir vetores de teste significativos e as saídas correspondentes.

<br>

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

<!--
[novoProjeto]: ./_criarProjetoQuartus

[recursosQuartus]: _recursosQuartus

[adicionarArqProjeto]:./_recursosQuartus#adicionar-um-arquivo-ao-projeto

[clausulaBiblioteca]: ./_recursosQuartus#acessar-a-biblioteca-de-modelos-templates

[clausulaUse]: ./_recursosQuartus#escolher-os-templates-de-interesse

[concurrentStatements]: ./_recursosQuartus#concurrentStatements
<!--
[inserirTemplateEscolhido]: ./_recursosQuartus#inserir-o-template-escolhido

[instanciacao]: ./_recursosQuartus#instanciacao

[declaracao]: ./_recursosQuartus#declaracao

[entidade]: ./_recursosQuartus#escolher-os-templates-de-interesse

[arquitetura]: ./_recursosQuartus#escolher-os-templates-de-interesse

[topLevelEntity]: ./_recursosQuartus#configurar-a-top-level-entity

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
