# FabTrace 프로젝트 백로그

반도체 소재 공장을 위한 LOT 추적·공정 품질 플랫폼 (SK에코플랜트 머티리얼즈 AI/DT담당 스마트팩토리개발 신입 대비 포트폴리오)

## 확정된 것
- 프로젝트 이름: FabTrace (2026-12-04 웹 검색 기준, 같은 이름의 제조 IT 회사는 확인되지 않음. 비슷한 이름으로 FibreTrace(섬유 추적)가 있음)
- 구성: 미니 MES → 가상 설비 수집 + SPC/FDC(InfluxDB) → Docker Compose + GitHub Actions → AI 비서(읽기 전용 계정 + AI 전용 View)
- 원칙: 업무 로직(Service 계층)은 직접 작성, 반복 작업과 검증은 Claude Code에 맡김

## 로드맵 (2026-12-04 확정): 각 영역을 얇게 관통하며 키움
- 영역: ① 미니 MES / ② 수집·분석 / ③ 배포 / ④ AI 비서. 파이프라인 v1~v4는 ② 안의 단계
- 0. 워킹 스켈레톤 (1주): 기능 없이 전 구성요소 연결. 가상 설비가 무작위 숫자 1개 전송 → 수집 서버 → DB 테이블 1개 → MES API → React 표 1개. docker compose up 한 번에 실행, GitHub Actions는 빌드만
- MVP: ① LOT 투입·완료 + ② 파이프라인 v1 + 가상 설비를 KAMP 데이터 재생 방식으로 교체 + ③ Docker Compose. "설비 → 수집 → DB → 화면"이 한 줄로 이어짐
- 1차 (신뢰성): ① LOT 분할·이력 + ② 파이프라인 v2(중복 제거·버퍼·KAMP 재생 데이터에 고장 주입 테스트) + ③ CI
- 2차 (품질·AI): ① 설비 기준정보 + ② v3 실시간 SPC 알람 + 장비이상 조기탐지(FDC) 통합 + 품질 이상탐지/진단 + ④ AI 비서 자연어 조회(API 도구)
- 3차 (확장): ② v4 MQTT(선택) + ④ 읽기 전용 View + SQL + DW(선택) + 공정운영 최적화 분석 노트북(선택)
- 차수마다 README에 "무엇을 개선했는지" 기록

## 기술 스택 (2026-12-04 확정)
- 백엔드: C# / ASP.NET Core Web API + Dapper + MS-SQL
- 화면: React 단독 + Grafana (센서 모니터링). jQuery는 사용하지 않음
- AI 모델: Python(scikit-learn)으로 오프라인 학습 → ONNX로 내보내기 → C# 수집 서버에서 ONNX Runtime으로 실시간 판정
- 선택 이유: 목표 직무가 C#/.NET·MS-SQL, 공고에 React 명시, 제조 IT는 신입 경쟁이 상대적으로 덜함. Java와 C#은 개념이 거의 같아 전환 가능

## KAMP 데이터 활용 (2026-12-04 결정)
- KAMP(kamp-ai.kr): 중기부·KAIST 운영 제조 AI 플랫폼. 약 50종 데이터셋 + 가이드북. 목적별 분류(예지보전, 품질 보증, 공정 최적화)
- 활용처
  - 가상 설비: 무작위 숫자 대신 KAMP 시계열을 시간순 재생 (가장 효과 큼)
  - FDC: 라벨 데이터로 이상감지 모델 학습·검증
  - SPC: 품질 측정값으로 관리한계 계산
  - 산출물: 데이터셋 컬럼 → FabTrace 메시지 형식 매핑표(데이터 매핑 정의서)
  - 도메인 공부: 가이드북의 공정 개요와 Pain point
- 데이터셋 후보 (포털에서 확인 필요)
  - 1순위: 용해탱크 (온도 유지 + 교반 배치 공정 → 화학·소재 반응기와 구조 유사)
  - 화학 업종 데이터셋 존재 여부 확인
  - 반도체 장비 정밀가공 MCT + 3차원 측정 데이터 (SPC 연습용)
- UCI SECOM과 역할 분담: 스트림 재생·실시간 FDC = KAMP 시계열 / 반도체 맥락의 오프라인 분석 = SECOM (LOT 요약값이라 스트림 재생 부적합)
- README 문구: "실제 반도체 소재 공정 데이터는 공개되지 않아, 탱크 기반 배치 공정이라는 점에서 구조가 유사한 KAMP 용해탱크 데이터로 대체"
- 라이선스: KAMP 이용약관 직접 확인 (2차 자료상 모델 상업 활용 가능, 원본 재판매 제한). 원본은 GitHub에 올리지 않음
  - data/raw/는 .gitignore, README에 다운로드 안내, 저장소에는 변환·재생 코드와 직접 만든 작은 샘플만

