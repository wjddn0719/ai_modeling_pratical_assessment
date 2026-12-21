# FAA 항공기 고장 보고서 챕터 추천

이 프로젝트는 고장 보고서의 설명을 읽고 정비 담당자에게 챕터를 최대 3개 추천한다. FAA가 기록한 네 자리 JASC 코드의 앞 두 자리를 정답으로 사용한다. 1순위 평가 지표는 **Top-3 Accuracy**, 즉 추천 목록에 정답이 들어 있는 보고서의 비율이다. Valid에서 90% 이상을 달성하고 사람이 정한 키워드 규칙의 성능을 넘는 것이 목표다.

## 데이터와 결과

2024~2025년 FAA SDR 133,737건을 받아 결측·코드 형식·코드 노출을 검사하고, 라벨 충돌과 중복 설명을 처리했다. 정제한 128,700건을 Train 102,960건, Valid 12,870건, Test 12,870건으로 나눴다. [FAA 원본 다운로드](https://www.faa.gov/av-info/download_SDR) · [FAA JASC 코드표](https://sdrs.faa.gov/documents/JASC_Code.pdf)

최종 모델은 **Logistic Regression (`C=10`)**이다. Valid Top-3 정확도는 **98.56%**(12,685 / 12,870건), 한 번 평가한 Test Top-3 정확도는 **98.67%**(12,699 / 12,870건)였다. 챕터 50개 중 세 개를 무작위로 고를 때 기대 정확도는 6.00%다.

| 파일 | 내용 |
| --- | --- |
| [faa_sdr_colab.ipynb](faa_sdr_colab.ipynb) | 원본 다운로드, 정제, 8:1:1 분할, 분포 그래프 |
| [colab_models/](colab_models/) | 기준선 2개와 분류 모델 4개의 개별 Colab 노트북 |
| [scoreboard.csv](scoreboard.csv) | 모델의 기본 설정으로 비교한 Valid 성적 |
| [faa_evaluation_colab.ipynb](faa_evaluation_colab.ipynb) | 설정별 Train·Valid 비교, 혼동행렬, 최종 모델 선정 |
| [faa_threshold_colab.ipynb](faa_threshold_colab.ipynb) | Valid의 Top-K 정확도와 자동 분류 임계값 실험 |
| [evaluation/](evaluation/) | 설정별 점수, 혼동행렬, K=3 성적, 최종 Test 기록 |
| [GitHub의 figures 폴더](https://github.com/wjddn0719/ai_modeling_pratical_assessment/tree/main/figures) | 보고서에 넣을 그래프 5개 |
| [CLAUDE.md](CLAUDE.md), [ai_log.md](ai_log.md) | 프로젝트 규칙과 AI 사용 기록 |

## 재현 방법

검증 환경은 **macOS ARM64, Python 3.11.9**다. 패키지 버전은 [requirements.txt](requirements.txt)에 고정했다.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Colab에서는 노트북을 같은 작업 폴더에서 순서대로 실행한다. 원본부터 다시 만들려면 `faa_sdr_colab.ipynb`를 실행하고, 이어서 `faa_evaluation_colab.ipynb`의 Valid 평가까지 실행한다. 저장소에 포함된 Train·Valid CSV를 사용할 경우 평가 노트북부터 실행해도 된다. `faa_threshold_colab.ipynb`를 실행하면 Valid 임계값 실험을 재현할 수 있다.

로컬에서는 저장소 루트에서 아래 명령으로 같은 노트북 코드 셀을 실행할 수 있다. 전체 재현에는 FAA 원본을 다운로드할 인터넷 연결이 필요하다.

```bash
MPLBACKEND=Agg OPENBLAS_NUM_THREADS=2 VECLIB_MAXIMUM_THREADS=2 OMP_NUM_THREADS=2 python - <<'PY'
import json
from pathlib import Path

for name in ("faa_sdr_colab.ipynb", "faa_evaluation_colab.ipynb", "faa_threshold_colab.ipynb"):
    notebook = json.loads(Path(name).read_text(encoding="utf-8"))
    scope = {}
    for cell in notebook["cells"]:
        if cell["cell_type"] == "code" and cell["id"] not in {"confirm", "test"}:
            exec(compile("".join(cell["source"]), f"{name}:{cell['id']}", "exec"), scope)
PY
```

- [설정별 점수](evaluation/overfitting.csv)에는 12개 실험의 Train·Valid Top-3 정확도가 있다.
- [모델별 평가표](evaluation/scoreboard.csv)에는 모델별 최적 설정, Valid 적중 건수, 무작위 대비 배수가 있다.
- [임계값 실험 결과](evaluation/threshold.csv)에는 Valid의 K=1~5 정확도와 임계값별 자동 분류 비율·정밀도·재현율이 있다.
- [최종 Test 기록](evaluation/test_result.csv)에는 최종 모델을 한 번 평가한 결과가 있다. 재현 확인에서는 이 기록의 적중 건수와 비율을 대조한다.

### 재현 확인 · 2026-12-20

별도 폴더에서 FAA 원본 다운로드부터 Train·Valid 평가까지 다시 실행했다. 정제·Train·Valid CSV 세 개는 기존 파일과 내용이 완전히 같았다. 기준선 두 개의 노트북이 출력한 지표, 12개 설정의 Train·Valid 점수, 모델별 평가표, 혼동행렬 네 개의 수치도 일치했다. Test는 저장된 1회 평가 기록의 적중 건수와 비율만 대조했다.
