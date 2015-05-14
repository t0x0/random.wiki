[ffu2img](https://github.com/t0x0/random/blob/master/ffu2img.py) is a simple python script that converts Microsoft's FFU format to the standardized raw img format. IMG files are what you get from dd, while FFU involves a bunch of validation, verification, signing and even a form of deduplication. The Raspberry Pi 2 Windows 10 images don't use the deduplication features, or this would have been much more annoying to write. I didn't like the way my results were looking, so I added in the block management, but the results are the same. I will have to wait until I have an RPi2 in my hands to confirm whether this works, unless someone can test it for me.

Use by downloading the FFU image and running  
\>python ffu2img.py Flash.FFU  
or  
\>python ffu2img.py Flash.FFU RPi.IMG  

The first example will output Flash.IMG, while the second will output RPi.IMG. You can write the file to your device of choice using dd. I have not been able to test on an actual Pi2, but I can mount the file, and it shows FAT fs, so it should work. Please test and report your results, if possible.  

Good luck.

FFU documentation is available here:  
https://msdn.microsoft.com/en-us/library/windows/hardware/dn757539(v=vs.85).aspx  
https://msdn.microsoft.com/en-us/library/windows/hardware/dn938355(v=vs.85).aspx