Let's migrate _fft_single_ example in Vivado HLS to SDSoC...

- SDSoC version used: 2016.3

- Target Platform: Digilent Zybo (XC7Z010-1CLG400C) with Linux as OS


## 1. Import fft_single example into SDSoC

First off, create an SDSoC project named _fft_single_: 

![Create SDSoC Project](image/11.png)

Choose Zybo as platform:

![Select Zybo](image/12.png)

... and Linux SMP as Software platform:

![Select Linux SMP](image/13.png)

... we do not use Templates (select Empty Application):

![Select Empty Application](image/14.png)

Locate fft_single example files in: _< SDSoC installation path >/2016.3/Vivado_HLS/examples/design/FFT/fft_single_

![Example source files](image/15.png)

Then copy the source files (*.cpp & *.h) into "src" folder of the project.

![Copy source files](image/16.png)

You may also want to copy data files into the project:

![Copy data folder](image/17.png)

In SDx Project Settings, select _fft_top()_ as HW functions, leaving clock frequency as default:

![Specify HW function](image/18.png)

For quick iteration, uncheck _Generate bitsream_ & _Generate SD card image_ and check _Estimate Performance_

![Project settings](image/19.png)

At this point, the project would look like below:

![Project overview](image/110.png)

## 2. Optimize
### 2.1 1st try
See whether the project compiles without any modification: _Project -> Build_

The compilation log (sds_fft_top.log) should look like this with some WARNINGs and ERRORs: 

![Part of SDS log](image/201.png)

### 2.2 Modify code
We now have to resolve these WARNINGs & ERRORs...



### 2.3 Optimize for performance

To reduce data transaction time, use sds_alloc() to allocate memory for in/out data:



.. and remember to release those memories using sds_free()...
`//    static cmpxDataIn xn_input[SAMPLES];`
`//    static cmpxDataOut xk_output[SAMPLES];`
    `float* in_re = (float*) sds_alloc(SAMPLES*sizeof(float));`
    `float* in_im = (float*) sds_alloc(SAMPLES*sizeof(float));`
    `float* out_re = (float*) sds_alloc(SAMPLES*sizeof(float));`
    `float* out_im = (float*) sds_alloc(SAMPLES*sizeof(float));`


## 3. Build HW & Run it!

- Make sure _Generate bitsream_ & _Generate SD card image_ are checked in _Options_ section of _SDx Project Setting_.

- Build: _Project -> Build_

- Copy the contents of _sd_card_ folder & _data_ folder into SD card.

- Insert the SD card to your Zybo & power on to boot Linux.

- cd to /mnt (where the program is located) & run the program as follows: _cd /mnt && /mnt/fft_single_

- TEST passed!


***
The SDCard files are available in the repo: _fft_single/sd_card_