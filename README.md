# 스타크래프트 모작 | 여러 유닛이 같은 명령을 각자의 경로로 수행합니다

WinAPI와 GDI로 실시간 전략 게임을 구현한 개인 프로젝트입니다. 여러 유닛이 같은 지점으로 공격 이동할 때도 각자 출발 위치와 마주치는 적이 다릅니다. 명령을 내릴 때는 목적지를 공유하고, 경로 탐색과 교전 대상 선택은 각 유닛이 맡도록 했습니다.

[프로젝트 영상](https://geonbo-game-client.kind-bead-3249.chatgpt.site/#starcraft) · [노션 포트폴리오](https://shy-scorpio-3d0.notion.site/43bb8c3c75e281b8b791cdfcb9bf6da3) · [기술소개서 PDF](https://geonbo-game-client.kind-bead-3249.chatgpt.site/media/presentation.pdf) · [코드리뷰서 PDF](https://geonbo-game-client.kind-bead-3249.chatgpt.site/media/code-review.pdf)

**목차**　[명령 전달](#공격-이동을-명령하고-경로를-계산하는-과정) · [시야 갱신](#시야-갱신과-화면-그리기의-범위를-나눴습니다) · [구현 범위](#구현한-범위) · [코드 지도](#코드-지도) · [빌드](#빌드) · [스타크래프트 시연 영상](https://www.youtube.com/watch?v=X-KJvC9OCoU)

![StarCraft swarm battle](https://raw.githubusercontent.com/tnestyle70/Winters_Engine/main/docs/media/starcraft_swarm_battle.gif)

## 공격 이동을 명령하고 경로를 계산하는 과정

플레이어는 여러 유닛을 선택하고 한 번만 클릭합니다. 각 유닛은 목적지로 가는 도중에 적을 만나면 교전하고, 교전이 끝나면 남은 경로를 따라가야 합니다.

[명령 관리자는 목적지를 담은 지시](CCommandMgr.cpp#L454-L486)를 선택한 유닛마다 전달합니다. [유닛이 명령을 시작할 때](CUnit.cpp#L227-L242) 경로가 비어 있으면 자기 좌표와 목적지를 길찾기 함수에 넘깁니다. 이동과 교전은 [명령 큐의 첫 항목](CUnit.cpp#L67-L95)을 갱신하며 이어갑니다.

~~~text
Win32 Input
→ CCommandMgr
→ Unit Order Queue
→ Unit FSM / Navigation / Combat
→ GDI Render
~~~

아래는 [각 유닛이 공격 이동을 시작하는 부분](CUnit.cpp#L227-L242)입니다. 경로 탐색의 출발점은 그 유닛의 현재 위치이고 목적지는 명령에 담긴 좌표입니다.

~~~cpp
if (order.path.empty())
{
    Vec2 start = { m_tInfo.fX, m_tInfo.fY };
    order.path = CNavMgr::Get_Instance()->RequestPathWorld(start, order.dst);
    if (order.path.empty())
    {
        order.path.push_back(order.dst);
    }
}
order.iPathIndex = 0;
~~~

길찾기 결과가 비었을 때는 목적지를 경로에 직접 추가합니다. 이 경우 장애물을 우회하는 경로는 보장되지 않습니다. 코드에서는 설명 주석을 생략했습니다.

- `CCommandMgr` — 이동, 공격, Attack-Move 명령 생성과 선택 유닛 배포
- `CUnit` — 명령 큐 소비, 이동·추적·공격 상태 전환
- `CNavMgr` — 8방향 Octile 휴리스틱 기반 A* 경로 탐색
- `CFogMgr` — `UNKNOWN / EXPLORED / VISIBLE` 3상태 전장의 안개와 캐시 DC
- `CObjMgr` — 갱신 중 즉시 삭제를 피하는 pending-delete 수명 관리
- `CTileMgr`·`CEdit` — 타일 편집과 맵 저장·불러오기

## 시야 갱신과 화면 그리기의 범위를 나눴습니다

플레이어가 카메라를 옮기면 이전에 탐색한 지역과 지금 아군이 보고 있는 지역을 구분해야 합니다. 매 프레임 모든 유닛의 시야를 다시 계산하면 유닛 수가 늘수록 같은 검사를 자주 반복하게 됩니다.

[CFogMgr::Update](CFogMgr.cpp#L63-L75)는 일정 시간이 지났을 때 기존 시야를 탐색한 지역으로 돌리고, 아군과 스캔으로 보이는 타일을 갱신합니다. 아래는 설명 주석을 생략한 갱신 조건과 호출 순서입니다.

~~~cpp
float dt = CTimeMgr::Get_Instance()->GetDT();
m_fFogUpdateRate += dt;
if (m_fFogUpdateRate >= UPDATE_INTERVAL)
{
    m_fFogUpdateRate = 0.f;
    ResetVisibleToExplored();
    UpdateVision();
    UpdateScan();
}
~~~

시야가 바뀐 결과는 다음 갱신 시점까지 늦게 나타날 수 있습니다. [화면을 그리는 함수](CFogMgr.cpp#L263-L291)는 현재 스크롤 위치와 화면 크기로 타일 범위를 정해 필요한 구간만 순회합니다.

마인크래프트 던전스에서 카메라 밖의 지형을 구역 단위로 검사한 과정은 [08 최적화와 프로파일링](https://shy-scorpio-3d0.notion.site/43cb8c3c75e28177b247dea9c3e149d7)에서 볼 수 있습니다.

## 구현한 범위

- Terran, Protoss, Zerg의 유닛·건물·생산·전투 흐름
- Move, Attack, Attack-Move를 하나의 명령 큐로 연결
- GDI 마스킹·알파 블렌딩 기반 2D 렌더링과 FMOD 사운드
- 선택, 드래그, 충돌, 미니맵, 전장의 안개와 맵 편집 도구
- `CStage → CCommandMgr → CUnit`으로 이어지는 Attack-Move 코드 경로

## 코드 지도

[게임 갱신](CStage.cpp) → [명령 생성](CCommandMgr.cpp#L454-L486) → [명령 큐](CUnit.cpp#L67-L95) → [경로 탐색](CNavMgr.cpp) · [전장의 안개](CFogMgr.cpp) · [객체 삭제 지연](CObjMgr.cpp)

## 빌드

- Windows, Visual Studio 2022
- `Starcraft.slnx` 또는 `Starcraft.vcxproj`
- 검증한 구성은 `Debug Win32`입니다.
- FMOD Ex SDK의 헤더·라이브러리·런타임은 저장소에 포함하지 않으며 별도로 연결해야 합니다.
- x64 빌드는 x64용 FMOD 라이브러리가 필요합니다.
- 실행에는 저장소에 포함되지 않은 학습용 게임 리소스가 별도로 필요합니다.

## 현재 한계

- 학습 목적으로 만든 WinAPI/GDI 단일 클라이언트이며 네트워크 대전은 포함하지 않습니다.
- 게임 객체는 상속 구조로 구성했으며 화면을 GDI로 그립니다.
- 코드 구조와 문제 해결 과정을 공개하며, 원작의 상표·저작권과 무관한 비상업 포트폴리오입니다.

## 에셋 고지

서드파티 게임 이미지·사운드 리소스는 저장소에 포함하지 않습니다. 공개 GIF는 구현 결과 설명용입니다.
