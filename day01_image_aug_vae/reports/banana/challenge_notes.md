# Day01 Mini Challenge - Banana 1

## 1. 데이터
- Source Training: 490장 (100 × 100)
- Source Test: 166장 (100 × 100)
- Train: 417장
- Validation: 73장 (Source Training의 약 15%, 417 + 73 = 490으로 빠진 이미지 없음)
- Test: 166장 (Source Test를 그대로 보호, Seed 42)

## 2. Augmentation
- 비교한 Rotation: 10° / 15°
- 선택한 Rotation: 15°
- 선택 이유: Banana는 길고 휘어진 모양이라 놓인 방향의 변화가 크기 때문에 Apple보다 넓은 회전 범위가 실제 촬영 변화를 더 잘 반영한다. 15°에서도 바나나 형태와 색은 그대로 유지되었다. 다만 15°는 10°보다 모서리 빈 영역과 이웃 이미지 조각이 더 크게 보여서, 이 부분은 QA에서 따로 확인했다.
- 생성된 Augmented Image 수: 834장 (Train 417장 × 2)
- Metadata 확인 결과: `reports/banana/synthetic_metadata.csv`에 생성 이미지마다 원본 파일과 적용 조건(Rotation 최대 15°)이 기록됨. 모든 원본이 split/train 소속인지 Leakage Check에서 함께 확인함 (augmented_source_error = 0)

## 3. VAE
- 고정 Epoch: 10
- 비교한 Latent: 32 / 16
- Latent 32 Validation 결과: Epoch 10 Val Loss 0.012461 (Train 0.012652), Epoch마다 꾸준히 감소
- Latent 16 Validation 결과: Epoch 10 Val Loss 0.029715 (Train 0.027661)
- 선택한 Latent: 32
- 선택 이유: 같은 Epoch 10 조건에서 Validation Loss가 Latent 16의 약 42% 수준으로 더 낮았다. Train과 Val Loss 차이도 작아 과적합 징후가 없었다. Latent가 작을수록 정보를 더 많이 압축해서 바나나의 윤곽과 꼭지 같은 세부를 복원하기 어려웠다.
- Final Test Reconstruction 결과: Latent 32 / Epoch 10을 Freeze한 뒤 Test(166장)에서 한 번만 평가함 (`results/banana/vae/reconstruction_test_latent32_e10.png`). 바나나 형태와 노란색은 복원되었지만, 전체적으로 흐릿하고 꼭지와 반점 같은 세부는 뭉개짐

## 4. QA
- Automatic QA: 834장 중 834장 PASS, FAIL 0장 (`reports/banana/qa_results.csv`)
- Human QA: 무작위 16장을 `human_qa_grid.jpg`로 눈으로 확인함
- 학습용으로 사용하기 어려운 이미지가 있었는가?: 심각한 이미지는 없었음
- 이유: 형태와 색이 바뀐 이미지는 없었다. 다만 Rotation 이미지 일부에서 모서리 빈 영역과 이웃 바나나 조각이 보였다. 자동 QA는 크기·밝기·손상만 검사하므로 이런 문제는 사람이 직접 봐야 찾을 수 있다.

## 5. Leakage
- Leakage Check: PASS (train_val / train_test / val_test 중복 0, augmented_source_error 0, leak_count 0)
- Test를 Train에 섞지 않은 이유: Test는 처음 보는 데이터에서의 최종 성능을 확인하는 기준이다. Test 이미지나 그 증강본이 Train에 들어가면 모델이 이미 본 데이터로 평가하게 되어 성능이 실제보다 좋게 보인다.

## 6. Apple과 Banana 비교
- Augmentation에서 공통으로 적용할 수 있었던 점: 같은 스크립트와 `--dataset` 옵션만 바꿔 Split → Augmentation → Metadata → QA → Leakage 흐름을 그대로 재사용할 수 있었다. 밝기, Blur, Noise 조건과 Train에만 증강하는 원칙도 동일하게 적용했다.
- Banana에서 다시 판단해야 했던 점: Banana는 둥근 Apple과 달리 길고 비대칭이라 회전하면 모서리 빈 영역과 잘림이 더 잘 보였다. 그래서 Rotation 각도는 Apple 결과를 그대로 가져오지 않고 10°/15° 그리드를 다시 비교해서 정했다.
- Apple VAE 결과와 Banana VAE 결과의 차이: Banana도 Latent 32가 16보다 확실히 좋았다(Val 0.0125 vs 0.0297). Banana는 길쭉한 윤곽과 꼭지, 반점 같은 세부가 있어서 Latent를 줄였을 때 복원 품질이 더 크게 떨어졌다.

## 7. 오늘의 결론
- Augmentation과 VAE의 가장 큰 차이: Augmentation은 원본 한 장을 규칙에 따라 변형해서 원본과 비슷한 이미지를 만든다. VAE는 Train 전체의 분포를 학습한 뒤 Latent 공간에서 새로운 이미지를 생성한다. 그래서 Augmentation은 통제가 쉽고 품질이 안정적이고, VAE는 다양하지만 흐릿하다.
- Validation을 사용한 이유: Latent 32/16 같은 조건을 Test로 고르면 Test에 맞춘 선택이 되어 최종 성능을 믿을 수 없다. 조건 선택은 Validation으로 하고, Freeze한 뒤 Test는 마지막에 한 번만 사용했다.
- 오늘 가장 중요하다고 생각한 데이터 관리 원칙: Split을 먼저 하고, 증강은 Train에만 적용한다. Metadata로 생성 이미지의 원본을 추적하고, Leakage Check로 Test가 섞이지 않았는지 확인한다.
