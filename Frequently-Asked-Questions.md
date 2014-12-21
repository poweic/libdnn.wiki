Frequently Asked Questions (FAQ)
=====

### How to install CUDA?
There are currently 2 ways to install CUDA Toolkit on Debian/Ubuntu:
1. *.deb style
2. *.run style
(I personally prefer the second one.)

You can download them on [NVIDIA official website](https://developer.nvidia.com/cuda-downloads).

#### Caution
Install CUDA would potentially cause GUI to crash. (i.e. black screen)  
Make sure you can login(ssh) remotely to fix it if GUI crash on startup.

##### Install CUDA on Debian/Ubuntu using *.deb
(under construction...)

##### Install CUDA on Debian/Ubuntu using *.run
``` bash
sudo apt-get install build-essential
sudo apt-get --purge remove nvidia-*
sudo service lightdm stop
```
Install **CUDA** and **CUDA-samples** under ```/usr/local/cuda-6.5/``` and ```/usr/local/cuda-6.5/samples```, respectively.  
(Unless you completely understand how to change my Makefile.)
```
sudo ./cuda_6.5.14_linux_64.run
sudo service lightdm restart
```