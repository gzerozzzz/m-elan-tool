# 모바일 일랜시아 길드 공용 뽑기·강화 툴

길드원들과 함께 사용할 수 있는 **모바일 일랜시아(일랜시아M)** 전용 가상강화 & 펫·탈것 소환 시뮬레이터입니다.  
별도 서버 없이 **GitHub Pages**에 올리면 PC·모바일 어디서나 바로 접속해 사용할 수 있습니다.

---

## 주요 기능

1. **🔨 가상강화 · 캐릭터 장비창**
   - 실제 모바일 일랜시아 `장비` 창(목걸이·투구·얼굴·무기·방패·반지×2·상의·갑옷·날개·신발·하의·펫) 레이아웃 그대로 슬롯을 클릭해 장비를 선택·강화합니다.
   - **전용 강화 실시간 지표(`총 시도 · 성공/대성공 · 파괴 · 최고 강화` + 성공/파괴 비율 바)**, 부위별 프리셋 필터, 일반/축복(+2 점프) 강화서, 마르코프 체인 기대값, **장비 세팅 / 강화 결과 길드방 공유 복사**를 지원합니다.
2. **✨ 마법부여 시뮬레이터**
   - 무기(10,000 갈리드) · 방어구/직업복(5,000 갈리드) · 장신구(25,000 갈리드) 부위별 1~3번 슬롯 옵션 풀, 일반/축복 부여석, 개별 슬롯 잠금, 목표 옵션 자동 부여 및 실시간 소모 지표를 지원합니다.
3. **🐾 펫·탈것 뽑기 시뮬레이터**
   - 펫 53종 / 탈것 20종, 천장 시스템, **동적 최적화(DP) 기반 패키지 최저가 조합 vs 다이아깡 비교**를 제공합니다.
4. **🧬 펫·탈것 합성 시뮬레이터**
   - 모바일 일랜시아 공식 합성 확률(`일반→고급 24%`, `고급→희귀 20%`, `희귀→영웅 16%·천장 20회`, `영웅→전설 14%·천장 15회`, `전설→신화 12%·천장 7회`)과 4마리 재료 소모·천장 게이지·기대 시도 계산을 제공합니다.
5. **✂️ 인게임 스크린샷 아이콘 크롭기 & 사운드/UI**
   - 전 구역 **Paperlogy Medium(500) / Bold(700)** 웹폰트, 레트로 파스텔 스카이 OS UI, 귀여운 **뿅! 뿅! 클릭음 & 부드러운 실패음**을 기본 내장했습니다.
   - 장비창 상단의 **`✂️ 스샷 크롭`** 버튼으로 게임 스크린샷에서 원하는 아이템을 잘라 즉시 적용하거나 `assets/items/`용 PNG로 저장할 수 있습니다.

---

## 배포 주소 & 사용 방법

- **라이브 사이트 (GitHub Pages)**: https://bkpwvktz4f-hash.github.io/m-elan-tool/
- **저장소**: https://github.com/bkpwvktz4f-hash/m-elan-tool

```
├── index.html          # 메인 툴 (GitHub Pages 진입점)
├── README.md           # 안내 문서
└── assets/
    ├── items/          # 장비 아이콘 PNG (예: goblin-shield.png)
    ├── pets/           # 펫 이미지 (예: pet_1_kngR.webp ~ pet_53_kngR.webp)
    └── mounts/         # 탈것 이미지 (예: mount_1.webp ~ mount_20.webp)
```

### Google Sites(구글 사이트)와 함께 쓰기
- 구글 사이트의 "코드 삽입"에 HTML을 직접 붙여넣으면 모바일 하단 바, `localStorage` 자동 저장, 상대경로 이미지가 제한됩니다.
- 대신 **GitHub Pages에 먼저 배포한 뒤**, 구글 사이트에서는 **삽입 → 삽입(URL 기준)** 으로 GitHub Pages 주소를 넣거나 바로가기 버튼 링크로 연결하는 방식을 권장합니다.

---

## 아이템·펫·탈것 이미지 파일명 규칙

이미지가 없어도 기본 도트 SVG / 등급 뱃지로 정상 작동하며, 아래 경로에 파일을 넣으면 자동으로 실제 이미지가 우선 표시됩니다.

### 장비 아이콘 (`assets/items/{id}.png`)
툴 안의 **`✂️ 스샷 크롭 → 💾 PNG 저장`**을 누르면 아래 파일명으로 자동 저장됩니다.

| 부위 | 아이템명 | 파일명 |
|---|---|---|
| 목걸이 | 루비 네클리스 / 사파이어 네클리스 | `ruby-necklace.png`, `sapphire-necklace.png` |
| 투구 | 깃털 투구 / 기사 투구 | `feather-helm.png`, `knight-helm.png` |
| 무기 | 오스 검 / 세드 검 / 데브 대검 | `os-sword.png`, `sed-sword.png`, `dev-greatsword.png` |
| 방패 | 고블린의 방패 / 비스컬의 실드 / 해골의 실드 | `goblin-shield.png`, `biscul-shield.png`, `skull-shield.png` |
| 반지 | 투어마린 링 / 다니움 링 / 테사랏트 링 | `tourmaline-ring.png`, `danium-ring.png`, `tessarat-ring.png` |
| 상의 | 가니쉬 군청 / 가니쉬 연청 | `ganish-gun.png`, `ganish-yeon.png` |
| 갑옷 | 자월 갑옷 / 사슬 갑옷 | `jawol-armor.png`, `chain-armor.png` |
| 날개 | 로마 망토 / 나비 날개 / 다크 엔젤 윙 | `roma-cape.png`, `butterfly-wing.png`, `dark-angel-wing.png` |
| 신발 | 레더슈즈 / 울 슈즈 | `leather-shoes.png`, `wool-shoes.png` |
| 하의 | 군청 반바지 / 밀단 칠부바지 | `guncheong-shorts.png`, `mildan-pants.png` |
| 얼굴 | 고글 안경 | `goggle-glasses.png` |

### 펫 / 탈것 이미지
- 펫: `assets/pets/pet_1_kngR.webp` ~ `assets/pets/pet_53_kngR.webp`
- 탈것: `assets/mounts/mount_1.webp` ~ `assets/mounts/mount_20.webp`
