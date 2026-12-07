---
title: |
  ConvNeXt-Tiny Transfer Learning for Forest Fire Detection: Systematic Hyperparameter Evaluation with Cross-Dataset Generalisation
authors:
  - "SUJEET KUMAR"
  - "Rajarshi Bhattacharya"
year: 2026
doi: "10.21203/rs.3.rs-10092224/v1"
url: "https://doi.org/10.21203/rs.3.rs-10092224/v1"
lab: "neuro-interaction-innovation-lab"
faculty:
  - "Sylvia Bhattacharya"
tags:
  - "publication"
  - "neuro-interaction-innovation-lab"
abstract: |
  <title>Abstract</title>
                  <p>The problem of forest fires being detected correctly and in time is an urgent issue in need of powerful automated solutions. Although there is a substantial literature on classical CNN architectures in terms of transfer learning, the more recent convolutional architectures have not been investigated in this safety-critical area because of their representational power. In this paper, the author discusses the 2022-vintage modernised convolutional network, ConvNeXt-Tiny, which was applied in the first case to binary classify forest fires by systematic fine-tuning on two existing open-source datasets: DeepFire dataset and Forest Fire Images dataset. A systematic grid of 27 training configurations was tested with three optimisers, Adam, RMSprop and SGD with momentum, three learning rates and three batch sizes. RMSprop with a 1x10-4 learning rate and batch size 32 was the best performing setting, with a 100% test accuracy on DeepFire (380 images) and the Adam-trained Forest model also scored 100% on its test set. In cross-dataset testing, where a model is trained on one dataset and tested on the other, the accuracy in the Forest-to-DeepFire direction was highest at 99.74% the highest reported in the most related modern study. The training dynamics, confusion matrices, ROC curves and hyperparameter sensitivity patterns are analyzed. Interestingly, potential overfitting concerns, which are reflected in the loss difference in validation in Forest training, are tested wisely; the results of the cross-dataset experiment suggest that it is real generalisation and not memorisation. These results make ConvNeXt-Tiny a strong contender in high-accuracy wildfire monitoring tasks.</p>
fulltext_available: false
fulltext_source: "none"
created: "2026-12-07T22:35:46.383861"
---

# ConvNeXt-Tiny Transfer Learning for Forest Fire Detection: Systematic Hyperparameter Evaluation with Cross-Dataset Generalisation

## Abstract

<title>Abstract</title>
                <p>The problem of forest fires being detected correctly and in time is an urgent issue in need of powerful automated solutions. Although there is a substantial literature on classical CNN architectures in terms of transfer learning, the more recent convolutional architectures have not been investigated in this safety-critical area because of their representational power. In this paper, the author discusses the 2022-vintage modernised convolutional network, ConvNeXt-Tiny, which was applied in the first case to binary classify forest fires by systematic fine-tuning on two existing open-source datasets: DeepFire dataset and Forest Fire Images dataset. A systematic grid of 27 training configurations was tested with three optimisers, Adam, RMSprop and SGD with momentum, three learning rates and three batch sizes. RMSprop with a 1x10-4 learning rate and batch size 32 was the best performing setting, with a 100% test accuracy on DeepFire (380 images) and the Adam-trained Forest model also scored 100% on its test set. In cross-dataset testing, where a model is trained on one dataset and tested on the other, the accuracy in the Forest-to-DeepFire direction was highest at 99.74% the highest reported in the most related modern study. The training dynamics, confusion matrices, ROC curves and hyperparameter sensitivity patterns are analyzed. Interestingly, potential overfitting concerns, which are reflected in the loss difference in validation in Forest training, are tested wisely; the results of the cross-dataset experiment suggest that it is real generalisation and not memorisation. These results make ConvNeXt-Tiny a strong contender in high-accuracy wildfire monitoring tasks.</p>

## Links

- DOI: [10.21203/rs.3.rs-10092224/v1](https://doi.org/10.21203/rs.3.rs-10092224/v1)
- URL: [Link](https://doi.org/10.21203/rs.3.rs-10092224/v1)

## Faculty

- [[neuro-interaction-innovation-lab/faculty#sylvia-bhattacharya|Sylvia Bhattacharya]]
