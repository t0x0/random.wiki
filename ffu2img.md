[ffu2img](https://github.com/t0x0/random/blob/master/ffu2img.py) is a simple python script that converts Microsoft's FFU format to the standardized raw img format. IMG files are what you get from dd, while FFU involves a bunch of validation, verification, signing and even a form of deduplication. The Raspberry Pi 2 Windows 10 images don't use the deduplication features, or this would have been much more annoying to write.

Use by downloading the FFU image and running >python ffu2img.py Flash.FFU

It will output Flash.IMG, which you can write to your disk using dd. I have not been able to test on an actual Pi2, but I can mount the IMG, and it shows FAT fs, so it should work. Good luck.