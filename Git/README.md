# Git

> [전체 분류](../README.md)

- [git bundle 생성과 병합](git bundle 생성과 병합.md) — 저장소를 파일 하나로 옮기는 방법, FETCH_HEAD로 병합하는 이유, --no-ff, 갈라진 브랜치만 merge-base 이후로 담기, commit-tree 이력 없는 스냅샷, 체크아웃 브랜치 fetch 거부, 원격 추적 이름으로 받기, 번들을 원격에 올릴 때 force 대신 확인 후 일반 push·force-with-lease, 해시만 다른 로컬 브랜치를 cherry 확인 후 reset --keep, 대소문자만 다른 원격 브랜치, 릴리즈 브랜치 하나만 담아 복원·fsck·분할 zip 해시로 검증
- [cherry-pick 충돌 해결과 검증](cherry-pick 충돌 해결과 검증.md) — 선행 커밋 찾기와 순서, 충돌이 많은 이유 3가지, 선행 커밋 필요와 옆줄 겹침 구분, worktree·merge-tree 시험, 연속 작업 묶음 중간 시점 결함, push 전 rebase --onto로 하나 빼기, 공백만 다른 충돌, 블록 이동과 안쪽 수정이 부딪힌 충돌, 검증 절차
- [git stash 적용 충돌 알아보기와 오래된 stash 정리](git stash 적용 충돌 알아보기와 오래된 stash 정리.md) — Stashed changes 표시와 MERGE_HEAD 부재, reflog로 stash 경위 추적, HEAD 쪽 해결, 보관 후 drop
- [브랜치 간 미반영 커밋 찾기(작성자·커미터·patch-id)](브랜치 간 미반영 커밋 찾기(작성자·커미터·patch-id).md) — 작성일·커밋일과 --since, 작성자·커미터 차이, 여러 표기 매핑, 역병합 구조에서 --cherry-pick이 짝을 못 찾는 이유
- [병합 커밋에서 사라진 코드 찾기](병합 커밋에서 사라진 코드 찾기.md) — 같은 부모를 재병합해 비교, 지워짐 판정 기준, 복구와 이력 맞추기, 옮긴 조건의 옛 줄이 되살아나는 경우, 충돌 해결 실수 모양(두 벌 정의·중복 열·CDATA 뒤 찌꺼기), diff -w M^1 M 점검과 중복 ID 검사
- [git commit --fixup과 autosquash](git commit --fixup과 autosquash.md) — 뒤에 커밋이 쌓인 뒤 예전 커밋 고치기, amend와의 차이, 푸시 전에만 쓰는 이유
- [푸시된 브랜치에서 커밋 빼서 다른 브랜치로 옮기기](푸시된 브랜치에서 커밋 빼서 다른 브랜치로 옮기기.md) — force-push 대신 revert, 최신 순 revert, 함께 빼야 할 커밋·다른 저장소 영향, 빠지는 정의의 호출처 확인, worktree 작업과 긴 경로 오류, 보관 태그 1개+제거 커밋 1개와 revert의 revert로 복원, 의존 커밋 세 유형
- [format-patch와 am으로 커밋 옮기기와 적용 전 검증](format-patch와 am으로 커밋 옮기기와 적용 전 검증.md) — git am·apply·cherry-pick 비교, --cherry-pick으로 안 넘어간 커밋 찾기, 패치 생성, am --keep-non-patch로 [태그] 유지, am abort·skip·continue·quit 차이, 받는 쪽에 앞선 패치가 있어 생기는 충돌과 푸는 방향, 커밋 제목 파일명, 선행 패치 순서, 임시 인덱스로 apply --cached --check, 일부 패치 제외 적용, 멈췄을 때 abort·3way·skip, -3 원리와 fake ancestor, 멈춘 상태 읽기, conflictStyle diff3, 적용 스크립트 사전 검사, PowerShell 글롭 미전개, 빠진 패치 번호, stash 후 적용
- [git 한글 경로 깨짐과 스테이징 후 삭제된 파일](git 한글 경로 깨짐과 스테이징 후 삭제된 파일.md) — core.quotepath, 터미널 인코딩, 인덱스에서 되살리기와 rm --cached, restore --staged
- [Windows PC에 Gitea로 git 서버 띄우기](Windows PC에 Gitea로 git 서버 띄우기.md) — 공유 방식 비교, 위험한 기본값 막기, ROOT_URL과 이름 해석, 방화벽 허용 규칙을 먼저 넣는 이유(취소=차단 규칙), 팀·협업자 권한, safe.bareRepository 상속으로 push 404, 첫 clone OAuth 멈춤, 쓰기 권한 없는 push 403, OAuth 토큰 만료로 한 번만 실패
- [git 병합(3-way merge)과 리버트·체리픽이 섞일 때 결과](git 병합(3-way merge)과 리버트·체리픽이 섞일 때 결과.md) — 공통 조상·양 끝 비교 규칙표, 넣고 뺀 변경의 상쇄, 리버트가 반대 브랜치로 넘어가는 조건, 리버트된 커밋 체리픽 실수, 작업트리에 잡힌 브랜치
- [패치가 이미 들어갔는지 내용으로 판정하기(apply --check -R)](패치가 이미 들어갔는지 내용으로 판정하기(apply --check -R).md) — 제목 대조의 한계, 거꾸로·그대로 적용 시험으로 있음·없음·일부 다름 판정, 임시 인덱스로 다른 커밋 기준 시험, 여러 시점 비교, 묶음 순서 시험 적용과 겹치는 수정 빼기, 상대가 다른 파일에서 이미 고친 경우, 이미 들어간 패치를 다시 커밋해 지운 코드가 되살아나는 경우
- [Windows OpenSSH 서버로 git 서버 만들기(베어 저장소)](Windows OpenSSH 서버로 git 서버 만들기(베어 저장소).md) — 설치·자동 시작·방화벽, cmd가 작은따옴표를 못 풀어 clone 실패해 DefaultShell을 Git Bash로, 관리자 계정 administrators_authorized_keys와 권한, 베어 저장소와 checked out branch push 거부, GUI 절차
- [git 체리픽·병합·워크트리 문법 정리(초보자용)](2026-10-27-git-체리픽-병합-워크트리-문법정리.md) — 체리픽, 병합, 워크트리 작업에서 실제로 쓰는 명령 모음
