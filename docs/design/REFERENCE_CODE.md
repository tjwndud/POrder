# Reference Code For ZC3PP0004

이 문서는 Claude 또는 다른 개발자가 `zc3pp0004` 생산오더 프로그램을 구현할 때 같이 전달할 참고 코드 목록이다.  
구현 기준 문서는 먼저 `docs/design/PRODUCTION_ORDER.md`이고, 아래 코드는 화면/ALV/이벤트/기존 PP 흐름을 맞추기 위한 보조 자료로 사용한다.

## Read Order

1. `C:\Users\user\Documents\Codex\2026-04-28\new-chat\생산오더\AGENTS.md`
   - ABAP 하네스 기본 규칙.
   - include split, ALV 작성 위치, FORM 흐름, 금지사항을 먼저 따른다.

2. `C:\Users\user\Documents\Codex\2026-04-28\new-chat\생산오더\docs\design\PRODUCTION_ORDER.md`
   - 이번 생산오더 프로그램의 실제 상세 설계.
   - 자재요청, 생산시작, 일생산수량입력, 생산종료, 백플러시 경계, MM 연계 기준은 이 문서를 우선한다.

3. `C:\Users\user\Documents\Codex\2026-04-28\new-chat\생산오더\Workspace\zc3pp0004`
   - 실제 구현 대상 골격.
   - `zc3pp0004.txt`, `zc3pp0004top.txt`, `zc3pp0004c01.txt`, `zc3pp0004o01.txt`, `zc3pp0004i01.txt`, `zc3pp0004f01.txt`, `zc3pp0004s01.txt`.
   - 이 폴더 안에서만 프로그램 코드를 채운다.

## Closest Local PP Reference

### MRP Program

Path:

`C:\Users\user\Documents\Codex\2026-04-28\new-chat\abap-harness\workspaces\zrc3pp0001`

Files:

- `zrc3pp0001.txt`
- `zrc3pp0001top.txt`
- `zrc3pp0001c01.txt`
- `zrc3pp0001o01.txt`
- `zrc3pp0001i01.txt`
- `zrc3pp0001f01.txt`
- `zrc3pp0001s01.txt`

Use for:

- 기존 PP 프로그램의 include 구성.
- `PPLANID`, `MRPNO`, MRP 결과 흐름 확인.
- `ZTC3PP0010`, `ZTC3PP0023` 쪽 조회 흐름을 맞출 때 참고.

Do not copy blindly:

- 이번 프로그램은 모듈풀 중심 생산오더 관리 화면이다.
- MRP 계산/AMDP/CDS 구조를 새로 들고 오지 않는다.

## GitHub Local Clone References

Base path:

`C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING`

Remote:

`https://github.com/tjwndud/ABAP-PROGRAMING.git`

### Splitter ALV Main Reference

Path:

`C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\BKPF 데이터 스플리터 화면 (zcl3r15_92)`

Use for:

- `CL_GUI_DOCKING_CONTAINER`
- `CL_GUI_SPLITTER_CONTAINER`
- 좌/우 또는 상/하 컨테이너 분리.
- 다중 ALV grid 생성.
- ALV variant handle 분리.
- `set_table_for_first_display`
- `refresh_table_display`

Apply to this program:

- 화면 `0100`에서 메인 ALV와 하단 좌우 ALV를 구성할 때 참고한다.
- 이번 프로그램은 메인 ALV 1개와 하단 splitter 2개 구조가 기준이다.
- 권장 객체명은 역할 기반으로 둔다.
  - `go_main_grid`
  - `go_left_grid`
  - `go_right_grid`
  - `go_container`
  - `go_splitter`

### ALV Event Reference

Path:

`C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\ALV 이벤트 예제 (zrcl3_15_evt)`

Use for:

- `C01` local event class 작성.
- ALV event method를 얇게 유지하고 `PERFORM`으로 위임하는 패턴.
- double click, hotspot click, toolbar event 형태 참고.

Apply to this program:

- 메인 ALV 행 선택 또는 double click 시 하단 BOM/라우팅 ALV와 실적/배치 ALV를 refresh한다.
- 현재 설계상 hotspot은 필수 아님. 행 선택 중심으로 구현한다.
- 이벤트 메서드 안에서 SQL, DB 변경, COMMIT을 수행하지 않는다.