### KAMP 기반 AI 과제
| 우선순위 | 과제 | 방법 | 평가 | 범위 |
| --- | --- | --- | --- | --- |
| 주력 | 장비이상 조기탐지 | 비지도 이상탐지 (Isolation Forest, 오토인코더) | 고장 몇 분 전 경보, 오경보 횟수 | 2차, 실시간 FDC로 통합 |
| 보조 | 품질 이상탐지/진단 | 분류 (랜덤포레스트, XGBoost) + SHAP 원인 변수 | 재현율·정밀도 (정확도 금지) | 2차, MES 화면에 결과·원인 표시 |
| 선택 | 공정운영 최적화 | 결과 예측 모델 + 운전 범위 내 조건 탐색 | 엔지니어 검토용 "추천"만 | 3차, 분석 노트북 |
- 상관관계 ≠ 인과관계: 최적화 결과는 자동 제어가 아니라 추천
- 데이터 한계(짧은 기간, 적은 고장 사례)를 문서화. 예: 고장이 적으면 시간순 분할로 평가

## 데이터 파이프라인 설계 (2026-12-04 결정)

### 데이터 분류
| 종류 | 예 | 유실 허용 | 속도 | 저장 |
| --- | --- | --- | --- | --- |
| 업무 이벤트 | Track-in/out, 설비 상태 변경 | 불가 | 수 초 이내 | MS-SQL |
| 센서값 (FDC용 trace) | 온도, 압력, 유량 (1초) | 일부 허용 (유실은 반드시 기록, 핵심 파라미터는 불가로 지정 가능) | 실시간 | InfluxDB |
| 분석 결과 | SPC 위반, FDC 이상 알람 | 불가 | 즉시 | MS-SQL + SignalR |
| 기준정보 | 설비, 제품, 관리한계 | 불가 | 느려도 됨 | MS-SQL |
- SPC 계측값(LOT별 두께·순도 등)은 품질 데이터로 유실 불가

### 메시지 계약 (공통 머리말)
- equipId, seq(설비별 1씩 증가: 중복 제거·누락 감지), eventTime(설비 발생 시각, UTC. 수신 시각은 별도 저장), type, payload

### 멱등성
- 최종 방어선은 DB 유니크 제약 (EquipId, Seq). 중복 키 오류(2627/2601)는 무시하고 로그
- 업무 이벤트는 인박스 패턴: ProcessedMessage INSERT + 업무 처리를 한 트랜잭션으로. LOT 상태 검사로 이중 방어
- InfluxDB는 measurement + tag + timestamp가 같으면 덮어써서 자동 해결

### 버퍼 정책
- System.Threading.Channels, 종류별로 채널 분리, 크기 제한(Bounded) 필수. Unbounded 금지
- 센서: DropOldest. 버린 데이터 자체는 남기지 않고, 버린 건수를 지표·손실 기록 테이블에 남김 (itemDropped 콜백, 1분 요약)
- 업무 이벤트: Wait(배압). 일정 시간 안에 못 넣으면 로컬 파일(spool)에 기록 후 DB 회복 시 재처리
- 처리 불가 메시지는 Dead Letter 테이블(원문 + 오류 이유), 일시적 오류는 지수 백오프 재시도
- 개선 아이디어: 버퍼가 차오르면 버리는 대신 다운샘플링

### 처리
- 센서는 1초 또는 500건 단위 일괄 쓰기
- 실시간 SPC/FDC: v3는 수집 서버 프로세스 메모리에서 판정(방식 ①, FDC 모델은 ONNX Runtime), 재시작 시 InfluxDB 최근 값으로 창 복구. v4에서 브로커 구독 방식 별도 분석 서비스로 분리(방식 ③)
- 수집·분석 → MES는 한 방향(알람 저장 + MES 내부 API → SignalR). 관리한계 변경은 기준정보 재로드
- DW: 워터마크 + 겹치게 가져오기(예: 15분) + upsert. 주기는 설정값(야간 기본, 1시간도 가능)

### 파이프라인 단계 (② 영역 내부)
- v1: 설비 → 수집 서버 → DB 직접 저장
- v2: 순번·중복 제거, 버퍼, 일괄 쓰기, Dead Letter + 시뮬레이터 고장 주입(중복, 순서 뒤바뀜, 연결 끊김, 깨진 메시지) 테스트
- v3: 실시간 SPC 판정 + SignalR 알람
- v4 (선택): MQTT 브로커(Mosquitto 컨테이너) 도입. 토픽 예: fabtrace/{equipId}/sensor, fabtrace/{equipId}/event, fabtrace/alarm. Kafka는 "확장 시 아키텍처"로 README에만 언급

### 파이프라인 산출물 (포트폴리오용 최소 4종)
- [ ] 데이터 분류·정책서
- [ ] 인터페이스 정의서 (데이터 계약)
- [ ] 아키텍처 설계서 (흐름도 + 장애 처리)
- [ ] 고장 주입 테스트 결과
- [ ] 데이터 매핑 정의서 (KAMP 컬럼 → 메시지 형식)
- 참고: 국내 SI 필수 산출물은 인터페이스 정의서, 테이블 정의서, 데이터 매핑 정의서

