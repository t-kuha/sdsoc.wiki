Let's migrate fft_single example in Vivado HLS to SDSoC...

- SDSoC version used: 2016.3

- Target Platform: Digilent Zybo (XC7Z010-1CLG400C) with Linux as OS


## 1. Import fft_single example into SDSoC

First off, create an SDSoC project named _fft_single_: 

Choose Zybo as platform:


And Linux as OS:


Locate fft_single example file in: _< SDSoC installation path >/2016.3/Vivado_HLS/examples/design/FFT/fft_single_

Then copy the source files (*.cpp & *.h) into "src" folder of the project.

You may also want to copy data files into the project:

At this point, the project would look like below:


## 2. Optimize
### 2.1 1st try
See whether the project compiles without any modification: _Project -> Build_

The compilation log should look like this: 


### 2.2 Modify code
The error above is due to 


### 2.3 Optimize for performance

Use sds_alloc()


## 3. Build HW & Run it!

- Make sure

- Build

- Copy the contents of _sd_card_ folder & _data_ folder into SDCard.

- Insert the SDCard to your Zynq board & boot Linux

- cd to _/mnt_ & run the program as follows: cd /mnt && /mnt/fft_single

- TEST passed!


***
The SDCard files are available in the repo: _fft_single/sd_card_