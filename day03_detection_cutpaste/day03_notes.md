# 교과 11 · 3일차 실습 결과

## 본 실습 (`main`)

- 원본: 배경 JPG **20장**, 투명 객체 PNG **15장** (`drill`·`fire_extinguisher`·`wet_floor_sign`, 각 5장)
- 한 장 합성: `bg_001.jpg` + `drill_001.png` → 합성 이미지, BBox 이미지, YOLO Label 생성
- Batch: **120장** (`baseline`), Class별 **40장**, Seed `42`, Scale `0.08~0.22`, Rotation `±15°`
- Automatic QA: **PASS 120 / FAIL 0** (파일·Label 형식·좌표 검사 결과)
- Human QA: `reports/main/baseline_human_qa.csv`의 `human_decision`은 **미기록**

## Metadata로 생성 조건 추적

`synthetic_00023.jpg` → 배경 `bg_015.jpg`, 객체 `wet_floor_sign_003.png` (Class `2`), 요청 Scale `0.12645`, 적용 Scale `0.12593`, Rotation `-7.347°`, Pixel BBox `(579, 1360, 716, 1575)`, Sample Seed `4200022`.

## Mini Challenge

이번에는 수행하지 않았습니다.

## 결론

**Cut-Paste는 합성 이미지와 YOLO Label을 함께 생성할 수 있지만, Automatic QA 통과만으로 학습 사용이 승인되는 것은 아닙니다.** 실제 이미지의 자연스러움과 BBox 품질을 사람이 확인해야 합니다.
