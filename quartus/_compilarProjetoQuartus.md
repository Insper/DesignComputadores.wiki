<a name="inicio"></a>

## Compilação:

No Quartus, a compilação pode ser feita de três formas:

*`Start Compilation`*: Faz a compilação completa. Isso inclui: análise sintática, criação da netlist, roteamento para a tecnologia escolhida (_fitter_), verificação das restrições de temporização do projeto, alocação dos pinos da FPGA, geração do arquivo _assembly_ para gravar a FPGA, etc ...

*`Start Analysis & Elaboration`*: Analisa o projeto procurando por erros de sintaxe e semântica. Também executa a elaboração, que é a identificação da hierárquia criada. Após a execução, é possível utilizar o RTL Viewer e navegar pelos arquivos no Project Navigator.

*`Start Analysis & Synthesis`*: Analisa o projeto procurando por erros de sintaxe e semântica. Faz a extração da netlist e cria um banco de dados com todos arquivos do projeto. Também faz o mapeamento do projeto para a arquitetura alvo (síntese). Após a execução, é possível fazer a simulação do circuito criado.

-   Clique no ícone escolhido:
    -   Aguarde a finalização do processo;
    -   Verifique se ocorreu algum erro.

![Imagem da Tela de Compilação](imagensQuartus/telaCompilacao-1.png)

<!--- [[imagens/Aula1/TelaAnalysisElaboration.png|Imagem da Tela]]  -->
<br><br>

**Para verificar o circuito resultante da compilação, use:**

-   Tools > Net List Viewers > RTL Viewer

![Imagem do Menu](imagensQuartus/rtlViewerMenu.png)

<br><br><br>

**Fluxo da compilação (compilation flow) do Quartus Prime**

![Imagem do Menu](imagensQuartus/designFlowQuartus-1_svg.png)

<a name="fimDocumento"></a> [Ir para o início do documento](#inicio).

<!--- (inicio dos links)  -->
