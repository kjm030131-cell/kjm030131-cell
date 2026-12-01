<img src="assets/header.svg" width="100%" alt="KIM JAEMIN" />

```console
$ cat ./focus.txt
링크 하나로 바로 하는 웹 3D 게임
엣지 서버 권위 멀티플레이 (Cloudflare Workers + Durable Objects)
직접 짠 물리와 타격감 튜닝
웹 → Unity 6 이식, 결정적 비교 테스트로 동일성 검증
```

<img src="assets/radar.svg" width="100%" alt="projects" />

<img src="assets/loadout.svg" width="100%" alt="stack" />

---

### `01` ARCLIGHT

<a href="https://arcligh.site"><img src="https://raw.githubusercontent.com/kjm030131-cell/orbit-breaker/main/ui/logo_arclight.webp" width="440" alt="ARCLIGHT" /></a>

```yaml
record:   2026 SCHU AI·SW Festival 게임개발 경진대회 대상
genre:    120초 우주 메카 스코어 어택 + 1:1 실시간 기체 대전
role:     기획, 클라이언트, 대전·순위 서버, 배포 파이프라인 등 개발 대부분
combat:   빔 사벨 3단 콤보, 락온, 회피·부스트 분리, 옵션 장비 4종, 보스 3웨이브
server:   Durable Object 1:1 대전(부위 파괴), D1 학번 순위, 서버측 점수 검증
pipeline: main push → build → check → test → 대전 서버 → Pages 자동 배포
```

<details>
<summary>구조</summary>

```mermaid
flowchart LR
  P[Browser<br/>three.js] --> G[Cloudflare Pages]
  P -->|score| W[Worker API]
  W -->|verify| D[(D1 ranking)]
  P <-->|WebSocket 1v1| A[Durable Object<br/>arena]
  R[push main] --> C[GitHub Actions<br/>build · check · test] --> A & G
```

</details>

[`play`](https://arcligh.site) &nbsp; [`repo`](https://github.com/kjm030131-cell/orbit-breaker)

---

### `02` 홈런왕

<img src="https://raw.githubusercontent.com/kjm030131-cell/homerun-king/main/unity/docs/unity-game.jpg" width="560" alt="homerun-king unity" />

```yaml
genre:    잠실 구장 3D 멀티 야구 (방 코드, 정규 경기 · 홈런 더비 · 타격 연습)
physics:  항력 · 마그누스 · 스핀 감쇠 · 바람 적분, 실제 구장 치수
ai:       9인 수비(낙구 예측, 중계·백업), 주자 판단(태그업 · 추가 진루)
net:      Workers + Durable Objects 서버 권위 시뮬레이션, 클라 예측·보간
input:    웹캠 포즈 추정 → OneEuro 필터 → 스윙 타이밍 판정
unity:    Unity 6 URP 이식 중. 같은 seed로 9이닝 돌려 이벤트 1,893개 웹판과 전부 일치
```

[`play`](https://homerun-king.jaemin-poker.workers.dev) &nbsp; [`repo`](https://github.com/kjm030131-cell/homerun-king) &nbsp; [`unity/`](https://github.com/kjm030131-cell/homerun-king/tree/main/unity)

---

### `03` 친구들의 홀덤

```yaml
genre:    친구 전용 텍사스 홀덤, 가상 칩, 2~10인 비밀 방
features: 방 코드 + 비밀번호, 카드 순차 공개, 족보 판정 · 쇼다운, 블라인드 상승, 연습용 AI
stack:    Cloudflare Workers + D1, 모바일 반응형
```

[`play`](https://friends-holdem.jaemin-poker.workers.dev) &nbsp; [`repo`](https://github.com/kjm030131-cell/friends-holdem)

---

### `04` MiniCraft

```yaml
genre:    Three.js 브라우저 복셀 샌드박스
features: 타이틀 화면, Safari 포인터 락 대체 처리, 트랙패드 보정, 절차적 효과음, 파티클, 1인칭 뷰모델
```

[`repo`](https://github.com/kjm030131-cell/minicraft)

---

### etc

| repo | |
|---|---|
| [`ggongcam`](https://github.com/kjm030131-cell/ggongcam) | 졸업작품 꽁줍이(담배꽁초 수거 로봇) 비전, 꽁초 인식 + 로봇팔 좌표 계산 |
| [`bonghap`](https://github.com/kjm030131-cell/bonghap) | 스마트 음식물 쓰레기통 IoT, 펌웨어 + oneM2M Mobius |

---

<img src="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/main/profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="3d contrib" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/kjm030131-cell/kjm030131-cell/output/snake.svg" width="100%" alt="contribution snake" />
</picture>
