# Troubleshooting

자주 겪는 문제와 해결 방법입니다. 여기에 없는 문제는 [Issue](https://github.com/wijiseung04-blip/donga/issues/new/choose)로 남겨 주세요.

← 이전: [[Development Guide]] | 처음으로: [[Home]]

## 설치·실행

### `ModuleNotFoundError: No module named 'donga_app'`
- **원인**: `src/`가 import 경로에 없음. `pytest`가 아닌 다른 방법으로 테스트를 실행할 때 주로 발생
- **해결**: 저장소 루트에서 `pytest`로 실행합니다(`pytest.ini`가 경로를 잡아 줌). 직접 import가 필요하면 `PYTHONPATH=src`를 지정합니다.

### `python -m donga_app.main` 실행 시 `RuntimeWarning: ... found in sys.modules`
- **원인**: `src/donga_app/__init__.py`가 이미 `main`을 import하므로, `-m`으로 같은 모듈을 다시 실행할 때 경고가 납니다.
- **해결**: `python src/donga_app/main.py`로 실행합니다. 경고일 뿐 결과(`Hello, world!`)에는 영향이 없습니다.

## Git·PR

### PR에 `__pycache__/*.pyc` 파일이 포함됨
- **원인**: `.gitignore`가 없던 시기에 `git add -A`로 캐시 파일이 커밋됨 (실제 사례: #36, #40에서 정리)
- **해결**: 지금은 `.gitignore`가 막아 줍니다. 이미 커밋된 파일은 아래처럼 추적을 해제합니다.
  ```bash
  git ls-files '*.pyc' | xargs git rm --cached
  ```

### PR 머지 시 `.pyc` 바이너리 충돌
- **원인**: 양쪽 브랜치에 같은 캐시 파일이 따로 커밋됨 (실제 사례: #38)
- **해결**: 캐시 파일은 내용을 합칠 필요가 없으므로 모두 추적 해제한 뒤 커밋합니다.

## CI·브랜치 보호

### PR의 필수 체크가 계속 "Expected — Waiting for status"
- **원인**: 브랜치 보호에 등록된 체크 이름과 실제 이름이 다름. Python 매트릭스 도입 후 `build`가 `build (3.10)` 등으로 바뀜 (실제 사례: #39)
- **해결**: Ruleset의 Required checks를 실제 이름으로 맞춥니다.

### `Collect DORA Metrics`가 `GH013: Repository rule violations`로 실패
- **원인**: `main`에 "Require a pull request" 규칙을 켜면 워크플로의 직접 커밋이 막힘. 개인 저장소에서는 GitHub Actions를 bypass로 지정할 수 없음
- **해결**: 1인 운영 중에는 삭제와 force push 차단만 사용합니다. → [BRANCH_PROTECTION.md](https://github.com/wijiseung04-blip/donga/blob/main/docs/BRANCH_PROTECTION.md)

### `git push`가 `403`으로 거부됨
- **원인**: 사용하는 도구(GitHub App, 토큰)에 저장소 쓰기 권한이 없음
- **해결**: GitHub App 설치 상태나 토큰 권한(Contents: Read and write)을 확인합니다.

## 관련 문서
- 환경 설정 → [[Getting Started]]
- 작업 규칙 → [[Development Guide]]