### Toolbar ALV Reference

Path:

`C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\BKPF 툴바 ALV (zcl3r15_80)`

Use for:

- ALV toolbar 또는 application toolbar 처리 방식 참고.
- 버튼 function code 분기 방식 참고.

Apply to this program:

- 이번 프로그램은 화면 상단 application toolbar 또는 버튼 영역 기준으로 `조회`, `자재요청`, `생산시작`, `일생산수량입력`, `생산종료`를 처리한다.
- ALV toolbar와 application toolbar를 섞지 않는다.

### More Splitter Examples

Paths:

- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\BUKRS BSEG 스플리터 (zcl3r15_87)`
- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\EKKO EKPO 스플리터 (zcl3r15_88)`
- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\오더 데이터 스플리터 화면 (zcl3r15_89)`
- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\스플리터 컨테이너 실습 1 (zcl3r15_86)`

Use for:

- `zcl3r15_92`만으로 부족할 때 보조 참고.
- 한 화면에서 선택 행에 따라 상세 ALV를 갱신하는 흐름 확인.

### Production Order Display References

Paths:

- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\CDS 생산오더 ALV (zcl3r15_102)`
- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\생산오더 개요 조회 (zcl3r15_33)`
- `C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\생산오더 조건 조회 (zcl3r15_19)`

Use for:

- 생산오더성 화면의 컬럼 감각, 조회 조건, 상태 표시 참고.
- SAP GUI ALV 화면 톤 참고.

Do not copy:

- 이번 프로그램은 Open SQL 기반 모듈풀로 설계한다.
- CDS 예제는 화면/컬럼 참고용이고 기술 전환 근거가 아니다.

### Dual ALV Reference

Path:

`C:\Users\user\Desktop\GIT HUB UPDATE\ABAP-PROGRAMING\CDS SAP GUI 이중 ALV (zcl3r15_103)`

Use for:

- 2개 ALV 동시 표시 흐름 참고.
- 하단 좌우 ALV의 field catalog/layout 분리 참고.

Do not copy:

- CDS 의존 구조는 가져오지 않는다.

## Extra Generated PP References

Path:

`C:\Users\user\Documents\New project\deliverables\pp_mrp_amdp_design\code_answer_key`

Use only when needed:

- MRP 결과 후처리 흐름.
- 계획오더/MRP 산출값을 생산오더 쪽으로 넘기는 맥락 확인.

Do not copy:

- AMDP/CDS 구현체를 이번 모듈풀 생산오더 프로그램에 직접 끌어오지 않는다.

## Implementation Notes For Claude

- 구현 대상은 `C:\Users\user\Documents\Codex\2026-04-28\new-chat\생산오더\Workspace\zc3pp0004`이다.
- 먼저 TOP/C01/O01/I01/F01/S01 include 구조를 유지한다.
- `0100` 화면이 메인이다.
- 일생산수량 입력은 필요 시 작은 popup screen `0110`으로 둔다.
- 상세 조회 popup은 1차 구현 대상이 아니다.
- 메인 ALV row 선택 시 하단 좌측 BOM/라우팅 ALV, 하단 우측 배치/실적 ALV를 갱신한다.
- DB 변경은 toolbar command에서 FORM으로 위임해 처리한다.
- ALV event method, PAI module 안에는 무거운 SQL/DB 변경/COMMIT을 넣지 않는다.
- 자재요청, 생산시작, 일생산수량입력, 생산종료는 각각 하나의 업무 트랜잭션으로 보고 성공 시 commit, 실패 시 rollback한다.
- `ZTC3PP0015`는 사용하지 않는다.
- 입고대기/입고완료는 `ZTC3PP0022-BSTATUS` 기준이다.

## Hard Guardrails

- `SELECT *` 금지.
- SQL로 필터 가능한 데이터를 넓게 가져와 ABAP에서 거르는 방식 금지.
- `FOR ALL ENTRIES` 사용 시 driver table empty check 필수.
- main screen `0100`은 `STARTING AT`로 호출하지 않는다.
- 화면 종료 시 owned GUI resource를 free한다.
- 백플러시는 이 프로그램에서 수행하지 않는다.
- MM 입고처리도 이 프로그램 범위가 아니다.
- 자재요청 시 실제 재고 차감은 없다.

