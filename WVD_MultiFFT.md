library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

-- synthesis translate_off
use std.textio.all;
-- synthesis translate_on

library work;
use work.LPI_Global_Variables_pkg.all;


library UNISIM;
use UNISIM.VComponents.all;

entity WVD_MultiFFT is 
	port(
		clk									: in std_logic;
		rst									: in std_logic;
		adc_dv								: in	std_logic;
		adc_dout1							: in	signed(FMC150_bit_resolution-1 downto 0);
		adc_dout2							: in	signed(FMC150_bit_resolution-1 downto 0);
		WVD_xk_dv							: out std_logic_vector(NumberOfFFTCores-1 downto 0);
		WVD_xk_index						: out fft_indexarray_type(NumberOfFFTCores -1 downto 0);
		WVD_xk_re							: out fft_outputarray_type(NumberOfFFTCores -1 downto 0);
		signal_found						: out std_logic_vector(6 downto 0)
		--fft_cores_en_out				: out std_logic_vector(20-1 downto 0)
	);
end WVD_MultiFFT;

architecture behavioral of WVD_MultiFFT is

	--component fft_core_256bin_3ofs is
	component fft_core_256bin_3ofs_12bit is
	  port (
	    clk : in std_logic := 'X'; 
	    --ce : in STD_LOGIC := 'X'; 
	    start : in std_logic := 'X'; 
	    fwd_inv : in std_logic := 'X'; 
	    fwd_inv_we : in std_logic := 'X'; 
	    rfd : out std_logic; 
	    busy : out std_logic; 
	    edone : out std_logic; 
	    done : out std_logic; 
	    dv : out std_logic; 
	    xn_re : in std_logic_vector ( FMC150_bit_resolution-1 downto 0 ); 
	    xn_im : in std_logic_vector ( FMC150_bit_resolution-1 downto 0 ); 
	    xn_index : out std_logic_vector ( fft_log2N_bitwidth-1 downto 0 ); 
	    xk_index : out std_logic_vector ( fft_log2N_bitwidth-1 downto 0 ); 
	    xk_re : out std_logic_vector ( fft_xn_bitwidth+fft_log2N_bitwidth downto 0 ); 
	    xk_im : out std_logic_vector ( fft_xn_bitwidth+fft_log2N_bitwidth downto 0 ) 
	  );
	end component fft_core_256bin_3ofs_12bit;
	
	--signal clk,rst 													: std_logic;
-- 	signal fft_cores_start											: std_logic:='0';
-- 	constant fft_core_en_number_max								: integer:=20;
-- 	signal fft_core_en_number 										: natural range 0 to fft_core_en_number_max-1:=0;
-- 	signal fft_cores_en												: std_logic_vector(fft_core_en_number_max-1 downto 0):=(others =>'0');

 	signal adc_sample_cnt_for_nextFFT_SRload 					: natural range 0 to adc_sample_cnt_for_nextFFT_SRload_max-1:=adc_sample_cnt_for_nextFFT_SRload_max-1;
-- 	constant adc_sample_cnt_for_allFFT_SRload_max			: integer :=fft_core_en_number_max*adc_sample_cnt_for_nextFFT_SRload_max;
-- 	signal adc_sample_cnt_for_allFFT_SRload 					: natural range 0 to adc_sample_cnt_for_allFFT_SRload_max-1:=adc_sample_cnt_for_allFFT_SRload_max-1;
-- 	constant adc_sample_cnt_for_allFFT_SRload_maxforload	: integer :=2048-1;
-- 	
	-- FFT signals
	signal din1,din2: fft_inputarray_type(0 to NumberOfFFTCores -1):=(others => (others => '0'));
	signal xn_re: fft_inputarray_type(0 to NumberOfFFTCores -1):=(others => (others => '0'));
	signal xn_im: fft_inputarray_type(0 to NumberOfFFTCores -1):=(others => (others => '0'));
 	signal start_FFTCores: std_logic_vector(NumberOfFFTCores-1 downto 0):=(others=>'0');
	--signal unload: std_logic_vector(NumberOfFFTCores-1 downto 0):=(others=>'0');
