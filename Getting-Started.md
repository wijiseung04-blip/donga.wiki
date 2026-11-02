# Getting Started

이 문서는 저장소를 처음 받아서 테스트를 실행하기까지의 과정을 설명합니다.

← [[Home]] | 다음: [[Development Guide]] →

## 1. 준비물
- Git
- Python 3.10 이상 (CI는 3.10 ~ 3.13에서 테스트)

## 2. 저장소 받기
```bash
git clone https://github.com/wijiseung04-blip/donga.git
cd donga
```

## 3. 가상환경과 의존성 설치
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt flake8
```

## 4. 테스트 실행
```bash
pytest
```
`pytest.ini`에 `pythonpath = src`가 설정되어 있어 별도 경로 설정 없이 실행됩니다.

## 5. 예제 앱 실행
```bash
PYTHONPATH=src python -m donga_app.main
# 출력: Hello, world!
```

## 6. 저장소 구성
| 경로 | 내용 |
|---|---|
| `src/donga_app/` | Python 예제 앱 |
| `tests/` | pytest 테스트 |
| `scripts/` | DORA·프로젝트 지표 수집 스크립트 |
| `.github/workflows/` | CI, 지표 수집 등 GitHub Actions |
| `docs/` | 협업 문서, 대시보드 |

## 다음 단계
- 코드를 수정하려면 → [[Development Guide]]
- 설치나 실행 중 문제가 생기면 → [[Troubleshooting]]