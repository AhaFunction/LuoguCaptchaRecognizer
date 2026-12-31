# LuoguCaptchaRecognizer
- A traditional residual network with about 590k parameters. Only 1.14Mb in fp16 and 2.1Mb in fp32.
- 95.1% Accuracy in val datasets.
- To fit the output size, the 90,35 pictures will be extended to 96,35 by adding 3 columns of 0 each sides.
