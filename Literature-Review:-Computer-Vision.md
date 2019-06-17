## General
#### Resources
* [A guide to convolution architecture for deep learning](https://arxiv.org/pdf/1603.07285.pdf)

## Object Detection
#### Resources
- [The Modern History of Object Recognition - Infographic](https://medium.com/@nikasa1889/the-modern-history-of-object-recognition-infographic-aea18517c318)
- [A guide to receptive field algorithmic for CNNs](https://medium.com/mlreview/a-guide-to-receptive-field-arithmetic-for-convolutional-neural-networks-e0f514068807)
- [Implementing SSD](https://medium.com/@smallfishbigsea/understand-ssd-and-implement-your-own-caa3232cd6ad)
- [R-CNN](https://arxiv.org/pdf/1311.2524.pdf%5D)
- [Fast R-CNN](https://arxiv.org/pdf/1504.08083.pdf)
- [Faster R-CNN](https://arxiv.org/pdf/1506.01497.pdf)
- [YOLO](https://arxiv.org/pdf/1506.02640.pdf)
- [YOLOv3](https://pjreddie.com/media/files/papers/YOLOv3.pdf)
- [R-FCN](https://arxiv.org/pdf/1605.06409.pdf)
- [SSD](https://arxiv.org/pdf/1512.02325.pdf)
- [ResNet](https://arxiv.org/pdf/1512.03385.pdf)

#### Implementations
The following repositories implement different architectures for CV. Note that mtriage **only handles applying inference via a model**. It is not designed as a framework to train classifiers: that should be done separately. A check below indicates that inference for the model is implemented as an analyser in mtriage.

- [ ] YoloV3, [Darknet](https://pjreddie.com/darknet/yolo/).
- [x] YoloV3, [PyTorch](https://github.com/eriklindernoren/PyTorch-YOLOv3). Trained on [COCO](http://cocodataset.org/#home). 
- [ ] Single Shot Detection, [PyTorch](https://github.com/qfgaohao/pytorch-ssd).
- [x] ResNet50, [Keras](https://github.com/keras-team/keras-applications). Trained on Imagenet.
- [x] VGG16, [Keras](https://github.com/keras-team/keras-applications). Trained on Imagenet.
- [x] VGG19., [Keras](https://github.com/keras-team/keras-applications). Trained on Imagenet. 
