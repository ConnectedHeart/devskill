# git worktree로 Claude Code 세션 나눠 쓰기

> 분류: Claude Code · 최근 갱신: 2026-12-01

## 한 줄 요약
세션마다 작업 트리를 따로 주면 같은 저장소에서 소스가 섞이지 않는다. 다만 추적하지 않는 파일(지침·설정)은 새 트리에 없고, 서버·도구의 고정 경로가 다른 소스를 시험할 수 있으며, 정리할 때 무시 파일이 묻지 않고 지워진다.

## 내용
### 트리 세션이 받는 것 (실제 확인)
| 항목 | 결과 |
|---|---|
| CLAUDE.md, `@`로 가져오는 파일, CLAUDE.local.md, `.claude/rules` | 트리 폴더의 사본에서 로드 |
| paths 지정 규칙 노트 | 해당 소스를 읽자 트리 사본에서 자동 로드 |
| 메모리 | 같은 저장소의 원래 폴더와 같은 메모리를 씀. 대화 기록은 폴더별로 따로 |
| 훅·스킬 | 원래 폴더와 같이 동작 |
| 폴더 신뢰 | 폴더 경로별로 기록. 새 경로면 사용자가 한 번 승인해야 함 |

- 지침 파일을 git에서 무시하는 저장소라면 새 트리에 없으므로 트리를 만들 때 복사한다. 읽기 전용으로 두면 트리에서 고쳐 어긋나는 일을 막는다.
- 커밋된 설정 파일은 커밋된 판이 들어간다. 로컬에서만 바꿔 쓰는 접속 설정은 다를 수 있다.
- 매번 새 이름을 쓰면 신뢰 승인도 매번 필요하다. 폴더를 몇 개로 고정해 돌려 쓰면 줄일 수 있다(지우고 다시 만든 뒤에도 남는지는 확인 안 함).

### 몇 개까지 나눌까
- 한계는 CPU보다 물리 메모리다. 코드만 고치는 세션은 여러 개, 서버·빌드·시험 DB를 쓰는 것은 한 개씩으로 제한한다. 공용 자원은 세션 PID를 적은 잠금 파일로 관리한다.

### 정리할 때
- `git worktree remove`는 추적하지 않는 새 파일이 있으면 거부하지만, `.gitignore`로 무시되는 파일은 묻지 않고 지운다. 문서를 무시 폴더에 쓰면 잃는다.
- 미커밋 변경, 무시 폴더의 문서, 반영 안 된 커밋, 열린 세션, 켜진 서버를 확인하고 하나라도 걸리면 남긴다. 지우기 전에 커밋 위치를 ref로 보관한다.

## 핵심 코드
```bash
# 만들기: 원격 기준 새 브랜치
git fetch origin
git worktree add -b work/task1 ../wt-1 origin/main

# 무시되는 지침 파일 복사(필요한 것만)
cp -r .claude CLAUDE.local.md ../wt-1/ 2>/dev/null
```

```bash
# 지우기 전 확인: 미커밋, 무시 파일, 반영 안 된 커밋
git -C ../wt-1 status --short
git -C ../wt-1 status --short --ignored
git -C ../wt-1 log --oneline origin/main..HEAD

# 커밋 위치를 남기고 지우기
git update-ref refs/wt-archive/task1 "$(git -C ../wt-1 rev-parse HEAD)"
git worktree remove ../wt-1
git branch -D work/task1
```

## 주의할 점
- 서버 스크립트·시험 도구가 원래 폴더 경로를 고정해 쓰면 트리의 변경이 아니라 다른 소스를 시험하고 성공으로 볼 수 있다. 소스 경로를 인자로 받게 한다.
- 권한 거부 규칙이 세션 폴더 기준 경로면 트리에서 원래 폴더의 같은 파일에 걸리지 않을 수 있다(문서 기준, 실행 확인 안 함). 비밀 파일은 절대 경로 규칙도 둔다.
- 그 트리에서 세션이 열려 있는 동안 지우지 않는다.

## 참고
- Claude Code 문서: Run parallel sessions with worktrees, Configure permissions, How Claude remembers your project
- git-worktree 문서
