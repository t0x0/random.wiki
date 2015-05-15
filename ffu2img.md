[ffu2img](https://github.com/t0x0/random/blob/master/ffu2img.py) is a simple python script that converts Microsoft's FFU format to the standardized raw img format. IMG files are what you get from dd - just raw sectors. FFU involves a bunch of validation, verification, signing, sparse file expansion and has deduplication features. It was originally designed for imaging embedded devices like phones, but it seems that it will be available for all Windows devices now.  

I naively thought I could get away with ignoring the block destination information supplied in the FFU and just outputting the raw sectors in the order that they exist in the FFU, but that did not work out. Even after adding in the block management, the output file didn't look right. Finally got it sorted today, and it looks to be working. I compared it to a disk image created with DISM/ImgMount, and it matches now.  

Use by downloading the FFU image and running  
\>python ffu2img.py Flash.FFU  
or  
\>python ffu2img.py Flash.FFU RPi.IMG  

The first example will output Flash.IMG, while the second will output RPi.IMG. You can write the file to your device of choice using dd. I have not been able to test on an actual Pi2, but I can mount the file, and it shows all the expected partitions, so it should work. Please test and report your results, if possible.  

Logs will be written to ffu2img.log on every run. They will overwrite any existing file of that name.

Interesting bit of info - the Raspberry Pi 2 Windows 10 image doesn't have hardly any MBR, since the Pi2 uses an internal bootloader. No need for boot code.

FFU documentation is available here:  
https://msdn.microsoft.com/en-us/library/windows/hardware/dn757539(v=vs.85).aspx  
https://msdn.microsoft.com/en-us/library/windows/hardware/dn938355(v=vs.85).aspx