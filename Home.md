## VSDSquadron Mini RISC-V Development Board
[Click Here for Board Link](https://www.vlsisystemdesign.com/vsdsquadronmini/)

![](https://private-user-images.githubusercontent.com/50738659/305700458-02693492-c8b9-44a6-90ef-6c6281721042.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDg0MzE1MzAsIm5iZiI6MTcwODQzMTIzMCwicGF0aCI6Ii81MDczODY1OS8zMDU3MDA0NTgtMDI2OTM0OTItYzhiOS00NGE2LTkwZWYtNmM2MjgxNzIxMDQyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAyMjAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMjIwVDEyMTM1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTdjNzAyMDMzYzE3NTc5MWFiNWZiYTk1ODUwMWRlMzcxNWYzNWIwODA4Y2ViY2EwMGNmMjE4N2MzMzhjZjlhMDgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.6hpHFsHFQVyHFEJDU7dzOIIl2Gyrg5-tfeKxcVQqVxc)

BOARD SPECIFICATIONS:

| Tech specs   |   |    |
|------------|------------|------------|
| **Board** | Name     | VSDSquadron Mini    |
|      | SKU    | VSDSQM    |
| **Microcontroller**    | CH32V003F4U6 chip with 32-bit RISC-V core based on RV32EC instruction set    |     |
| **USB connector** | USB 2.0 Type-C    |     |
| **Pins**     | Built-in LED Pin     | 1X onboard user led (PD6)     |
|      | Digital I/O pins     | 15     |
|      | Analog I/O pins     | 10-bit ADC, PD0-PD7, PA1, PA2, PC4     |
|      | PWM pins     | 14X     |
|      | External interrupts     | 	8 external interrupt edge detectors, but it only maps one external interrupt to 18 I/O ports     |
| **Communication**     | USART     | 	1x, PD6(RX), PD5(TX)     |
|      | I2C     | 1x, PC1(SDA), PC2(SCL)    |
|      | SPI     | 1x, PC5(SCK), PC1(NSS), PC6(MOSI), PC7(MISO)     |
|      | Programmer/debugger     | Onboard RISC-V programmer/debugger, USB to TTL serial port support     |
| **Power**     | I/O voltage     | 3.3 V    |
|      | Input voltage (nominal)     | 5 V    |
|      | Source Current per I/O Pin    | 8 mA     |
|      | Sink Current per I/O Pin     | 8 mA     |
| **Clock speed**     | Processor    | 24 MHz     |
| **Memory**     | SRAM     | 2kb onchip volatile sram,16kb external program memory     |
   

This repo is intended to document the weekly progress.

### The first online meet was held on 16th of Feb 2024 @6PM

<details>
    <summary> TASK 1 </summary>
     (16-02-2024 to 20-02-2024)
 
1) install Yosys 

2) install iverilog 

3) install gtkwave

### CLONING RISC-V GNU TOOLCHAIN

# To install git 
```sudo apt install git-all```   

 



### INSTALLING YOSYS, IVERILOG & GTKWAVE.

### 1.YOSYS


```git clone https://github.com/YosysHQ/yosys.git```

```cd yosys``` 

```sudo apt install make```

```sudo apt-get install build-essential clang bison flex \libreadline-dev gawk tcl-dev libffi-dev git \ graphviz xdot pkg-config python3 libboost-system-dev\libboost-python-dev libboost-filesystem-dev zlib1g-dev```

```make config-gcc```

```make``` 

```sudo make install```



### 2.iVerilog
*installing iVerilog*

```sudo apt update```

```sudo apt-get install iverilog```


### 3.GTkWave
*installing GTkWave*

``` sudo apt-get install gtkwave ```


</details>