-- 	signal fwd_inv:  std_logic_vector(NumberOfFFTCores-1 downto 0):=(others=>'1');--bu deger fwd_inv_we=1 olursa yazilir. Yoksa default kalir.(Default=1)
-- 	signal fwd_inv_we:  std_logic_vector(NumberOfFFTCores-1 downto 0):=(others=>'0');
	--signal scale_sch:  std_logic_vector(13 downto 0);
	--signal scale_sch_we:  std_logic;
	signal xk_re:  fft_outputarray_type(NumberOfFFTCores -1 downto 0);
	signal xk_im:  fft_outputarray_type(NumberOfFFTCores -1 downto 0);
	signal xn_index:  fft_indexarray_type(NumberOfFFTCores -1 downto 0);
	signal xk_index:  fft_indexarray_type(NumberOfFFTCores -1 downto 0);
	signal rfd:  std_logic_vector(NumberOfFFTCores-1 downto 0);
	signal busy:  std_logic_vector(NumberOfFFTCores-1 downto 0);
	signal xk_dv:  std_logic_vector(NumberOfFFTCores-1 downto 0);
	signal edone:  std_logic_vector(NumberOfFFTCores-1 downto 0);
	signal done:  std_logic_vector(NumberOfFFTCores-1 downto 0);
	
-- 	-- FFT signals
-- 	signal din1,din2: std_logic_vector(fft_xn_bitwidth-1 downto 0):= (others => '0');
-- 	signal xn_re: std_logic_vector(fft_xn_bitwidth-1 downto 0):= (others => '0');
-- 	signal xn_im: std_logic_vector(fft_xn_bitwidth-1 downto 0):= (others => '0');
 	--signal start_FFTCore0: std_logic:='0';
