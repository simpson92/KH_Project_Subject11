# Subject 11 · Day 03 — Cut-Paste Detection

배경 JPG와 투명 객체 PNG를 합성하여 **이미지·YOLO BBox·생성 이력(Metadata)**을 함께 만들고, 자동·수동 검수하는 실습입니다.

## 데이터와 결과

| 구분 | 원본 데이터 | 합성 결과 |
|---|---|---|
| `main` | 배경 20장, 객체 15장 | `baseline` 120장 (각 Class 40장) |

Class ID: `0 drill` · `1 fire_extinguisher` · `2 wet_floor_sign`

```text
합성 JPG + YOLO Label TXT
        ↓
Metadata CSV (생성 조건)
        ↓
BBox 시각화 → Automatic QA → Human QA
```

## Main 핵심 실행 명령

`day03_detection_cutpaste/`에서 가상환경을 활성화한 뒤 실행합니다.

```bash
python scripts/00_check_day03.py --asset-set main

python scripts/03_generate_cutpaste_dataset.py \
  --asset-set main --tag baseline --count 120 --seed 42 \
  --scale-min 0.08 --scale-max 0.22 --rotation 15

python scripts/04_visualize_yolo_bbox.py --asset-set main --tag baseline --count 20
python scripts/05_validate_yolo_labels.py --asset-set main --tag baseline
python scripts/06_make_qa_report.py --asset-set main --tag baseline
```

**실제 확인 결과:** Main 120장 생성, Automatic QA **PASS 120 / FAIL 0**. Human QA는 사람이 직접 CSV에 입력해야 합니다.

**기록 파일:** `day03_notes.md` (본 실습 요약)

> 주의: 같은 `--tag`로 Batch 생성 코드를 다시 실행하면 이미지·Label 폴더와 Metadata가 덮어써집니다. Human QA 파일은 기본적으로 보호되므로 `--overwrite`를 함부로 쓰지 마세요.
