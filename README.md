# 편AI점 | 점주의 발주를 돕는 편의점 운영 자동화

<img src="docs/assets/pyeonaijump-sign.gif" width="600" alt="편AI점 간판">

**20분 발표** · 프로젝트 소개 11분 → 기능 시연 9분  
[프로젝트 소개·설치 안내](https://github.com/munchkin112/PYEON-AI-JUMP/blob/main/README.md) · [매장 프로필과 제품 기획](docs/PRD.md) · [실행 결과서](docs/필수산출물/워크플로우_실행_결과서.md)

## 01. 팀과 프로젝트

점주가 Discord에서 발주 계획을 검토하고 승인하면, ERP에 공급업체별 견적 요청 초안이 남습니다.

| 팀원 | 담당 |
| --- | --- |
| 임익현 · 팀장/PM | 프로젝트 기획, 점주 의사결정 흐름, 모의 데이터·검증 기준과 산출물 |
| 이성우 | n8n 발주·문의 에이전트, 발주 계산과 승인, ERP 연동 |
| 배소정 | 주·월간 보고서, AI 트렌드 분석, RAG 챗봇·가드레일 |
| 박서윤 | Discord·n8n·Odoo 연동 검수, 승인 시나리오와 증빙 |

## 02. 왜 오픈소스 ERP와 Discord인가

**자동화의 목적은 점주가 판단에 쓸 시간을 돌려주는 것.**

- **Odoo ERP**에서 기존 POS·재고·구매 기능을 활용하고, 같은 상품 코드로 판매부터 구매 초안까지 추적합니다.
- **Discord**에서 점주가 매장 안팎에서 추천 근거를 읽고 조건을 바꾸거나 승인합니다.
- **n8n**이 자료 조회, 수량 계산, 승인 확인과 ERP 기록을 연결합니다.

## 03. 우리가 가정한 점포

**서울 동작구 보라매로 87 · 1~2층 합계 약 30평 · 24시간 단일 점포 · POS 상품 720종**

점주는 교대 직원과 매장을 운영하며 발주를 직접 승인합니다. 모의 POS의 11월 3~30일 집계에서는 **12~14시** 매출이 가장 높고 **18~20시**가 뒤를 이었습니다. 점주의 고민은 점심 품절과 영업 후 남는 신선식품을 함께 줄이는 것입니다.

## 04. 발주 한 건이 움직이는 흐름

**① 판매·재고·확정 입고 조회 → ② 규칙으로 전략별 수량·금액 계산 → ③ Discord에서 근거 검토·재제안·승인 → ④ 최신 값 재검증 → ⑤ ERP 초안 생성**

AI가 추천 이유를 설명하고, 점주가 매입비와 예상 폐기를 비교해 선택합니다. 공급업체에 보낼 발주의 최종 확정은 ERP에서 담당자가 합니다.

## 05. 점주의 하루, 한 주, 한 달

| 언제 | 무엇을 확인하나 |
| --- | --- |
| 발주 전 | Discord 추천 카드에서 보수·균형·공격 전략과 일별 예상 결과 비교 |
| 근무 중 | Discord 챗봇에 환불·입고 절차를 물어 규정 조항 확인, 판매·재고·발주 현황 조회 |
| 주간 | Gmail에서 일별 매출·상품별 피크 시간·소셜 음식 트렌드 확인 |
| 월간 | Gmail에서 주차별 매출·카테고리 비중·저판매 상품 확인. 보고서 발행 알림은 Discord로 수신 |

<img src="docs/필수산출물/assets/execution-periodic-t38-sales-hours.png" width="560" alt="모의 POS 판매 시각을 반영한 2시간 단위 매출 그래프">

## 06. 검증 결과와 시연 관전 포인트

- **팀 시연** · Discord 승인 결과와 ERP 견적 요청에서 같은 번호 **P00024**를 확인했습니다.
- **로컬 검증** · 같은 승인을 두 번 보냈을 때 초안 건수 **0 → 1 → 1**. 주·월간 매출 그래프는 각각 **12개 시간 구간**을 원본과 대조했습니다.
- **이어서 볼 장면** · 점주가 조건을 바꿨을 때 계획이 어떻게 달라지는지, 승인 후 ERP에 어떤 기록이 남는지 확인합니다.

<details>
<summary>시연 GIF와 기능별 검증 화면</summary>

![조건 변경부터 ERP 초안 확인까지](docs/assets/pyeonaijump-order-demo.gif)

[조건 변경 입력](docs/필수산출물/assets/execution-replan-modal.png) · [일별 시뮬레이션](docs/필수산출물/assets/execution-daily-simulation.png) · [승인 응답](docs/필수산출물/assets/execution-approval-discord.png) · [ERP 초안 상세](docs/필수산출물/assets/execution-approval-erp-detail.png) · [모의 폐기 반복](docs/필수산출물/assets/execution-waste-mock-flow.jpg)

[규정 근거 답변](docs/assets/chatbot/ground.png) · [환불 질문 재확인](docs/assets/chatbot/clarify.png) · [설정 정보 보호](docs/assets/chatbot/secret.png) · [승인 없는 발주 요청 차단](docs/assets/chatbot/approval.png)

</details>
