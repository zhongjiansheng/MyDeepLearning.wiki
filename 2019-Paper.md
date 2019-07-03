# 2019 CVPR
## In Defense of Pre-trained ImageNet
1. **本篇文章提出的分割方法**
* 模型应该基于预训练的ImageNet编码器
* 解码器应恢复已编码特征的分辨率，以便预测保留细节
* 为了保持实时处理速度，上采样过程必须尽可能简单
* 梯度流应该在整个网络中得到提升，以支持从随机初始化开始的训练。
2. **Basic building blocks**
* _Recognition encoder_：use ResNet-18 and MobileNet V2
* _Upsampling decoder_: tow input **the low resolution features and the lateral features**
![upsampling](image/1.png)
* _Module for increasing the receptive field_:use **a simplified version of the pyramid pooling module from PSPNet**
3. **Single scale model**
![Single scale model](images/2.png)

3. **Result**
* Result SwiftNetRN-18 delivers 75.5% MIoU and achieves 39.9Hz on 1024×2048 images on GTX1080Ti.
