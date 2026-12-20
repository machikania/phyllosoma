# puerulus
MachiKania type PU (aka MachiKania Puerulus) for Waveshare RP2350-PiZero (hereafter referred to as RP2350-PiZero). MachiKania Puerulus for RP2350-PiZero has a video output for HDMI monitor.  
![photo.jpg](photo.jpg)

## MachiKania Puerulus
MachiKania Puerulus is a BASIC compiler for ARMv6-M, especially for Raspberry Pi Pico.

## how to compile 
cmake and make. The pico-sdk (ver 2.3.0 is confirmed for building) with all submodules (execute "Submodule Update" for git clone) is required. In config.cmake, select configuration option to build by enabling "set()" command. Currently, there is following option:  
  
1. set(MACHIKANIA_BUILD rp2350_pizero)  

Add "-DPICO_BOARD=pico2 -DPICO_PLATFORM=rp2350-arm-s" parameter to execute cmake, then execute make.  

## License
Most of codes (written in C) are provided with LGPL 2.1 license, but some codes are provided with the other licenses. See the comment of each file. The files in libdvi directory that came from [the project PicoDVI](https://github.com/Wren6991/PicoDVI) are provided under the BSD 3-Clause License.

## Port assignment
The I/O ports are assigned as follows (note that the GP28-GP40 are not connected to 40 pin GPIO header):

```console
GP0 I/O bit0 / PWM1
GP1 I/O bit1 / PWM2
GP2 I/O bit2 / I2C SDA...I2C1
GP3 I/O bit3 / I2C SCL...I2C1
GP4 I/O bit4 / UART TX...UART1
GP5 I/O bit5 / UART RX...UART1
GP6 I/O bit6 / button4 (DOWN)
GP7 I/O bit7 / PWM3
GP8 I/O bit8 / SPI CS (default)
GP9 I/O bit9
GP10 I/O bit10 / SPI SCK...SPI1
GP11 I/O bit11 / SPI TX(MOSI)...SPI1
GP12 I/O bit12 / SPI RX(MISO)...SPI1
GP13 I/O bit13 / button2 (LEFT)
GP14 I/O bit14 / button6 (FIRE)
GP15 I/O bit15 / button1 (UP)
GP16 I/O bit16
GP17 I/O bit17
GP18 I/O bit18
GP19 I/O bit19 / button3 (RIGHT)
GP20 I/O bit20
GP21 I/O bit21 / button5 (START)
GP22 I/O bit22
GP23 I/O bit23
GP24 I/O bit24
GP25 I/O bit25
GP26 I/O bit26
GP27 I/O bit27 / SOUND OUT

GP28 PIO-USB-P
GP29 PIO-USB-N
GP30 SD-SCLK....SPI1
GP31 SD-DI(MOSI)...SPI1
GP32 DVI-D2-P
GP33 DVI-D2-N
GP34 DVI-D1-P
GP35 DVI-D1-N
GP36 DVI-D0-P
GP37 DVI-D0-N
GP38 DVI-CLK-P
GP39 DVI-CLK-N
GP40 SD-DO(MISO)...SPI1 / (ADC0)
GP41 (SD-D1) / (ADC1)
GP42 (SD-D2) / (ADC2)
GP43 SD-CS / (ADC3)
GP44 DVI-SDA / (ADC4)
GP45 DVI-SCL / (ADC5)
GP46 DVI-CEC / (ADC6)
GP47 (PSRAM-CS) / (ADC7)
```
![RP2350-PiZero_pin.png](RP2350-PiZero_pin.png)  
For more details on the pin layout of the RP2350-PiZero, please refer to [Waveshare's wiki site](https://www.waveshare.com/wiki/RP2350-PiZero).

## Using Keyboard
The puerulus_kb.uf2 firmware supports using USB keyboard. Connect the USB keyboard to Type-C socket of RP2350-PiZero through an USB-OTG cable with power port.

## Using arrow keys for button function
The four arrow keys and S/F keys of keyboard emulate button functions of MachiKania. To change the assignment (which keys are used for which button), edit MACHIKAP.INI (EMULATEBUTTONxx=yyy etc). 

## WAVE audio setting
To avoid blinking of HDMI video output when playing WAVE audio, using "CORE1WAVE" setting in MACHIKAP.INI is recommended.
