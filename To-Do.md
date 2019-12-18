
**# 2: Definition of Layers **

 - We have not found a clear definition for a strict border between keratinocytes in strata granulosum and  spinosum in the histological literature, be it molecular or mophological . The literature stongly suggests that the cellular differentiation is continuous. Hence we decided to sort all keratinocytes according to: 

## - Cell / Nucleus ratio
## - NADH Density around nucleus
Helle Pixel zu Fläche
Kern / Fläche Ratio
Kerninhalt
Entropy Zelle


The Value assigned for the sorted cells will be any number between 0 and 1. 

**# 3: Segmentation Guidelines
- All keratinocytes with a single nucleus
- All nuclei
- Strata will be tagged globally. Mixed strata will get mixed tag
- dermis will be globally segmented
- Melanin Caps  weglassen.

**# 4:Extend database with stratum corneum, etc.**

**# 5: Photon count **

- Does including Photoncount improve Model and segmentation?
- Test photoncount in model : Photoncount vs. MPT morphology vs. Multimodal 
- Do we lose the temporal component through the convolutions of the deep learning model? 
- 

**# 6: Improve Model ** 

- Train network on 8 bit vs 16 bit
- shrink labels and segs to 128x128 -> 2nd 128x128 dataset ! CM
- compare 128 vs 512 !
- photoncount vs grayscale !
  - 64 (256) photon count channels as "rgb" channels CM
- train and evaluate (performance) two separate networks: nuclei and cells !
- train a pristine network !
- other models
  - Detectron
  - MobileNet
  - https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet/madds_top1_accuracy.png
- test ResNet only output ?

**# 6:Run model on nuclei only, cell only, run model on low quality and lesional data, run model on AD dataset**

**# 7:Update timeframe for project**
 - 

**# 8:Update and finalise application**





- 

**# 8:How to classify skinlayers?**


definition zell schichten in multiphotonen bildern


**# Projekt am UKE anmelden -> Volker **


This also quite cool for future projects http://www.robots.ox.ac.uk/~vgg/software/via/