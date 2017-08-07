<a name="inicio"></a>

## Objetivos:

1.  Aplicar o tipo de dados *`array`* do VHDL.
2.  Implementar memória RAM em VHDL.
3.  Implementar memória ROM em VHDL..


## Conteúdo:
*   [Memória RAM](#memRAM);
*   [Memória ROM](#memROM);
*   [Arquivo de Registradores](#arqREG).

Ir para o [fim do documento](#fimDocumento) e referências.

## Lembretes:
#### ** Visite sempre os seus amigos:

-   Os [templates do Quartus][bibliotecaTemplates];
-   O guia de referência de VHDL, no site da [Renerta][renertaVHDLRefGuide];
-   O livro: [Digital McLogic Design][freeRangeTutoriais] de Mealy & Mealy;
-   O livro [VHDL Tutorial][VHDLTutorialElsevier] do Ashenden;
-   A [ajuda interna][vhdlBasico] (ainda em construção).

#### Dicas:

-   Pense qual resultado que deseja obter:
    -   Esboce no papel um diagrama representando esse objetivo;
    -   Ou uma tabela da verdade. Ou o que for mais adequado.
-   Monte a estrutura básica do VHDL no seu arquivo de trabalho:
    -   Utilize um componente por arquivo;
    -   O nome do arquivo deve ser o nome da entidade desse componente;
    -   Assim é mais fácil de reutilizá-lo no futuro.
-   Para alguns casos, o uso da configuração com *generics* permite:
    -   Criar componentes mais versáteis, com largura de entrada/saída parametrizáveis.
    -   Aumentando a possibilidade de reutilização desse código.
-   Verifique se o esquema RTL é funcionalmente similar ao seu objetivo de implementação.
-   Simule o funcionamento do seu circuito. Se houver uma tabela da verdade:
    -   Ela já indica os vetores de entrada e os resultados na saída.
    -   Caso não exista ou a quantidade de possibilidades é muito grande:
        -   Fique atento para os casos nos extremos da sua faixa de valores de entrada.
***

## Implementações:
<a name="memRAM"></a>
## 1) Memória RAM.
### Contextualização:
***
#### Lógica sequencial e memórias.

De uma forma muito geral, podemos dividir as memórias em dois grupos:

-   As que podem ser lidas e escritas dinamicamente:
    -   RAM (*Random Access Memory*);
-   As que podem ser escritas somente durante a sua fabricação/implementação no produto e lidas dinamicamente:
    -   ROM (*Read Only Memory*).

As memórias podem ser vistas como um *array* bidimensional:

-   Onde cada elemento é um registrador (o elemento básico da lógica sequencial);
-   Esses elementos são agrupados para formar a largura da palavra da memória.
-   E esses grupos de registradores podem ser endereçados de forma unívoca:
    -   Através de um circuito decodificador de endereços:
        -   Que decodifica o endereço de entrada para uma única linha de palavra.
-   Como é um *array* bidimensional, cada elemento individual (bit):
    -   Pode ser identificado através do endereço da palavra a que pertence, e da sua posição de bit dentro dessa palavra.

<br>
O esquema de uma memória RAM de 4 bits e 4 posições:

![RAM](imagensComponentes/memoriaRAM.png)

<br>

Na memória estática, para cada célula (bit), temos um circuito similar ao abaixo:

<br>

![SRAM](imagensComponentes/SRAM_Cell_Inverter_Loop.png)

***

#### Arrays em VHDL.

Como visto acima, a abstração de uma memória é o *array*. Portanto, faz todo sentido utilizar um *array em VHDL* para descrever uma memória.

Em VHDL, o *`array`* é um tipo de dados composto:
-   Contendo uma coleção de dados de um mesmo tipo:
    -   Diferindo do *`record`*, que é uma coleção de dados de tipos diferentes.
-   Com a localização desses dados indexada através de um tipo escalar.

Um exemplo de *`array`* é o *std_logic_vector*, que é um *array* de dados contendo somente dados do tipo std_logic.

Sua definição, mostrada abaixo, está no pacote *std_logic_1164* da biblioteca *ieee*.

```vhd
    type std_logic_vector is array (natural range <>) of std_logic;
```

A declaração de um *`array`* pode ser feita de duas formas:

-   Com uma faixa irrestrita de valores para o índice:
    -   Como a definição, acima, do *std_logic_vector*;
    -   Nesse caso, na declaração de uso do *`array`* também deve ser declarada a restrição de faixa.
-   Com uma faixa determinada de valores para o índice.

Para uma faixa numérica determinada a declaração é esta:

```vhd
    type word is array (31 downto 0) of bit;
```

Porém, a faixa pode não ser numérica. Nesse caso, pode ser um tipo enumerado:

```vhd
    type etapas is (inicial, primeira, segunda, terceira, final); -- enumeração

    type etapasConsideradas is array (primeira to terceira) of natural;
```

Além disso, o *`array`* em VHDL possui alguns atributos:

-   ARRAY'left: limite esquerdo da faixa de índices de ARRAY;
-   ARRAY'right: limite direito da faixa de índices de ARRAY;
-   ARRAY'range: a faixa de índices de ARRAY;
-   ARRAY'reverse_range: a faixa invertida de índices de ARRAY;
-   ARRAY'length: o comprimento da faixa de índices de ARRAY.

#### Memória e FPGA.

A FPGA possui, além dos blocos lógicos, os blocos de DSP e os blocos dedicados de memória.

Para pequenas quantidades de memória, pode-se implementar utilizando os registradores dos blocos lógicos. Porém, para tamanhos maiores de memória, pode-se economizar os blocos lógicos usando os blocos de memória.

Para fazer com que a ferramenta de síntese mapeie o código VHDL para os blocos de memória, são necessários alguns cuidados:

-   Usar memória síncrona;
-   Evitar uso de *reset* no código da memória;
-   Verificar se a leitura durante a escrita, se existir, é coerente com o modelo da FPGA;
-   Entre outros.

A Intel (Altera) indica, no manual de boas práticas de codificação, que sejam utilizados os modelos por ela fornecidos. Veja os modelos disponíveis nos *templates* do Quartus, ou no site da Altera:

<https://www.altera.com/support/support-resources/design-examples/design-software/vhdl.html>

***

### Objetivo:

Como primeira implementação, iremos codificar um bloco de memória RAM com:

-   Largura de 8 bits;
-   1024 posições;
-   Sinal de habilitado: *enable* ou *chip-enable* (CS);
-   Síncrona.

Crie o seu projeto e codifique a memória.

Para a simulação, além da leitura e escrita, não se esqueça de testar todos os sinais de controle.

***

<a name="memROM"></a>
## 2) Memória ROM.
### Contextualização:
A memória ROM possui uma topologia parecida com a memória RAM. A diferença é que a ROM não permite a escrita durante o seu uso. Por isso, ela dispensa o sinal de leitura ou escrita.

Existem vários tipos de ROM:

-   As que são gravadas durante a fabricação e não podem mais ser alteradas (ROM);
-   As que pode ser gravadas, através de um gravador específico, pelo fabricante do circuito que a está utilizando e não podem mais ser alteradas (PROM);
-   As que pode ser gravadas e regravadas, através de um gravador específico, pelo fabricante do circuito que a está utilizando(EPROM, EEPROM, etc...).




### Objetivo:

Implementar uma ROM de 8 bits e 256 posições, contendo:
-   O nome dos participantes no projeto.

***
<a name="arqREG"></a>
## 3) Arquivo de Registradores.
### Contextualização:

O arquivo de registradores é o armazenamento temporário existente dentro da CPU. Nele estão os registradores de propósito geral do processador, que são acessíveis ao programador. A velocidade desse conjunto é um fator importante na velocidade final da CPU.

Eles são utilizados para armazenar os dados que estão sendo manipulados. Por exemplo, durante a soma de dois valores:

A = B + C;

Os valores de B e C são lidos de registradores e o valor resultante (A) é armazenado em outro registrador. Para aumentar a velocidade, seria interessante ler os dois registradores ao mesmo tempo. Para tanto, o arquivo de registradores deve possuir duas portas de leitura. Se quiser escrever o resultado durante o mesmo ciclo, será necessária uma porta de escrita adicional.

### Objetivo:

Como o processador MIPS DLX possui duas portas de leitura e uma de escrita, iremos implementar algo semelhante:

-   8 Registradores de 8 bits;
-   2 portas de leitura;
-   1 porta de escrita;
-   1 sinal de ativar escrita.



##### Para um chute inicial:

> Veja o apêndice C do livro texto: "Organização e Projeto de Computadores - a interface Hardware/Software".

<br>

<!---
***
#### Se sobrar tempo:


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

[renertaVHDLRefGuide]: http://vhdl.renerta.com

[freeRangeTutoriais]: http://freerangefactory.org/books_tuts.html

[VHDLTutorialElsevier]: http://booksite.elsevier.com/9780124077263/downloads/VHDL_Tutorials/vhdl-tutorial.pdf

<!--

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
