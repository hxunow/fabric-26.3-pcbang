# Fabric 26.3 인스턴스 (PC방용 임시 백업)

원본: Modrinth App 인스턴스 `Fabric 26.4 (1)` — 실제 버전 **Minecraft 26.3 + Fabric Loader 0.20.1**

## 포함 내용
- `mods/` — 활성 26개 (fabric-api 0.170.0+26.3, sodium 0.9.4, iris 1.12.3, lithium, ferritecore, immediatelyfast, meteor-client 26.3-62, litematica/malilib, xaero minimap/worldmap, modmenu, appleskin, continuity, entityculling/ETF, skinlayers3d, shulkerboxtooltip, MouseTweaks, notenoughanimations, mezz_config, placeholder-api, Clumps, Gamma-Utils 26.4)
  - 비활성(`.disabled`): baritone-meteor-26.4, jei-26.3, meteor-client-26.4.1-local
- `config/` `options.txt` `servers.dat` (join.wrd.kr:25443, join.wrd.kr:25885)
- `saves/새로운 세계` — 싱글 월드
- `resourcepacks/` `shaderpacks/` `xaero/` `meteor-client/` `litematica` `baritone` 설정

제외: 스크린샷, 로그, 크래시 리포트, `.fabric` 캐시, `session.lock`

## PC방에서 세팅
1. **Modrinth App** 설치 → Microsoft 계정 로그인 (https://modrinth.com/app)
2. `+ Create instance` → 이름 아무거나 → **Minecraft 26.3** → **Fabric** 선택 → 생성
3. 인스턴스 우클릭 → **Open folder** → 압축 풀은 내용물(`mods`, `config`, `saves`, `resourcepacks` ... `options.txt`, `servers.dat`)을 전부 덮어쓰기 복사
4. Launch → 멀티플레이 서버 목록에 `join.wrd.kr` 2개 있음

### 바로 실행 체크리스트
- Java: Modrinth App이 자동으로 맞는 Java를 받음 (수동이면 Java 21+)
- RAM: 인스턴스 Settings → 최소 4GB 권장
- 월드 `새로운 세계`는 싱글 전용. 서버 놀 거면 세이브는 안 건드려도 됨.

## 주의
- `Gamma-Utils-Fabric-3.2.3+mc26.4.jar`는 26.4용 (원본에 그대로 있음). 문제 생기면 `.disabled`로 변경.
- baritone은 26.3에서 mixin 충돌(ComeCommand)로 비활성 상태. 되살리지 말 것.
- 이 저장소/릴리스는 임시용. 다 쓰면 삭제.
