# Day02 Mini Challenge - Banana 1

## 1. 데이터

- Banana Train 수: 417장 (100 × 100)
- 사용한 데이터: 1일차 Banana Train 재사용 (`day01_image_aug_vae/data/banana/split/train`). Validation·Test는 생성모델 학습에 사용하지 않음

## 2. DCGAN

- Epoch: 5
- 생성 특징: Loss 기록을 보면 Discriminator Loss가 0.2801 → 0.0077로 빠르게 0에 가까워졌고, Generator Loss는 5.01 → 8.05로 계속 커졌다. Discriminator가 진짜와 가짜를 너무 쉽게 구분해서 Generator가 학습 신호를 거의 받지 못한 상태다.
- 다양성: 📝 `results/banana/dcgan/final` 16장을 보고, 비슷한 모양이 반복되는지(Mode Collapse) 확인해서 적기
- 대표 실패: Discriminator가 압도한 상태라 바나나 윤곽이 뚜렷하지 않고 노란 얼룩이나 노이즈 형태가 남음 📝 실제 이미지로 확인

## 3. WGAN-GP

- Epoch: 5
- 생성 특징: Critic Loss가 -138 → -178 → -104로, Generator Loss가 23.3 → -26.1로 크게 흔들렸다. 5 Epoch는 아직 수렴 전 단계지만, DCGAN처럼 한쪽 Loss가 0으로 붙어 버리는 현상은 없었다.
- DCGAN과 달랐던 점: Gradient Penalty 덕분에 Critic이 일방적으로 이기지 않아서 Generator가 계속 학습 신호를 받는다. Loss 값의 의미도 확률이 아니라 Real과 Fake의 거리(Wasserstein Distance) 추정값이라, 음수와 큰 값이 나와도 정상이다.
- 대표 실패: 📝 `results/banana/wgan_gp/final` 16장에서 윤곽이 흐리거나 배경이 얼룩진 이미지가 있는지 확인해서 적기

## 4. GAN 비교

- 현재 5 Epoch에서 더 안정적으로 보인 방법: WGAN-GP
- 판단 이유: DCGAN은 Discriminator Loss가 0.0077까지 떨어지고 Generator Loss가 계속 증가해서 학습이 한쪽으로 무너지는 패턴이었다. WGAN-GP는 값이 흔들려도 Critic과 Generator가 계속 경쟁하는 상태를 유지했다. 📝 `results/banana/compare/dcgan_vs_wgan_gp.jpg`에서 눈으로 본 결과도 같은지 확인

## 5. Diffusion

- Model: stabilityai/sd-turbo (steps 4, guidance 0.0, 512 × 512)
- 비교한 Seed: 300 / 301 / 302 / 303
- 선택한 기준 Seed: 302
- 선택 이유: 📝 네 장 중 302가 바나나 한 개, 자연스러운 형태, Artifact가 적은 결과였는지 실제 이미지 기준으로 한 줄 적기
- Prompt 변경 결과: Seed 302를 고정하고 조명만 바꿈 (neutral / dim / strong overhead lighting and reflections). 📝 dim에서는 전체가 어두워지고, strong에서는 반사광과 하이라이트가 생겼는지 확인해서 적기
- 대표 Artifact: 📝 바나나 개수 오류(두 개 이상), 꼭지나 끝부분 형태 이상, 과한 표면 질감 중 실제로 보인 것을 적기

## 6. Domain Gap / QA

- DCGAN과 Real의 가장 큰 차이: 형태가 뚜렷하지 않고 노이즈가 많아 Real Banana처럼 보이지 않음 📝 확인
- WGAN-GP와 Real의 가장 큰 차이: 대략적인 색과 위치는 비슷해도 윤곽과 질감이 흐림 📝 확인
- Diffusion과 Real의 가장 큰 차이: 해상도(512 × 512 vs 100 × 100), 조명과 그림자, 사진 스타일이 Fruits-360 Real 데이터와 다르다. 너무 선명하고 "광고 사진" 같은 느낌이 Domain Gap이 된다.
- Automatic QA Total / Pass / Fail: 39 / 37 / 2 (DCGAN 16 + WGAN-GP 16 + Diffusion 7)
- Human QA에서 발견한 문제: Fail 2장은 `same_prompt_seed302`와 `neutral_light_seed302`로 보인다. 프롬프트와 Seed가 완전히 같아서 같은 이미지가 생성되었고, Exact Duplicate로 걸렸다. 📝 `synthetic_qa.csv`에서 실패한 두 파일을 확인하고, `human_qa_grid.jpg`에서 본 문제를 추가로 적기

## 7. 학습데이터 사용 판단

- DCGAN:
  - rejected
  - 이유: 5 Epoch에서 Discriminator가 압도해 Generator가 충분히 학습되지 않았고, Real Banana와 Domain Gap이 크다.

- WGAN-GP:
  - needs_review
  - 이유: DCGAN보다 학습은 안정적이지만 5 Epoch로는 품질이 부족하다. Epoch를 늘린 뒤 다시 판단해야 한다.

- Diffusion:
  - 일부 사용
  - 이유: 형태와 색은 가장 그럴듯하지만, 중복 이미지와 Artifact가 있는 이미지를 제외하고 100 × 100으로 리사이즈해야 한다. 배경과 조명의 Domain Gap도 사람이 검수한 이미지만 사용해야 한다.

## 8. 최종 결론

- 이번 Banana 실험에서 가장 적합해 보인 생성 방법: Diffusion (사전학습 모델이라 적은 Epoch 제약 없이 형태가 명확한 이미지를 만든다). 단, Human QA를 통과한 이미지만 사용한다.
- 그대로 사용하기 어려운 방법과 이유: DCGAN. 5 Epoch에서 Discriminator가 압도해서 바나나 형태를 제대로 만들지 못했다. Real 417장, 짧은 학습으로는 GAN을 처음부터 학습시키기에 데이터와 학습 시간이 부족하다.
- 품질이 부족하다면 다음에 시도할 개선 또는 다른 생성모델:
  - WGAN-GP Epoch를 50 이상으로 늘리고 Epoch별 결과를 비교
  - Diffusion은 Prompt에 "isolated, plain white background, 100x100 product photo"처럼 Real 스타일에 가깝게 조건을 추가
  - 적은 Banana 이미지로 Diffusion을 Fine-tuning (LoRA, DreamBooth)
  - 같은 Prompt와 Seed 조합을 다시 생성하지 않도록 실행 조건을 관리해서 중복을 방지
