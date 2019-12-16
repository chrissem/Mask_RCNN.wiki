**# 1:Chrissem now owner of Project**

**# 2: Definition of Layers **

 - We have not found a clear definition for a strict border between stratum granulosum and stratum spinosum in the histological literature, be it molecular or mophological . The literature stongly suggests that the cellular differentiation is continuous. Hence we decided to sort them according to both: 

-- Cell / Nucleus ratio
-- NADH Density around nucleus

The Value assigned for the sorted cells will be any number between 0 and 1. 

**# 3: Segmentation Guidelines
- All keratinocytes with a single nucleus
- All nuclei
- Strata will be tagged globally. Mixed strata will get mixed tag


**# 4:Extend database with stratum corneum, etc.**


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

** Classification only **
- AD
 - 20 Pat / 20 Pro
- WPM
 - 10 Pro / 10 Pat

**# 3:

**# 6:Run model on nuclei only, cell only, run model on low quality and lesional data**

**# 4:Update timeframe for project**
 - 

**# 5:Update and finalise application**





- 

**# 8:How to classify skinlayers?**
- Melanin Caps erstmal weglassen.



definition zell schichten in multiphotonen bildern


**# Projekt am UKE anmelden -> Volker **


This also quite cool for future projects http://www.robots.ox.ac.uk/~vgg/software/via/