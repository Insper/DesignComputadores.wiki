## Objetivos:

1.  Rever lógica sequencial a partir do uso de Templates do Quartus.
2.  Usar Template do Quartus.
3.  Visualização RTL e de Tecnologia.
4.  Usar projeto hierárquico (Instanciar) em VHDL.


### Recursos do Quartus Prime Lite que utilizaremos:

#### Criar um novo arquivo:
-   Menu File > Design Files > VHDL File;
-   Com esse novo arquivo selecionado:
    -   Menu File > Save As;
    -   Nomeie o arquivo e salve.

#### Adicionar um arquivo ao projeto:
-   Com esse arquivo selecionado:
    -   Menu Project > Add Current File to Project.
#### Configurar a Top Level Entity:
-   Selecione o arquivo que possui a entidade desejada e:
    -   Vá ao Menu Project > Set as Top Level Entity.
-   Ou, vá em:
    -   Menu Assignments > Settings > General > Top-Level Entity;
    -   E escolha a Top-Level Entity desejada.
#### Acessar a biblioteca de modelos (Templates):
-   Clique com o botão esquerdo do mouse no editor de texto e escolha:
    -   Insert Template.
-   Ou, vá em Menu Edit:
    -   Insert Template.
#### Escolher os templates de interesse:
**Na tela de Insert Template > VHDL:**

- Em Constructs > Design Units, veja a sintaxe para:
	- Library Clause;
	- Use Clause;
	- Entity;
	- Architecture.
	
- Em Constructs > Declarations, veja a sintaxe para:
	- Signal Declaration;
	- Variable Declaration;
	- Constant Declaration;
	- Component Declaration.
	
- Em Constructs > Concurrent Statements, veja a sintaxe para:
	- Combinational Process;
	- Sequencial Process.

- Em Constructs > Concurrent Statements > Instances, veja a sintaxe para:
	- Component Instantiation;
	- Direct Entity Instantiation;
	- Direct Entity Instantiation w/ Architecture.

- Em Constructs > Sequential Statements, veja a sintaxe para:
	- If Statement.

- Em Constructs > Expressions, veja a sintaxe para:
	- Unary Operators;
	- Binary Operators.

- Em Logic > Registers, veja a sintaxe para:
	- Basic Positive Edge Register;
	- Basic Positive Edge Register with Asynchronous Reset and Clock Enable;
	- Full-Featured Positive Edge Register with All Secondary Signals.

#### Inserir o template escolhido:
-   Com o cursor na posição do arquivo onde deseja inserir o template:
    -   Escolha o template desejado e no canto direito inferior da tela de templates, pressione o Insert.

## Implementações:
Crie um novo projeto, que será utilizado em todas as implementações a seguir, com o nome de revisaoLogicaSequencial:
* [Os passos estão na atividade anterior.][AULA1] 
>* Três dicas para facilitar a organização e reutilização de código:\
>        -- Use um arquivo para cada Entidade/Arquitetura(s);\
>        -- Organize os blocos funcionais e tente manter as funções relacionadas em uma entidade;\
>        -- Para os blocos que podem ser reutilizados em outros projetos, tente mantê-los em sua própria entidade.  

***
## 1) Flip-Flop em VHDL.

#### Adicionar arquivo ao projeto:
- Crie o arquivo inicial com o nome: flipFlopCircuit. Adicione esse arquivo ao projeto.

## Estrutura do código:

**Utilizaremos os modelos VHDL, disponíveis na opção Insert Template, para criar a estrutura do código:**

- Adicione uma cláusula de biblioteca (***Library Clause***) com o nome da biblioteca definido para *IEEE*.
-   Defina o que irá usar dessa biblioteca (***Use Clause***): *ieee.std_logic_1164.all*.
-   Crie uma entidade (***Entity***) com o nome: *flip_flop*.
-   Modifique a cláusula *end* para *end entity.*
-   Crie uma arquitetura (***Architecture***), para essa entidade, com o nome: *comportamento*.
-   Modifique a cláusula *end* para *end architecture.*

**Ainda com os modelos do VHDL, criaremos o funcionamento da arquitetura:**

-   Com o cursor na primeira linha após o *begin* do *architecture*;
-   Insira o código do flip-flop: Insert Template > VHDL > Logic > Registers > Basic Positive Edge Register.

> Neste ponto, temos a estrutura do programa montada. Inspecione o código, e leia os comentários, para reconhecer os blocos construtivos.

## Personalização do código:

**A personalização possui os seguintes passos:**

* Definir a interface do circuito (suas portas de entrada e saída):
    *   Precisamos de duas entradas do tipo **STD_LOGIC**: clock e dado;
    *   E duas saídas do tipo **STD_LOGIC** : Q e Qbarra (Qbarra é opcional);
    *   Não temos nenhuma porta bidirecional.

* Definir o funcionamento da arquitetura usando a interface definida:
    * O comando **process()** possui uma lista de sensibilidade que deve conter os sinais que ativam o processo no evento da sua transição de estado:
         * Neste caso, essa lista usa somente o sinal **_clock_**.
    *   Quando o **process()** é ativado, tanto na subida como descida do clock, ele executará o código dentro do bloco **begin / end process**. 
        * O comando **if**, dentro desse bloco, define qual a borda do clock que queremos utilizar:
		      **if (rising_edge(<clock_signal>))** ou **if (falling_edge(<clock_signal>))**
    *   Assim, na ocorrência da borda de subida, devemos atualizar as saídas:
        *   Q <= dado;
        *   Qbarra <= NOT(dado);

O código final deverá ser do tipo:
```
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity flip_flop is
port 
(
    -- Input ports
    dado: in STD_LOGIC;
    clock: in STD_LOGIC; -- := <default_value>;
    -- Output ports
    Q: out STD_LOGIC;
    Qbarra : out STD_LOGIC);
end flip_flop;

architecture comportamento of flip_flop is
-- Declarations (optional)
begin
    -- Update the variable only when updates are enabled
    process(clock)
    begin
        if (rising_edge(clock)) then
            Q <= dado;
            Qbarra <= NOT(dado);
        end if;
    end process;
end comportamento;
```
## Compilação:

[Defina a Top-Level Entity para](#configurar-a-top-level-entity)  flip_flop.

Utilize o *Start Analysis & Synthesis* para compilar o projeto.

> **Start Analysis & Synthesis**: Analisa o projeto procurando por erros de sintaxe e semântica. Faz a extração da netlist e cria um banco de dados com todos arquivos do projeto. Sintetiza e faz o mapeamento da tecnologia para a lógica existente no projeto.

>**Start Analysis & Elaboration**: Analisa o projeto procurando por erros de sintaxe e semântica. Após a execução é possível utilizar o RTL Viewer e navegar pelos arquivos no Project Navigator. 

**Para verificar o circuito resultante da compilação, use:**

- Tools > Net List Viewers > RTL Viewer

## Simulação: 
**Inicie uma simulação e crie os vetores de teste:**

- File > New > Verification/Debugging Files > University Program VWF

[Veja os detalhes sobre simulação na Aula 1][A1simulacao]

## Criação de um projeto hierárquico:

[Crie o arquivo inicial](#criar-um-novo-arquivo) chamado de revisaoLogicaSequencial;


[AULA1]: https://github.com/Insper/DesignComputadores/wiki/Aula-1

[A1simulacao]: https://github.com/Insper/DesignComputadores/wiki/Aula-1#para-simular-o-circuito-crie-uma-nova-simula%C3%A7%C3%A3o