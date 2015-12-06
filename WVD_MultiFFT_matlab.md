close all;
clear all;
%sig1 = zeros(1024,1);

xn_re_regarray_latched=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA_Rev135\xn_re_regarray_latched.txt');
xn_re_series=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA_Rev135\xn_re_file.txt');

% sig1(1)=8020; %xn_latched(0)
% sig1(2)=7655; %xn_latched(1)  
% sig1(3)=7093; %xn_latched(2)
% sig1(4)=6343; %xn_latched(3)
% 
% sig1(1021)=-7847; %xn_latched(1020)
% sig1(1022)=-4859; %xn_latched(1021)
% sig1(1023)=4579; %xn_latched(1022)
% sig1(1024)=7934; %xn_latched(1023)

sig1=xn_re_regarray_latched;
sig1ups=zeros(2048,1);

for idxsample=1:1024
    sig1ups(2*idxsample-1:2*idxsample)=sig1(idxsample); %Tekil ornekler gercek ornekler
end
sig=sig1ups;

x1 = sig;
x2 = circshift(flipud(sig),1); %Burada +1 ile örnekler sağa kayıyor. Yani 1. örnek 0, 2. örnek ise eski 1. örnek oluyor. 
x2(1)=0;

out=x1.*x2;
out_vhdl=floor(out/(2^14));
outvhdl_yanlis=circshift(out_vhdl,1);
outvhdl_yanlis(1)=0;

out_vhdl_fftshifted=fftshift(out_vhdl);

wigX1 = (fft(out_vhdl));
wigX1_kaymis = (fft(outvhdl_yanlis));
wigX1_fftshifted = (fft(out_vhdl_fftshifted));

figure;
plot(real(wigX1));
title('wigX1');
figure;
plot(real(wigX1_kaymis));
title('wigX1 kaymis');
figure;
plot(real(wigX1_fftshifted));
title('wigX1 fftshifted');

figure;
t = linspace(-50,50,1024);
y = sinc(5*t);
plot(t,y);
xlabel('Time (sec)');ylabel('Amplitude'); title('Sinc Function')


fs=(245.76/2)*1e6;%100e6;
NFFT=2048;

fb=2.5e6;%başlangıc frekansı
fbwf=8.3e6;%bir frame icin bandwidth
fc=fb+fbwf/2;%7.5e6;
fcbin=round(((NFFT/2)/(fs/2))*fc)

modelsim_fcbin=156;
modelsimfc=modelsim_fcbin/((NFFT/2)/(fs/2))

%Asagidaki degerler ile modelsimde fcbin=111 oluyor ve imajinel bileşen 0 oluyor. Ancak real bileşenin max değeri negatif oluyor.
% constant DeltaF: real:=20.0e+6;
% constant tm: real:=100.0e-6;
% constant fif: real:=12.5e+6;
% constant	clk_ext_period							: time:=4.069 ns;
% constant adc_ts_cnt_max 						: natural :=1;
