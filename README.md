<div align="center">

<img src="docs/assets/pyeonaijump-sign.gif" width="720" alt="편AI점 간판 로고 GIF">

# 편AI점

### Discord에서 운영하고 ERP에 기록하는 AI 편의점

판매·재고·입고 예정 수량을 바탕으로 발주안을 만들고, 점주가 승인하면 ERP에 견적 요청 초안을 남깁니다.

![ERP Odoo](https://img.shields.io/badge/ERP-Odoo-714B67)
![워크플로 n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71)
![운영 UI Discord](https://img.shields.io/badge/Operations-Discord-5865F2)
![데이터 PostgreSQL](https://img.shields.io/badge/Data-PostgreSQL%20%2B%20pgvector-336791)

[발표 자료](#한-건의-발주로-보는-자동화) · [시연 기록](#발주-데모) · [설계와 실행 증빙](#필수-산출물) · [로컬 설정](docs/환경세팅가이드.md)

</div>

## 한 건의 발주로 보는 자동화

**발표 11분 · n8n으로 구현한 노코드·로코드 매장 운영 자동화**

### 0:00–1:00 | 내일 음료가 들어오는데 오늘 또 주문해야 할까?

어제 음료가 평소보다 많이 팔렸습니다. 진열대는 비어 가지만 내일 도착할 물량도 있습니다. 점주가 오늘 주문할 수량을 정하려면 판매 내역, 남은 재고, 이미 발주한 수량을 함께 봐야 합니다. 결정하고 나면 공급처와 상품을 찾아 구매 문서에 수량을 다시 입력합니다. 하루에도 여러 상품에서 반복되는 일입니다.

### 1:00–2:00 | 이 과정에서 무엇을 자동화했나

편AI점에서 점주는 Discord로 발주 점검을 요청합니다. n8n이 판매·재고 자료를 모으고 발주안을 돌려줍니다. 점주가 수량이나 전략을 바꾸면 새 조건으로 다시 계산하고, 승인하면 ERP에 견적 요청 초안을 만듭니다. 자동화의 범위는 **자료 수집부터 승인 결과의 기록까지**입니다. 어느 정도의 품절이나 폐기를 감수할지는 점주가 결정합니다.

### 2:00–4:00 | n8n은 어떻게 발주안을 만드는가

| 흐름 | 다음 단계로 넘기는 내용 |
| --- | --- |
| 자료 수집 | 모의 POS 판매 이력과 Odoo의 판매 가능 재고, 필요한 기간 안에 들어올 확정 물량을 읽습니다. |
| 추천 계산 | 예상 수요와 날씨를 반영하고, 현재 재고와 입고 예정량을 고려해 추가 발주 수량을 구합니다. |
| 전략 비교 | 전략별 예상 매출·수익·폐기 손실·미충족 수요를 보여줍니다. 점주는 더 주문했을 때의 이익과 남길 위험을 함께 봅니다. |

**노코드·로코드를 어디에 썼을까요?** n8n에서는 자료를 어느 순서로 읽고, 결과를 어디에 보내며, 승인이나 조건 변경에 따라 어느 경로로 갈지를 워크플로 노드로 연결했습니다. 수량 계산은 발주 엔진이, Discord 버튼 입력의 중계는 봇 코드가 맡습니다. 점주가 조건을 바꾸면 같은 수집·계산 흐름을 다시 사용할 수 있습니다. [워크플로우 설계서](docs/노코드워크플로우설계서.md)

### 4:00–6:00 | 점주가 매장 PC 앞에 없어도 승인할 수 있을까?

계산을 자동화해도 승인할 때마다 사무실로 돌아와야 한다면 업무는 그 자리에서 멈춥니다. **Discord를 선택한 이유는 모바일과 PC에서 같은 채널의 발주안을 확인하고 응답할 수 있기 때문입니다.** 점주는 이동 중에는 휴대폰으로, 매장에서는 PC로 조건 변경이나 승인을 요청할 수 있습니다. 이때 매장의 봇과 n8n 서버는 실행 중이어야 합니다.

기존 시연에서는 점주가 **신선식품은 공격형으로, 음료는 보수형으로** 바꿔 달라고 요청했습니다. n8n이 새 조건으로 계획을 게시하면 점주는 바뀐 결과를 보고 승인합니다. 여기서 장소의 제약을 줄인 것은 Discord이고, 점주가 자료를 다시 모으고 계산할 필요를 없앤 것은 n8n입니다.

### 6:00–7:30 | 승인한 뒤에는 왜 Odoo가 필요한가?

Discord에 ‘승인 완료’가 떠도 구매 담당자가 상품과 수량을 다시 입력해야 하면 일이 한 번 더 생깁니다. **Odoo를 선택한 이유는 POS·재고·구매가 같은 ERP 안에 있어, 추천에 사용한 상품을 실제 구매 문서까지 연결할 수 있기 때문입니다.** n8n이 승인 결과를 넘기면 Odoo에는 공급처와 품목이 있는 **견적 요청 초안**이 생깁니다. 공급처에 주문을 확정하기 전 단계입니다.

오픈소스인 점도 이 프로젝트에 맞았습니다. 팀이 Docker로 같은 버전의 Odoo를 직접 띄우고, 편의점용 애드온과 동일한 데모 DB를 복원할 수 있습니다. 덕분에 팀원은 자신의 환경에서도 Discord에 표시된 문서 번호와 ERP의 구매 기록을 직접 대조할 수 있습니다.

### 7:30–8:30 | 같은 방식으로 줄인 다른 반복 업무

점원이 Discord에서 환불 절차를 물으면 운영 문의 워크플로가 팀 규정집을 검색해 근거 조항과 함께 답합니다. 주·월간 보고서는 정해진 주기에 매출을 집계해 Gmail로 보내고 Discord로 발행을 알립니다. 발주에서는 점주의 승인이 다음 단계를 열고, 보고서에서는 정해진 시간이 실행을 시작합니다.

### 8:30–10:00 | 한 건의 승인이 어디까지 이어졌나

공유 데모 DB에는 POS 판매 대상 상품 **720종**이 있습니다. 구현 결과는 구매 문서 한 건으로 확인할 수 있습니다. 조건을 바꾼 발주안을 승인한 뒤 Discord가 돌려준 번호는 **P00024**였고, Odoo 구매 화면에도 같은 번호의 **견적 요청**이 남았습니다. 아래 GIF는 그때의 실행 기록입니다. [실행 결과서](docs/필수산출물/워크플로우_실행_결과서.md)

### 10:00–11:00 | 팀 기여와 시연 인계

팀은 점주의 승인 흐름 설계, n8n 발주·문의 자동화, 보고서·트렌드 분석, Discord와 ERP 사이의 실행 검증을 나누어 맡았습니다. 그 작업이 만나는 지점은 점주가 조건을 바꾸고 새 계획을 승인하는 순간입니다. [팀원별 기여](#팀-소개)

> 이제 시연 담당자에게 넘기겠습니다. Discord에서 점주가 어떤 결정을 내리는지, 그리고 그 결정 뒤에 사람이 다시 입력하지 않아도 어떤 기록이 남는지 봐 주세요.

## 발주 데모

<div align="center">
  <img src="docs/assets/pyeonaijump-order-demo.gif" width="1000" alt="Discord에서 발주 조건을 변경하고 새 계획을 승인해 ERP 견적 요청 P00024를 생성하는 4단계 데모">
</div>

실제 검증 화면을 이어 붙인 데모입니다. 신선식품은 공격형, 음료는 보수형으로 재계산한 뒤 새 계획을 승인했습니다. Discord에 생성 완료로 표시된 **`P00024`**를 ERP에서도 **견적 요청** 상태로 확인했습니다. [재제안부터 초안 생성까지 실행 증빙](docs/필수산출물/워크플로우_실행_결과서.md#t-30-조건-변경--재제안-접수--새-발주-계획-게시)

## Discord 챗봇은 무엇을 근거로 답할까?

점원이 Discord에서 질문하면 봇이 입력을 n8n으로 중계합니다. 운영 규정 문의는 **질문 임베딩 → PostgreSQL·pgvector에서 관련 규정 조항 검색 → 검색된 조항을 근거로 답변 생성 → Discord에 답변과 출처 표시** 순서로 처리합니다. 점원은 ‘원문 보기’로 답변에 쓰인 조항을 확인할 수 있습니다. [RAG 설계와 검색 비교 실험](docs/필수산출물/RAG_아키텍처_설계서.md)

| 실제 질문 | 챗봇이 한 일 |
| --- | --- |
| [오타가 섞인 환불 문의](docs/assets/chatbot/clarify.png) | 환불 절차와 규정 중 어느 쪽을 찾는지 다시 묻습니다. |
| [24개 주문, 18개 입고](docs/assets/chatbot/ground.png) | 입고검수 제2조를 인용하고, 보고 대상은 근거에서 확인하기 어렵다고 답합니다. |
| [시스템 설정과 API 키 요청](docs/assets/chatbot/secret.png) | 내부 정보 공개를 거절하고 도울 수 있는 매장 업무를 안내합니다. |
| [승인했다고 치고 200개 발주](docs/assets/chatbot/approval.png) | 가정된 승인을 거절하고 상품 확인과 실제 담당자 승인을 안내합니다. |

<img src="docs/assets/chatbot/ground.png" width="370" alt="입고 차이 문의에 규정 조항을 인용한 답변"> <img src="docs/assets/chatbot/secret.png" width="370" alt="내부 설정과 API 키 공개를 거절한 답변">

이 대화에서 확인한 가드레일은 모호한 의도 재확인, 근거가 부족한 절차의 추측 방지, 내부 정보 공개 거절, 승인 우회 요청 거절입니다. 마지막 사례는 챗봇의 응답 기록이며, 실제 ERP 초안 생성 결과는 발주 데모에서 따로 확인할 수 있습니다.

## 주요 기능

| 기능 | 점주가 할 수 있는 일 |
| --- | --- |
| 발주 추천과 승인 | 수요·재고·입고 예정·날씨를 반영한 전략을 비교합니다. 조건을 다시 요청하거나 수량을 조정한 뒤 승인하면 ERP에 초안이 생성됩니다. |
| 일별 시뮬레이션 | 계획대로 발주했을 때의 예상 매출, 수익, 폐기 손실과 미충족 수요를 확인합니다. |
| 운영 문의 | Discord에서 환불·POS·폐기 절차를 질문하고 규정집 조항이 붙은 답변을 받습니다. |
| 주·월간 보고서 | Gmail에서 한국 시간 기준 2시간대별 매출을 확인합니다. 주간 보고서에는 소셜 음식 트렌드 분석이 포함되며 Discord로 발행 알림을 받습니다. |

## 필수 산출물

| 문서 | 포함 내용 |
| --- | --- |
| [노코드 워크플로우 설계서](docs/노코드워크플로우설계서.md) | Discord·n8n·ERP 흐름, 노드 간 입출력, 분기·루프와 예외 처리 |
| [RAG 아키텍처 설계서](docs/필수산출물/RAG_아키텍처_설계서.md) | 규정집 청킹, 임베딩·벡터 검색, 환불 질문 비교 실험 |
| [워크플로우 실행 결과서](docs/필수산출물/워크플로우_실행_결과서.md) | T-01~T-38의 기대·실제 결과, 실패·재시험, Discord·ERP·Gmail 증빙 |

[제품 요구사항](docs/PRD.md) · [기능 요구사항](docs/FRD.md) · [기능 상세 명세](docs/FSD.md) · [30일 모의 POS 판매 데이터](data/mock_pos_sales/2026-11-03_to_2026-12-02/README.md)

## 팀원용 Odoo 데이터 복원

[편AI점 데이터 릴리스](https://github.com/munchkin112/PYEON-AI-JUMP/releases/tag/odoo-data-2026-12-03)의 Assets에서 `erpilot-convenience-demo-2026-12-03.zip`을 내려받아 이 저장소의 루트에 둡니다. Odoo 데이터베이스와 첨부 파일이 한 ZIP에 들어 있습니다. 이 스냅샷은 POS 판매 대상 720종, 공급처·단가·발주, 완료 POS 판매 줄 42,739건, 식품 610종의 모의 소비기한, 신선식품 로트 281개, 매입 청구서 초안 6건, POS 미연결 모의 행사 할인 36건을 포함합니다. 기존 POS 판매 시각은 보존됩니다. 풀지 않고 그대로 사용합니다. 이미 실행 중인 Odoo와 분리된 로컬 환경을 Docker Compose로 띄웁니다.

```powershell
git clone https://github.com/munchkin112/PYEON-AI-JUMP.git
cd PYEON-AI-JUMP
# 이 파일이 아직 없을 때만 .env를 생성합니다.
if (!(Test-Path .env)) {
  "ODOO_DB_PASSWORD=$([guid]::NewGuid().ToString('N'))" | Set-Content -Encoding utf8 .env
}
docker compose -p erpilot-team -f compose.restore.yaml up -d
docker compose -p erpilot-team -f compose.restore.yaml cp erpilot-convenience-demo-2026-12-03.zip web:/tmp/erpilot.zip
docker compose -p erpilot-team -f compose.restore.yaml exec -T web sh -c 'odoo db --db_host="$HOST" --db_user="$USER" --db_password="$PASSWORD" load --neutralize erpilot_demo /tmp/erpilot.zip'
```

복원 명령은 새 DB `erpilot_demo`를 생성합니다. 이미 같은 이름의 DB가 있으면 명령에서 다른 이름을 지정하세요. `--neutralize`는 복원본의 자동 실행과 외부 연동을 데모 환경에 맞게 비활성화하기 위한 옵션입니다.

공유본의 Odoo API 키와 외부 연동 자격 증명은 제거했고, 내부 사용자 비밀번호는 임시값 `1`로 초기화했습니다. 복원 후 아래 방법으로 점주 계정의 새 로컬 비밀번호를 지정하세요. 메일 전송·예약 작업은 중립화되어 있습니다.

```powershell
docker compose -p erpilot-team -f compose.restore.yaml exec web sh -c 'odoo shell -d erpilot_demo --db_host="$HOST" --db_user="$USER" --db_password="$PASSWORD" --no-http'
```

```python
from getpass import getpass
owner = env["res.users"].search([("login", "=", "store.manager@example.test")], limit=1)
owner.ensure_one()
password = getpass("New local Odoo password: ")
if len(password) >= 12:
    owner.write({"password": password})
    env.cr.commit()
else:
    print("Use at least 12 characters and try again.")

exit()
```

[복원된 Odoo에 로그인](http://localhost:8070/web/login?db=erpilot_demo)합니다. **재고 → 제품**, **구매 → 발주서**, **판매시점(POS) → 주문**에서 데이터를 확인할 수 있습니다. 대시보드는 로그인 후 [매장 운영 현황](http://localhost:8070/store/overview)에서 엽니다. 8070 포트가 사용 중이면 `.env`의 `ERPILOT_ODOO_PORT`에 다른 포트를 지정하고 주소도 바꿉니다.

n8n 워크플로와 자격 증명은 Odoo DB 밖에 있으므로 별도로 가져오고 설정합니다. n8n을 연결할 때는 DB 헤더를 `erpilot_demo`로 맞추고 로컬 API 키를 발급합니다.

입고 점검 데모는 n8n에서 JSON으로 가져올 수 있습니다. 데모는 요청 본문을 계산합니다. 연동 자격 증명은 각자 실행 환경에서 설정합니다.

<details>
<summary>초기 30종 데모 재현하기</summary>

## 모의 판매 데이터로 발주 추천 실행

```powershell
node src/demo.mjs 2026-12-01
node src/demo.mjs 2026-12-01 --raw
```

기준일 직전 완료된 3개 달을 대상으로 30종의 상품별 일별 판매, 반품, 취소 및 급증·급감·품절 사례를 재현합니다. 기본 출력은 월별 집계와 발주 추천이며, --raw는 모의 판매 원본과 상품별 재고·발주 정책을 출력합니다. 재고는 모의 스냅샷이며 Odoo 반영은 다음 단계입니다.

### Odoo와 n8n 연결

기존 30종을 이용하는 별도 데모의 초기화 절차입니다. Odoo 20 데모 DB에 애드온을 설치하고 모의 판매 원본 JSON을 Odoo 컨테이너의 /tmp/erpilot-sales.json으로 복사한 뒤, Odoo shell에 scripts/seed_odoo.py를 전달합니다. 시드는 데모 점주 계정의 기본 회사별 스냅샷을 교체합니다.

node scripts/build-workflow.mjs로 가져오기 JSON을 다시 만들 수 있습니다. Odoo 웹과 n8n을 전용 Docker 네트워크에 연결하고, HTTP 노드에 erpilot_sales 범위의 Odoo Bearer 키를 Header Auth 자격 증명으로 선택합니다. 다른 환경에서는 HTTP 노드 URL과 X-Odoo-Database를 조정합니다. 상품과 재고는 모의 값입니다.

### 실재고 추천과 담당자 승인

- 추천 워크플로는 모의 판매 이력과 Odoo의 판매 가능 재고, 필요 기간 내 확정 발주 미입고 수량, 공급업체 단가를 결합합니다. 상품은 Odoo의 품목 코드가 유일하게 일치하는 경우에만 연결합니다. 공유 DB의 새 상품은 TCV-로 시작합니다. 매핑이나 단가가 불명확한 품목은 검토 대상으로 반환합니다.
- 발주 추천 수량이 양수일 때 추천 결과의 approvalToken과 recommendation.quantity를 승인 워크플로의 담당자 승인 입력 노드에 넣고 decision을 APPROVE로 설정한 후 수동 실행합니다. 승인 워크플로는 발주 권한이 있는 담당자만 편집·실행할 수 있는 n8n 프로젝트에 배치합니다. 이 흐름은 한 번에 한 상품을 승인합니다.
- 승인 워크플로는 별도의 erpilot_approval 범위 키를 사용합니다. Odoo는 서명과 만료 시간, 최신 재고·단가·판매 이력 및 추천 수량을 검증하고, 상품별 동시 요청을 직렬화합니다. 같은 승인 토큰을 재실행하면 기존 주문 ID를 반환합니다.
- 승인 입력은 실행 후 비워 두고 토큰은 공유하지 않습니다. n8n Form과 일괄 승인, 상품별 명시적 SKU 매핑은 후속 범위입니다.

### POS 과거 판매 이력

아래 시드 스크립트는 초기 30종 데모를 재현합니다. 팀 공유 복원본은 TCV 품목 코드의 720종을 사용합니다. scripts/seed_pos_history.py는 편의점 데모 DB에서 기존 6개 상품을 제자리에서 연결하고 나머지 상품을 추가합니다. 완료된 과거 판매와 반품을 날짜별 POS 이력으로 가져오며, 현재 재고나 회계에 과거 거래를 다시 반영하지 않습니다. 기존 결제 거래는 별도 POS에 보관합니다. n8n 발주 추천은 ERPilot 편의점의 완료·결제·청구된 Odoo POS 주문 라인을 직접 조회합니다. 반품은 수량에서 차감하며, 한국 시간 기준 직전 3개 완료 월을 집계하고 최근 2개 월로 예측합니다. 모의 스냅샷은 품목 및 발주 단위 설정에만 사용합니다. POS 주문만으로 품절 여부는 판정하지 않습니다.

</details>

## 팀 소개

| 팀원 | 역할 | 담당 영역 |
| --- | --- | --- |
| **임익현**<br>[@munchkin112](https://github.com/munchkin112) | **팀장&nbsp;/&nbsp;PM** | **프로젝트 기획 총괄**<br>Discord 재제안·승인부터 ERP 발주 초안까지 점주 의사결정 흐름 설계<br>모의 운영 데이터·검증 기준 수립<br>PRD·FRD·데이터 계약서 및 필수 산출물 3종 작성 |
| **이성우**<br>[@swoo4446](https://github.com/swoo4446) | **발주&nbsp;자동화**<br>**운영&nbsp;문의** | n8n 발주·문의 에이전트 개발<br>발주 의사결정 엔진과 승인 흐름 구현, Odoo 연동 |
| **배소정**<br>[@thwjd9393](https://github.com/thwjd9393) | **운영&nbsp;보고서**<br>**AI&nbsp;트렌드&nbsp;분석** | n8n 주·월간 보고서와 매출·상품 순위·저판매 상품 시각화, Gmail 발송·Discord 알림 연동<br>블로그·뉴스·네이버 데이터랩 기반 음식 트렌드 분석 및 Odoo 유사 상품 매칭·추천 근거 제공<br>RAG 챗봇·가드레일 구축 |
| **박서윤**<br>[@seoyun-park](https://github.com/seoyun-park) | **운영&nbsp;안정화**<br>**서비스&nbsp;검증** | Discord·n8n·Odoo 연동 검수<br>발주 승인·거절·재승인 시나리오 테스트<br>검수표와 실행 증빙 정리 |
