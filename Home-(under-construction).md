# About this repository
This repository is the software part of my DIY digital audio project that features XMOS xCORE embedded processor.
The main objective of this project is to integrate all the major processes required to configure a digital audio device such as a USB DAC or SD audio player. Integrated processes are;

* USB audio class
* Audio sample interpolation
* SPI DAC interface
* User interface with OLED and buttons
* Micro SD disk I/O
* FAT file system
* AVI player
* Flac decoder

As I mentioned in the second item above, one interesting challenge is to implement an audio sample interpolation process by software. In the year 2018, an innovative interpolation technique for audio DAC applications, so-called SSDAC (Super Sampling DAC), was introduced in "トランジスタ技術" magazine, a popular monthly magazine for electronics engineers and hobbyists in Japan. SSDAC doesn't use conventional FIR filter-based interpolation technique but uses cubic spline function to interpolate audio samples. Though the original SSDAC was implemented using FPGA-based hardware logic, I thought it was one of the most suitable applications for XMOS architecture. So I start this project. For detailed information on the original SSDAC, refer [article](https://www.cqpub.co.jp/toragi/2008-2020/tabid/879/Default.html) published in "トランジスタ技術" magazine, issue of October 2018.
 
# Included xTIMEcomposer projects
XTC project                   | Description
---                           | ---
app_usb_sdc_ssdac_xSSDAC-SD-V2| An application for the [hardware](https://github.com/sa9ra1xken/hw_xSSDAC)    
module_adat_rx                | Clone from https://github.com/xcore/sc_adat
module_adat_tx                | Ditto
module_FatFs                  | FAT file system, ported from http://elm-chan.org/fsw/ff/
module_flash_memory_server    | Utility to access a flash memory from application code  
module_hw_support_xSSDAC-SD   | Collection of software to to support [unique hardware](https://github.com/sa9ra1xken/hw_xSSDAC)
module_i2c_shared             | Ported from https://github.com/xcore/sc_i2c 
module_i2c_single_port        | Ditto
module_libFLAC                | Flac codec routines, ported from https://github.com/xiph/flac
module_memory_sharing         | Macros to support shared memory
module_oled_SSD1306           | Controls SSD1306/SSH1160 OLED driver via I2C. Provides four-lines chalacter display function. 
module_operation_console      | User interface consists of OLED display screen and buttons. 
module_queue                  | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/  
module_sd_audio               |
module_sdcard4bit             |
module_sdcardSPI              |
module_spdif_rx               | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/
module_spdif_tx               | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/
module_ssdac                  |
module_usb_audio              | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/
module_usb_device             | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/ 
module_usb_midi               | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/ 
module_usb_shared             | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/
module_xud                    | A patrt of USB Audio Framework, ported from https://www.xmos.com/file/usbaudiodevice-software/