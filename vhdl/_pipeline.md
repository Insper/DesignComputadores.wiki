**Pipeline:** 

```vhd
library IEEE; 
use IEEE.STD_LOGIC_1164.ALL;

entity pipelineCircuit is
	generic (
		MAX_BIT : natural := 8
	);
	port (DIN : in std_logic_vector(MAX_BIT-1 downto 0);
		  DOUT : out std_logic_vector(MAX_BIT-1 downto 0);
		  ENABLE : in std_logic := '1';
		  CLK,RST : in std_logic);
end entity;

architecture comportamento of pipelineCircuit is
	-- Declarations (optional)
	signal DIN_DOUT : std_logic_vector(MAX_BIT-1 downto 0);
	signal DIN_DOUT2: std_logic_vector(MAX_BIT-1 downto 0);
begin
	-- Component Instantiation Statement (optional)
	-- O mapa de portas precisa ser na mesma posição (ordem)
	--  da definição da entidade no arquivo dela:
	reg1 : entity work.registrador port map (DIN, DIN_DOUT, ENABLE, CLK, RST);
	reg2 : entity work.registrador port map (DIN_DOUT2, DOUT, ENABLE, CLK, RST);
	-- Conexão entre os registradores:
	DIN_DOUT2 <= DIN_DOUT(3 downto 0) & DIN_DOUT(7 downto 4);
end architecture;
```