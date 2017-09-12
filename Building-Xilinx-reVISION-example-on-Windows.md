### Environment
- SDSoC: 2017.2
- reVISION: https://github.com/Xilinx/xfopencv/commit/6fff91de4e4e4af7d42e1d450e81e95e4d4e16ea


### Via Makefile
- Edit Makefile

  - Before
  ```makefile
  PLATFORM = <path-to-reVISION-platform>
  SDSCC_FLAGS = -sds-pf ${PLATFORM} -std=c++11 ${VERBOSE} \
  -sds-hw "xf::boxfilter<0,3,2,1080, 1920,1>" xf_box_filter_accel.cpp -files ./include/imgproc/xf_box_filter.hpp -clkid 2 -sds-end -dmclkid 2
  
  ...
  
  IDIRS = -I. -I${SYSROOT}/usr/include -I ./include
  LDIRS = --sysroot=${SYSROOT} -L=/lib -L=/usr/lib -Wl,-rpath-link=${SYSROOT}/lib,-rpath-link=${SYSROOT}/usr/lib
  ```

  - After
  ```makefile
  # Specify SDSoC platform name
  PLATFORM = zybo
  # Remove "-std=c++11" flag, which is unnecessary and causes compilation error
  # Specify target os as Linux
  # Fix function name typo (boxfilter -> boxFilter) & include path
  SDSCC_FLAGS = -sds-pf ${PLATFORM} -sds-sys-config linux ${VERBOSE} \
  -sds-hw "xf::boxFilter<0,3,2,1080, 1920,1>" xf_box_filter_accel.cpp -files ../../include/imgproc/xf_box_filter.hpp -clkid 2 -sds-end -dmclkid 2
  
  ...
  
  # Modify include/lib directory
  # You may need to build OpenCV library yourself
  IDIRS = -I. -I../../include -I<Your OpenCV include directory>
  LDIRS = -L<Your OpenCV lib directory>
  ```


- Launch SDx Termial & navigate to source folder
  ```shell
  # Just issue a "make" command and output will be in "sd_card" folder 
  $ make
  ```


### Via SDx IDE
- Select HW-accelerated function ( xF::***() ):

  - Select "Add Hardware Functions" 

  - Expand "Show Includes" section and check include directory of xfOpenCV

  - Enter HW function name into the text box at the top of the dialog

  - Wait a while and select the HW function name from "Matching items:" list

  - Run build


### Copy the content of _sd_card_ folder into SD card & run example
```shell
# SW only
$ /mnt/boxfilter_sw.elf /mnt/im0.jpg
elapsed time 509240218
Minimum error in intensity = 0.000000
Maximum error in intensity = 1.000000
Percentage of pixels above error threshold = 0.000000

# HW accelerated - Nearly 50x speedup
$ /mnt/boxfilter.elf /mnt/im0.jpg
elapsed time 10916094
Minimum error in intensity = 0.000000
Maximum error in intensity = 1.000000
Percentage of pixels above error threshold = 0.000000
```