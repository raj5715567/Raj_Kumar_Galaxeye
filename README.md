# GalaxEye EO-SAR Binary Change Detection

## Overview
This project performs binary change detection on EO-SAR pre/post-event image pairs using U-Net++ with an EfficientNet-B4 backbone.

The task is to classify each pixel as:
- 0 → No Change
- 1 → Change

## Model Architecture
- U-Net++
- Encoder: EfficientNet-B4
- Pretrained on ImageNet

## Dataset
Dataset structure:

change_dataset/
├── train/
│   ├── pre-event
│   ├── post-event
│   ├── target
├── val/
├── test/

## Label Remapping
Original labels:
- 0 → Background
- 1 → Intact
- 2 → Damaged
- 3 → Destroyed

Remapped labels:
- 0,1 → No Change
- 2,3 → Change

## Training Details
- Image Size: 384x384
- Batch Size: 4
- Optimizer: AdamW
- Learning Rate: 1e-4
- Loss: BCE + Dice + Focal Loss
- Epochs: 15

## Results

| Metric | Validation | Test |
|---|---|---|
| IoU | 0.7198 | 0.3712 |
| Precision | 0.7481 | 0.4240 |
| Recall | 0.9502 | 0.7489 |
| F1 Score | 0.8371 | 0.5415 |

## Training
Upload this  file to google colab and then run all the cells of code one by one.

# DATASET 
Dataset can be accessed on 
https://huggingface.co/datasets/doron333/change-detection-dataset/tree/main


# MODEL
Model can be accessed from this link
[Unet](https://drive.google.com/file/d/15i5HGhGoBxg6UuH4gT8k8taW6x-iXU4u/view?usp=sharing)
