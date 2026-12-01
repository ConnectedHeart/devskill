# 리눅스 셸 자동 로그아웃(TMOUT) 끄기

> 분류: 기타 · 최근 갱신: 2026-12-01

## 한 줄 요약
`TMOUT`은 셸이 입력 없이 기다리는 시간(초)이고 0이면 쓰지 않는다. `readonly`로 잠겨 있으면 설정 파일을 root가 바꿔야 하며, 0인데도 끊기면 SSH·방화벽의 유휴 제한을 본다.

## 내용
- 현재 세션에서 `export TMOUT=0`이면 그 세션만 꺼진다.
- 계정에 계속 적용하려면 로그인 셸 설정(`~/.bash_profile`, 없으면 `~/.profile`)에 넣는다. `su -`로 다른 계정이 되면 그 계정에서 다시 해야 한다.
- `TMOUT: readonly variable`이 나오면 시스템 설정에서 잠근 것이다. 어디서 정했는지 찾아 root가 고친다.
- 0인데 끊기면 셸이 아니라 중간 장비나 sshd의 유휴 제한일 수 있다. 접속하는 쪽에서 keepalive를 켠다.

## 핵심 코드
```bash
# 지금 세션만
export TMOUT=0
echo $TMOUT

# 내 계정에 계속
echo 'export TMOUT=0' >> ~/.bash_profile

# 어디서 설정·잠금했는지 찾기
grep -rn TMOUT /etc/profile /etc/profile.d /etc/bashrc /etc/bash.bashrc ~/.bash_profile ~/.bashrc ~/.profile 2>/dev/null
```

```text
# 접속하는 PC의 ~/.ssh/config
Host <서버 별칭>
    ServerAliveInterval 60
```

## 주의할 점
- 보안 점검 항목인 경우가 많다. 남의 서버나 공용 서버는 담당자 승인을 받고 바꾼다.
- 오래 걸리는 작업 때문이라면 설정을 바꾸지 말고 `tmux`나 `nohup`으로 돌린다.

## 참고
- bash 매뉴얼의 TMOUT, ssh_config의 ServerAliveInterval
