# Eksamen: AUT-2802
Eksamensoppgave i AUT-2802, høsten 2026 

Møte tirsdage: 
E : ferdig med B og C 
F : ferdig med D 
Å : påbegynt rapport 


kildeliste B og C 

Cutout	DeVries & Taylor (2017)	Maskering av tilfeldige bilderegioner
AdamW / Weight Decay	Loshchilov & Hutter (2019)	Weight decay i AdamW
Torchvision Transforms	PyTorch dokumentasjon	RandomResizedCrop, RandomHorizontalFlip og andre bildetransformasjoner
Decoupled Weight Decay Regularization,https://arxiv.org/abs/1711.05101
https://arxiv.org/abs/1708.04552
https://arxiv.org/abs/1711.05101

https://github.com/AlexBatrakov/pytorch-pets-classifier
https://github.com/to-ke/acne04-classification

kilder til rapporten: 
https://docs.pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html
https://docs.pytorch.org/vision/main/models.html
https://huggingface.co/datasets/timm/oxford-iiit-pet


The experiments were implemented in Python using PyTorch and Torchvision. The models AlexNet, ResNet-18, and EfficientNet-B0 were loaded using Torchvision, with either ImageNet-pretrained weights or random initialization. The Oxford-IIIT Pet dataset was loaded using the Hugging Face Datasets library.

The training procedure followed standard PyTorch practices, including mini-batch training, cross-entropy loss, backpropagation, and optimization using Adam or AdamW. A quick-test mode was implemented to verify that the training pipeline worked before running the full experiments.
