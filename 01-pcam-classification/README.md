# 01. PCam 병리 이미지 분류

림프절 조직 패치(96×96)에서 종양 유무를 분류함. ResNet, VGG, MobileNet, DenseNet을 PyTorch로 직접 구현해 같은 조건에서 비교함.

| 모델 | test AUC | val AUC | 파라미터 | epoch당 시간 | 추론(256장) |
|---|---|---|---|---|---|
| ResNet | 0.923 | 0.945 | 2.80M | 45.1s | 212ms |
| VGG | 0.910 | 0.945 | 3.49M | 13.5s | 48ms |
| DenseNet | 0.899 | 0.952 | 0.25M | 30.1s | 91ms |
| MobileNet | 0.881 | 0.911 | 0.81M | 9.7s | 33ms |

![PCam model comparison](pcam_comparison.png)

시드 1개, 데이터 부분집합(train 40,000장 / val·test 각 16,384장) 기준이라 모델 간 순위는 잠정적임


## 파일
- `pcam_classification.ipynb`: 전체 코드와 결과
- `results_pcam.csv`: 비교표
- `pcam_comparison.png`: 비교 그래프