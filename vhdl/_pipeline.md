**Pipeline:**

```vhd
llibrary IEEE;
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
	signal DOUT_REG1 : std_logic_vector(MAX_BIT-1 downto 0);
	signal DIN_REG2  : std_logic_vector(MAX_BIT-1 downto 0);
begin

	-- Component Instantiation Statement (optional)
		-- O mapa de portas precisa ser na mesma posicao (ordem) da definicao da entidade no arquivo dela.
		registradorEntrada : entity work.registrador port map (DIN, DOUT_REG1, ENABLE, CLK, RST);
		registradorSaida   : entity work.registrador port map (DIN_REG2, DOUT, ENABLE, CLK, RST);
		DIN_REG2 <= DOUT_REG1(3 downto 0) & DOUT_REG1(7 downto 4);

		-- Ou utilizar o mapeamento completo.
		-- registradorEntrada : entity work.registrador port map (DIN => DIN, DOUT_REG1 (3 downto 0) & DOUT_REG1 (7 downto 4) => DIN_REG2, ENABLE => ENABLE, CLK => CLK, RESET => RST);		

end architecture;
```
