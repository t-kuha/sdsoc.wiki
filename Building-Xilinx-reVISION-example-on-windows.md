### Via Makefile
- Edit Makefile


- Launch SDx Termial & navigate to source folder



### Run example
```console
# SW only
root@zybo:~# /mnt/boxfilter_sw.elf /mnt/im0.jpg
elapsed time 509240218
Minimum error in intensity = 0.000000
Maximum error in intensity = 1.000000
Percentage of pixels above error threshold = 0.000000

# HW accelerated - Nearly 50x speedup
root@zybo:~# /mnt/boxfilter.elf /mnt/im0.jpg
elapsed time 10916094
Minimum error in intensity = 0.000000
Maximum error in intensity = 1.000000
Percentage of pixels above error threshold = 0.000000
```