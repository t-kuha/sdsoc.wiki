Let's migrate fft_single example in Vivado HLS to SDSoC...

## 1. Import fft_single example into SDSoC

First, create an SDSoC project named _fft_single_: 

Locate fft_single example file in: _< SDSoC installation path >/2016.3/Vivado_HLS/examples/design/FFT/fft_single_

Then copy the source files (*.cpp & *.h) into "src" folder of the project.


## 2. Optimize
### 2.1 1st try
See whether the project compiles without any modification: _Project -> Build_

The result should look like this: 


### 2.2 Modify code
The error above is due to 


### 2.3 Optimize for performance

Use sds_alloc()


## 3. Run it!
- Copy the contents of _sd_card_ folder & _data_ folder into SDCard.

- Insert the SDCard to your Zynq board & boot Linux

- cd to _/mnt_ & run the program as follows: cd /mnt && /mnt/fft_single

- TEST passed!


***
SDSoC version used: 2016.3

Target Platform: Digilent Zybo (XC7Z010-1CLG400C) with Linux as OS