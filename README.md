<div align="center">

<a href="https://github.com/kjm030131-cell">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&width=640&lines=kim+jaemin+%2F%2F+game+dev;idea+%E2%86%92+spec+%E2%86%92+code+%E2%86%92+deploy%2C+solo;three.js+%C2%B7+unity+%C2%B7+cloudflare+edge" alt="typing" />
</a>

</div>

```console
$ whoami
kim jaemin — IoT, Soonchunhyang Univ. (3rd year)

$ cat ./focus.txt
web 3D games that run from a single link
authoritative multiplayer on the edge (Workers + Durable Objects)
hand-rolled physics: drag, magnus, spin decay, hit-feel tuning
web → Unity 6 ports with deterministic parity tests

$ cat ./rules.txt
1. main is the only source of truth. push = build → test → deploy
2. if it can't be played from a link, it isn't done
3. feel first, features second
```

### stack

<p>
  <img src="https://skillicons.dev/icons?i=js,threejs,unity,cs,nodejs,cloudflare,githubactions,python,blender,arduino&theme=dark" alt="stack" />
</p>

---

### ARCLIGHT &nbsp; `[1st] 2026 SCHU AI·SW Festival 게임개발 경진대회 대상`

<a href="https://arcligh.site"><img src="https://raw.githubusercontent.com/kjm030131-cell/orbit-breaker/main/ui/logo_arclight.webp" width="480" alt="ARCLIGHT" /></a>

120초 우주 메카 스코어 어택 + 1:1 실시간 기체 대전. 브라우저 링크 하나로 바로 플레이.

```diff
+ 기획, 클라이언트, 대전 서버, 순위 서버, 배포 파이프라인까지 개발 대부분 직접 담당
+ 빔 사벨 3단 콤보 / 락온 / 회피·부스트 분리 / 옵션 장비 4종 / 보스 3웨이브
+ Durable Object 1:1 대전 서버, 부위 파괴, 서버측 점수 검증
+ D1 학번 기반 실시간 순위, 관리자 페이지
+ main push → build → syntax check → test → arena server → Pages 자동 배포
```

[`play`](https://arcligh.site) &nbsp; [`repo`](https://github.com/kjm030131-cell/orbit-breaker)

<details>
<summary><code>arch.mmd</code> — 구조 펼쳐보기</summary>

```mermaid
flowchart LR
  P[Player<br/>browser] -->|three.js client| G[Pages<br/>arcligh.site]
  G -->|score submit| W[Worker API]
  W -->|server-side verify| D[(D1<br/>ranking)]
  P <-->|WebSocket 1v1| A[Durable Object<br/>arena]
  R[git push main] --> C[GitHub Actions<br/>build · check · test] --> A & G
```

</details>

---

### 홈런왕 &nbsp; `web → Unity 6 port, WIP`

<img src="https://raw.githubusercontent.com/kjm030131-cell/homerun-king/main/unity/docs/unity-game.jpg" width="600" alt="homerun-king unity" />

친구들끼리 방 코드로 모여서 하는 잠실 구장 3D 멀티 야구.

```diff
+ 타구·투구 물리: 항력 · 마그누스 · 스핀 감쇠 · 바람 적분, 실제 구장 치수
+ 9인 수비 AI: 낙구 예측, 중계·백업, 주자 태그업·추가 진루 판단
+ 서버 권위 시뮬레이션 (Workers + Durable Objects), 클라 예측·보간
+ 웹캠 포즈 추정 → OneEuro 필터 → 스윙 타이밍 판정
+ Unity 이식: 같은 seed로 CPU vs CPU 9이닝, 이벤트 1,893개 웹판과 전부 일치
```

[`play (web)`](https://homerun-king.jaemin-poker.workers.dev) &nbsp; [`repo`](https://github.com/kjm030131-cell/homerun-king) &nbsp; [`unity/`](https://github.com/kjm030131-cell/homerun-king/tree/main/unity)

---

### 친구들의 홀덤 &nbsp; `poker room`

친구 전용 텍사스 홀덤. 가상 칩, 2~10인 비밀 방.

```diff
+ 방 코드 + 비밀번호, 카드 순차 공개, 칩·딜 애니메이션
+ 족보 판정 · 쇼다운 · 10분 블라인드 상승 · 리바이 제한 · 연습용 AI
+ Cloudflare Workers + D1 직접 호스팅, 모바일 반응형
```

[`play`](https://friends-holdem.jaemin-poker.workers.dev) &nbsp; [`repo`](https://github.com/kjm030131-cell/friends-holdem)

---

### MiniCraft &nbsp; `voxel`

Three.js 브라우저 복셀 샌드박스. 타이틀, Safari 포인터 락 대체 처리, 트랙패드 보정, 절차적 효과음, 파티클, 1인칭 뷰모델.

[`repo`](https://github.com/kjm030131-cell/minicraft)

---

### etc

| repo | |
|---|---|
| [`bonghap`](https://github.com/kjm030131-cell/bonghap) | 스마트 음식물 쓰레기통 IoT, 펌웨어 + oneM2M Mobius |
| [`ggongcam`](https://github.com/kjm030131-cell/ggongcam) | 졸업작품 꽁줍이(담배꽁초 수거 로봇) 비전, 꽁초 인식 + 로봇팔 좌표 계산 |

---

### activity

<img src="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/main/profile-3d-contrib/profile-night-rainbow.svg" alt="3d contrib" />

<p>
  <img src="https://github-profile-trophy.vercel.app/?username=kjm030131-cell&theme=tokyonight&no-frame=true&no-bg=true&margin-w=6&column=7" alt="trophy" />
</p>

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=kjm030131-cell&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" alt="stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kjm030131-cell&layout=compact&theme=github_dark&hide_border=true&langs_count=6" alt="langs" />
</p>

<img src="https://streak-stats.demolab.com?user=kjm030131-cell&theme=github-dark-blue&hide_border=true" alt="streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/output/snake.svg" alt="contribution snake" />
</picture>

<details>
<summary><sub><code>↑ ↑ ↓ ↓ ← → ← → B A</code></sub></summary>

```console
$ ./arclight --pilot=jaemin --difficulty=nightmare
[OPERATOR] 앰버 1, 캐터펄트 정렬 완료. 발진 허가.
[SYSTEM]   beam saber ......... OK
[SYSTEM]   lock-on ............ OK
[SYSTEM]   sleep .............. NOT FOUND
> launching in 3.. 2.. 1..
```

</details>