-- 	--signal unload: std_logic;
-- -- 	signal fwd_inv:  std_logic:='1';--bu deger fwd_inv_we=1 olursa yazilir. Yoksa default kalir.(Default=1)
-- -- 	signal fwd_inv_we:  std_logic:='0';
-- 	--signal scale_sch:  std_logic_vector(13 downto 0);
-- 	--signal scale_sch_we:  std_logic;
-- 	signal xk_re:  std_logic_vector(fft_xn_bitwidth+fft_log2N_bitwidth downto 0);
-- 	signal xk_im:  std_logic_vector(fft_xn_bitwidth+fft_log2N_bitwidth downto 0);
-- 	signal xn_index:  std_logic_vector(fft_log2N_bitwidth-1 downto 0);
-- 	signal xk_index:  std_logic_vector(fft_log2N_bitwidth-1 downto 0);
-- 	signal rfd:  std_logic;
-- 	signal busy:  std_logic;
-- 	signal xk_dv:  std_logic;
-- 	signal edone:  std_logic;
-- 	signal done:  std_logic;
-- 	signal abs_fft: signed(2*xk_re'length-1 downto 0):=(others => '0');
 	signal xk_re_regarray: fft_outputarray_type(fft_size_N -1 downto 0):=(others => (others => '0'));
		
	--signal adc_dv: std_logic;
	--signal adc_dout1: signed(FMC150_bit_resolution-1 downto 0);
	--signal adc_dout2: signed(FMC150_bit_resolution-1 downto 0);
	
	signal xn_re_regarray: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
	--signal xn_re_regarray_latched: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
	--signal xn_re_regarray_latched0_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
	--signal xn_re_regarray_latched0_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
	signal xn_re_regarray_latched: fft_multicore_inputarray_type(NumberOfFFTCores-1 downto 0):=(others => (others => (others => '0')));
	signal xn_re_regarray_latched_toleft: fft_multicore_inputarray_type(NumberOfFFTCores-1 downto 0):=(others => (others => (others => '0')));
	signal xn_re_regarray_latched_toright: fft_multicore_inputarray_type(NumberOfFFTCores-1 downto 0):=(others => (others => (others => '0')));
-- 	signal xn_re_regarray_latched3_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched4_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched5_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched6_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched7_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched8_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched9_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched10_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched11_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched12_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched13_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched14_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched15_toleft: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched1_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched2_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched3_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched4_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched5_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched6_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched7_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched8_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched9_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched10_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched11_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched12_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched13_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched14_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
-- 	signal xn_re_regarray_latched15_toright: fft_inputarray_type(0 to fft_size_N/2 -1):=(others => (others => '0'));
	
	signal adc_datacount_before_fftstart : natural range 0 to fft_size_N/2 -1 :=0;-- fft_size_N-1 den 3 tane fazla (din1,din2,din3 icin)
	signal adc_datacount_before_fftstart_OK : std_logic:='0';
	
	-- synthesis translate_off
	file xn_re_regarray_latched_file : text;
	shared variable xn_re_regarray_latched_line: line;
	file xn_re_file : text;
	shared variable xn_re_line: line;
	signal xn_equal_0_var		: natural range 0 to 16:= 0;
	file xk_re_regarray_file : text;
	shared variable xk_re_regarray_line: line;
	-- synthesis translate_on
	
	
begin	

	WVD_xk_dv<=xk_dv;
	WVD_xk_index<=xk_index;
	WVD_xk_re<=xk_re;

-- fft_cores_en_out <= fft_cores_en;

-- load sonrası ara ornekler icin her ornegin iki defa kullanılması ve ters cevrilip carpilması var.
-- Carpma oncesi bir ornek kaydırılır ve boylece gercek orneklerin ustuste gelmesi saglanır

	fft_gen: for FFTCoreNo in 0 to NumberOfFFTCores-1 generate
	begin
		--xfft_enty : fft_core_2048bin_3ofs 
		xfft_enty : fft_core_256bin_3ofs_12bit 
		port map (
			clk => clk,
			--ce => '1', --fft_ce,--adc_dv
			start => start_FFTCores(FFTCoreNo),--hep bir kalsın
			--unload => unload,
			fwd_inv => '1',--gerek yok
			fwd_inv_we => '0',--gerek yok
			rfd => rfd(FFTCoreNo),
			busy => busy(FFTCoreNo),--gerek yok
			edone => edone(FFTCoreNo),
			done => done(FFTCoreNo),
			dv => xk_dv(FFTCoreNo),
			xn_re => xn_re(FFTCoreNo),
			xn_im => xn_im(FFTCoreNo),
			xn_index => xn_index(FFTCoreNo),--xn degerleri bu degerden 3 clk sonra konulmalı (rfd kullanılabilir)
			xk_index => xk_index(FFTCoreNo),
			xk_re => xk_re(FFTCoreNo),
			xk_im => xk_im(FFTCoreNo)
		);
	end generate;
	
-- 	xfft_enty :  fft_core_2048bin_3ofs 
-- 	--xfft_enty : entity work.fft_core_2048bin_3ofs 
-- 	port map (
-- 		clk => clk,
-- --		ce => fft_ce,--adc_dv
-- 		start => start_FFTCore0,--hep bir kalsın
-- 		--unload => unload,
-- 		fwd_inv => '1',--gerek yok
-- 		fwd_inv_we => '0',--gerek yok
-- 		rfd => rfd,
-- 		busy => busy,--gerek yok
-- 		edone => edone,
-- 		done => done,
-- 		dv => xk_dv,
-- 		xn_re => xn_re,
-- 		xn_im => xn_im,
-- 		xn_index => xn_index,--xn degerleri bu degerden 3 clk sonra konulmalı (rfd kullanılabilir)
-- 		xk_index => xk_index,
-- 		xk_re => xk_re,
-- 		xk_im => xk_im
-- 	);
	
	
	-- 16 tane fft core calisacak. 64 ornek gecince bir sonraki fft core start edilecek
	process(clk)
	begin
		if rising_edge(clk) then
			if rst='0' then
				--start_FFTCores(0)<='0';
				adc_datacount_before_fftstart<=0;
				adc_datacount_before_fftstart_OK<='0';
				start_FFTCores <= (others =>'0');
				adc_sample_cnt_for_nextFFT_SRload<=0;
			else
				if start_FFTCores(0) = '0' then
					if adc_dv = '1' then
						if adc_datacount_before_fftstart= fft_size_N/2 -1 then -- Latch register ici 0 degil örneklerle dolsun diye bekleniyor
							start_FFTCores(0) <= '1';--Sadece bir pulse olması yeterli aslında. Sonra 0 yapılsa da core calismaya devam ediyor.
							adc_datacount_before_fftstart_OK<='1';
						else
							adc_datacount_before_fftstart<=adc_datacount_before_fftstart+1;
						end if;				
					end if;
				end if;
				if adc_dv = '1' then
					xn_re_regarray(fft_size_N/2 -1) <= std_logic_vector(adc_dout1);
					xn_re_regarray(0 to fft_size_N/2 -2) <= xn_re_regarray(1 to fft_size_N/2 -1);
				end if;
				if start_FFTCores(NumberOfFFTCores-1) = '0' then
					if start_FFTCores(0) = '1' then
						if adc_dv = '1' then
							if adc_sample_cnt_for_nextFFT_SRload= adc_sample_cnt_for_nextFFT_SRload_max-1 then
								adc_sample_cnt_for_nextFFT_SRload<=0;
								start_FFTCores(NumberOfFFTCores-1 downto 1)<=start_FFTCores(NumberOfFFTCores-2 downto 0);
								--start_FFTCores(0)<='1';
							else
								adc_sample_cnt_for_nextFFT_SRload<=adc_sample_cnt_for_nextFFT_SRload+1;
							end if;
						end if;
					end if;
				end if;
			end if;
		end if;
	end process;
	
	wvd_calc_gen: for FFTCoreNo in 0 to NumberOfFFTCores-1 generate
		process(clk)
			variable xn_latches_mult_var		: signed(2*fft_xn_bitwidth-1 downto 0) := (others => '0');
		begin
			if rising_edge(clk) then
				if rst='0' then
					xn_re(FFTCoreNo) <= std_logic_vector(to_unsigned((0),fft_xn_bitwidth));
				else
					if start_FFTCores(FFTCoreNo)='1' then--bu satir start basladiktan sonra kaymalar gercelesin diye eklendi
						if rfd(FFTCoreNo)='0' then -- and (adc_datacount_before_fftstart_OK='1') then-- or (rfd='1' and (xn_index=std_logic_vector(to_unsigned((2**fft_log2N_bitwidth-1),fft_log2N_bitwidth)))) then
							xn_re_regarray_latched(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);
							xn_re_regarray_latched_toleft(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);
							xn_re_regarray_latched_toright(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);
						else --if(rfd(FFTCoreNo)='1') then -- xn_index=2047 olunca ust bolum mu alt bolum mu calisacak?
							-- a'lar gercek örnek b'ler ise ups. Ust satırda 0a ile 0 carpildi. 0b ile 1023b, 1a ile 1023a, 1b ile 1022b, 2a ile 1022a ... carpilacak
							-- 0a	0b		1a		1b 	2a		2b		...	511a	511b	512a	512b	513a	...	1021b	1022a	1022b	1023a 1023b
							-- 0	1023b 1023a	1022b	1022a	1021b	...	513a	512b	512a	511b	511a	...	2b		2a		1b		1a		0b
							--fft shift sonrası asagidaki sıra ile xn_re uretilir
							-- 512a	512b	513a	...	1021b	1022a	1022b	1023a 1023b	0a	0b		1a		1b 	2a		2b		...	511a	511b	
							-- 512a	511b	511a	...	2b		2a		1b		1a		0b		0	1023b 1023a	1022b	1022a	1021b	...	513a	512b	
							xn_latches_mult_var:=signed(xn_re_regarray_latched_toleft(FFTCoreNo)(fft_size_N/4))*signed(xn_re_regarray_latched_toright(FFTCoreNo)(fft_size_N/4));
							if xn_index(FFTCoreNo)=std_logic_vector(to_unsigned((2**fft_log2N_bitwidth-1),fft_log2N_bitwidth)) then
								xn_re_regarray_latched(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);--silinebilir. debug icin konuldu.
								xn_re_regarray_latched_toleft(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);
								xn_re_regarray_latched_toright(FFTCoreNo)<=xn_re_regarray(0 to fft_size_N/2 -1);
							elsif xn_index(FFTCoreNo)(0)='1' then -- Tek sayılarda bir sonraki carpma icin toleft sola kaydırılıyor. 1024 örnek ile 2048 carpma yapmak icin
								xn_re_regarray_latched_toleft(FFTCoreNo)(0 to fft_size_N/2-2)<=xn_re_regarray_latched_toleft(FFTCoreNo)(1 to fft_size_N/2-1);
								xn_re_regarray_latched_toleft(FFTCoreNo)(fft_size_N/2-1)<=xn_re_regarray_latched_toleft(FFTCoreNo)(0);
							else--if xn_index(FFTCoreNo)(0)='0' then -- Cift sayılarda bir sonraki carpma icin toright saga kaydırılıyor. 1024 örnek ile 2048 carpma yapmak icin
								xn_re_regarray_latched_toright(FFTCoreNo)(1 to fft_size_N/2-1)<=xn_re_regarray_latched_toright(FFTCoreNo)(0 to fft_size_N/2-2);	
								xn_re_regarray_latched_toright(FFTCoreNo)(0)<=xn_re_regarray_latched_toright(FFTCoreNo)(fft_size_N/2-1);	
							end if;
							if xn_index(FFTCoreNo) = std_logic_vector(to_unsigned((fft_size_N/2),fft_log2N_bitwidth)) then -- 0-511 normal ama 512. ornek 0 olarak giriliyor. Boylece WVD sonucu real olacak
								din1(FFTCoreNo) <= std_logic_vector(to_unsigned((0),fft_xn_bitwidth));
							else
								din1(FFTCoreNo)<=std_logic_vector(xn_latches_mult_var(2*fft_xn_bitwidth-1 downto fft_xn_bitwidth));
								--din1<=(xn_re_regarray_latched0_toleft(0)); --Bu satır STFT yapmak icin
							end if;
							din2(FFTCoreNo)<=din1(FFTCoreNo);
							xn_re(FFTCoreNo)<=din2(FFTCoreNo);
						end if;
					end if;
				end if;
			end if;
		end process;
		
	end  generate;

	
	process(clk)
	begin
		if rising_edge(clk) then
			if xk_dv(0)='1' and edone(0) = '0' then
				xk_re_regarray(to_integer(unsigned(xk_index(0))))<=(xk_re(0));
			end if;
		end if;
	end process;
	
	signal_found(6) <= '1' when signed(xn_re_regarray_latched(0)(0)) > to_signed(50, fft_input_type'length) else '0';
	signal_found(5) <= '1' when signed(xk_re_regarray(0)) > to_signed(500, fft_output_type'length) else '0';
	signal_found(4 downto 0) <= (others=>'0');--"00000";
	
-- synthesis translate_off
	process
	begin
		if (start_FFTCores(0)/='1') then
			wait until start_FFTCores(0) = '1';
			file_open(xn_re_file,"xn_re_file.txt", WRITE_MODE);
			xn_equal_0_var<=0;
		end if;
		if xn_index(0) = std_logic_vector(to_unsigned((2),fft_log2N_bitwidth)) then
			xn_equal_0_var<=xn_equal_0_var+1;
		end if;
		if xn_equal_0_var=1 or ( xn_equal_0_var=2  and  xn_index(0) <= std_logic_vector(to_unsigned((2),fft_log2N_bitwidth)) ) then
			write(xn_re_line, to_integer(signed(xn_re(0))), right, 14);
			writeline(xn_re_file, xn_re_line);
		elsif xn_equal_0_var=2 then
			file_close(xn_re_file);
			wait;
		end if;
		wait for clk_ext_period;
	end process;
	
	process
	begin
		if (rfd(0)/='1') then
			wait until rfd(0) = '1';
		end if;
		file_open(xn_re_regarray_latched_file,"xn_re_regarray_latched.txt", WRITE_MODE);
		
		for indexn in 0 to (fft_size_N/2-1) loop
			--for time_index in 0 to (stft_image_timewidth-1) loop
				write(xn_re_regarray_latched_line, to_integer(signed(xn_re_regarray_latched(0)(indexn))), right, 14);
				--write(stft_re_vectors_line, character'val(9));-- Tab character
			--end loop;
			writeline(xn_re_regarray_latched_file, xn_re_regarray_latched_line);
		end loop;
		file_close(xn_re_regarray_latched_file);
		wait;
	end process;
	
	process
	begin
		if (edone(0)/='1') then
			wait until edone(0) = '1';
		end if;
		if (to_integer(unsigned(xk_index(0))) /= 1024) then
			wait until (to_integer(unsigned(xk_index(0))) = 1024);
		end if;
		file_open(xk_re_regarray_file,"xk_re_regarray.txt", WRITE_MODE);
		--xk_re_regarray(to_integer(unsigned(xk_index)))<=signed(xk_re);
		for indexk in 0 to (fft_size_N/2-1) loop
			write(xk_re_regarray_line, to_integer(signed(xk_re_regarray(indexk))), right, 14);
			writeline(xk_re_regarray_file, xk_re_regarray_line);
		end loop;
		file_close(xk_re_regarray_file);
		wait;
	end process;
	
-- synthesis translate_on

-- -- 20 tane fft core calisacak. 103 ornek gecince bir sonraki fft core onundeki shift register icin load enable üretilecek
-- process(clk,rst)
-- begin
-- 	if rst='0' then
-- 		adc_sample_cnt_for_allFFT_SRload <= 0;
-- 		fft_cores_en<=(others =>'0');
-- 		fft_core_en_number<=0;
-- 		adc_sample_cnt_for_nextFFT_SRload<=adc_sample_cnt_for_nextFFT_SRload_max-1;
-- 		fft_cores_start<='0';
-- 	elsif rising_edge(clk) then
-- 		if adc_sample_cnt_for_allFFT_SRload = adc_sample_cnt_for_allFFT_SRload_max-1 then
-- 			adc_sample_cnt_for_allFFT_SRload<=0;
-- 		else
-- 			adc_sample_cnt_for_allFFT_SRload<=adc_sample_cnt_for_allFFT_SRload+1;
-- 			if adc_sample_cnt_for_allFFT_SRload < adc_sample_cnt_for_allFFT_SRload_maxforload then
-- 				fft_cores_start<='1';--ce sinyaline baglanacak. Start sinyaline baglanınca olmuyor
-- 			else
-- 				fft_cores_start<='0';
-- 			end if;
-- 		end if;
-- 		
-- 		if fft_cores_start='1' then
-- 			if adc_sample_cnt_for_nextFFT_SRload = adc_sample_cnt_for_nextFFT_SRload_max-1 then
-- 				adc_sample_cnt_for_nextFFT_SRload<=0;
-- 				if fft_core_en_number=fft_core_en_number_max-1 then
-- 					fft_core_en_number<=0;
-- 				else
-- 					fft_core_en_number<=fft_core_en_number+1;
-- 				end if;	
-- 				fft_cores_en(fft_core_en_number)<='1';
-- 			else
-- 				adc_sample_cnt_for_nextFFT_SRload<=adc_sample_cnt_for_nextFFT_SRload+1;
-- 				fft_cores_en<=(others =>'0');
-- 			end if;
-- 		else
-- 			fft_cores_en<=(others =>'0');
-- 			fft_core_en_number<=0;
-- 			adc_sample_cnt_for_nextFFT_SRload<=adc_sample_cnt_for_nextFFT_SRload_max-1;
-- 		end if;
-- 	end if;
-- end process;


	
end behavioral;