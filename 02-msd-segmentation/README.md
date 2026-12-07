# 02. MSD 의료 영상 분할 (U-Net)

복부 CT의 비장(Spleen)과 뇌 MRI의 해마(Hippocampus, 앞/뒤 2개 영역)를 2D U-Net으로 분할함. U-Net을 PyTorch로 직접 구현해 두 데이터에 같은 구조로 적용하고, 볼륨 단위 Dice로 평가함.

| 데이터 | test Dice | val Dice | 클래스별 test Dice | 파라미터 | epoch당 시간 |
|---|---|---|---|---|---|
| Spleen | 0.967 | 0.946 | spleen 0.967 | 7.76M | 27.7s |
| Hippocampus | 0.872 | 0.883 | Anterior 0.875 / Posterior 0.868 | 7.76M | 5.2s |

![학습 곡선](msd_curves.png)

- 케이스 단위로 train/val/test를 70/15/15로 나누고, val Dice 최고 epoch를 복원해 test를 한 번만 평가함
- epoch당 시간은 val 평가 시간 포함
- Spleen은 256×256으로 줄인 해상도에서 평가했고, 2D 슬라이스 방식·증강 없음·시드 1개 기준이라 점수는 참고용임
- 데이터: Medical Segmentation Decathlon (CC-BY-SA 4.0)

## 파일
- `msd_segmentation.ipynb`: 전체 코드와 결과
- `results_msd.csv`: 결과표
- `msd_curves.png`: 학습 곡선