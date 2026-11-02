# Development Guide

코드를 수정하고 PR로 반영하기까지의 작업 흐름입니다. 상세 규칙은 [CONTRIBUTING.md](https://github.com/wijiseung04-blip/donga/blob/main/CONTRIBUTING.md)를 따릅니다.

← 이전: [[Getting Started]] | 다음: [[Troubleshooting]] →

## 1. 작업 흐름
```bash
git switch main
git pull origin main
git switch -c feature/<짧은-설명>
# 코드 수정
pytest
git commit -m "feat(app): ..."
git push -u origin feature/<짧은-설명>
```
그다음 GitHub에서 `main` 대상으로 PR을 엽니다.

## 2. 브랜치 이름
| 접두사 | 용도 |
|---|---|
| `feature/` | 새 기능 |
| `fix/` | 버그 수정 |
| `docs/` | 문서 |
| `chore/` | 설정, 정리 |
| `ci/` | CI 워크플로 |
| `refactor/` | 구조 개선 |

## 3. 커밋 메시지 (Conventional Commits)
```
<type>(<scope>): <subject>
```
- 예: `feat(app): greet 함수에 이름 입력 검증 추가`
- 호환성이 깨지는 변경은 `feat(app)!:`처럼 `!`를 붙입니다.

## 4. PR과 리뷰
- PR을 열면 템플릿이 자동으로 채워집니다.
- 리뷰 코멘트에는 `[MUST]`/`[SHOULD]` 태그를 붙입니다. → [리뷰 가이드](https://github.com/wijiseung04-blip/donga/blob/main/docs/REVIEW_GUIDE.md)
- `[MUST]`를 모두 해결하고 CI가 통과하면 **Squash and merge** 합니다.

## 5. CI
| 워크플로 | 시점 | 내용 |
|---|---|---|
| Python application | PR, `main` push | Python 3.10~3.13에서 flake8 + pytest |
| Collect DORA Metrics | PR 머지, 매주 월요일 | DORA 지표 계산 후 `main`에 커밋 |

## 6. 브랜치 보호
`main`은 삭제와 force push가 막혀 있습니다. PR을 강제하지는 않으므로 직접 push하지 않도록 주의합니다. → [BRANCH_PROTECTION.md](https://github.com/wijiseung04-blip/donga/blob/main/docs/BRANCH_PROTECTION.md)

## 관련 문서
- 처음 설정이 안 되어 있다면 → [[Getting Started]]
- 작업 중 문제가 생기면 → [[Troubleshooting]]