## Git 운영
- 브랜치: GitHub Flow. main 보호(직접 푸시 금지, CI 통과 후 merge), 명세 하나 = feature 브랜치 하나, squash merge
- 역할: Claude = 브랜치 생성·커밋 메시지·PR 설명 / 나 = diff 확인·푸시·merge
- 첫 기능 1~2개는 커밋부터 merge까지 직접 수행한 뒤 커밋을 Claude에게 넘김 (Git 퀴즈 7/10, 충돌 해결·.env 처리는 정답)

## Claude Code 구성: 필수 (처음부터)
- [ ] CLAUDE.md (200줄 이내, 시작 시 docs/progress.md 읽기 지시 포함)
- [ ] .claude/settings.json: 최소 하네스(.env 수정 금지, docker compose down -v·git push 금지, settings.json·hook 스크립트 자체 보호)
- [ ] docs/progress.md: 세션 인수인계
- [ ] docs/specs/_template.md: 명세 템플릿
- [ ] docs/domain/lot-state-machine.md: LOT 상태 전이표
- [ ] docs/domain/glossary.md: MES·LOT·SPC·FDC 용어
- [ ] docs/backlog.md: 이 백로그의 사본 (Claude Code는 claude.ai 프로젝트 문서를 직접 읽지 못함)
- [ ] docs/prd.md: 제품 요구사항 문서 (1~2쪽)

## Claude Code 구성: 권장 (작업이 쌓이면 생성)
- [ ] docs/learning-log.md: 학습 노트 + 예상 면접 질문 (explain Skill이 기록, description에 "학습 노트에 기록해 줘" 포함)
- [ ] .claude/rules/testing.md: 테스트 이름 규칙, 반드시 테스트할 대상
- [ ] README.md: 면접관용 소개 (문제 정의, 아키텍처, 실행 방법, 설계 결정)
- [ ] .claude/skills/handoff: progress.md 갱신 Skill
- [ ] .claude/skills/status: progress.md + 명세 체크박스 + TODO + 테스트 결과 요약

## Claude Code 구성: 나중에
- [ ] docs/adr/_template.md: 맥락 / 선택지 / 결정 / 결과 (첫 ADR 쓸 때)
- [ ] Skills (같은 작업을 2~3번 반복한 뒤): new-api, db-migration, adr, explain
- [ ] Subagents: domain-reviewer, code-reviewer (읽기 전용), test-writer
- [ ] 하네스 추가: 자동 포맷 hook(C# 작성 시작 시), CI(③ 단계), 사고가 날 때마다 규칙 하나씩

## ADR 후보 (실제로 선택지를 비교한 결정만)
- 기본 스택: C#/.NET vs Java/Spring
- DB 접근: ADO.NET vs Dapper vs EF Core
- 센서 저장소: MS-SQL vs InfluxDB vs TimescaleDB
- 실시간 화면: 폴링 vs SignalR
- 설비 통신: TCP 소켓 vs Modbus TCP vs OPC UA
- 이상감지: 임계값 규칙 vs Isolation Forest vs 오토인코더
- 모델 실행: ONNX Runtime(C# 내장) vs Python 추론 서버
- 데이터 출처: 무작위 생성 vs KAMP 재생 vs SECOM (반도체 소재 실데이터 부재)
- AI 비서 데이터 접근: 직접 SQL vs API 도구 vs 읽기 전용 View
- 배포: 직접 설치 vs Docker Compose vs Kubernetes
- 복제 DB·DW: 구현 vs 설계만
- 화면: React vs Vue.js vs jQuery (React 단독 선택)
- 버퍼 정책: 종류별 채널 분리, 센서 DropOldest vs 업무 이벤트 Wait + spool
- 멱등성: 유니크 제약 vs 인박스 패턴
- 실시간 분석 위치: 수집 서버 내부 vs 별도 분석 서비스
- 메시징: 내부 버퍼 vs MQTT vs Kafka
- 개발 순서: 영역별 완성 vs 워킹 스켈레톤 후 얇게 관통

## 보강할 학습 영역
- C#: 참조/값 타입, async/await (역량 진단 7/12)
- 웹: HTTP 상태 코드(401 vs 403), 파라미터 쿼리와 SQL Injection
- DB: 트랜잭션 경계를 업무 사건 단위로 판단하기
- Git (퀴즈 7/10): reset --soft vs revert(푸시 전/후), git diff vs git diff --staged, squash merge 결과
- ML 평가: 불균형 데이터의 재현율·정밀도, 시간순 분할, SHAP
- 정리 문서: C#/.NET 기본기와 웹 기초 정리 (https://claude.ai/artifact/1s1GmcgvUu9LnPBvFN3Jea)
