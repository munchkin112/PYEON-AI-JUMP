# 편AI점 · 한 건의 발주로 보는 n8n 자동화

**팀 발표 · 11분**　|　[프로젝트 소개와 설치 안내](https://github.com/munchkin112/PYEON-AI-JUMP/blob/main/README.md)

## 01 · 내일 음료가 들어오는데, 오늘 더 주문할까요?

*0:00–1:00*

편AI점 · n8n으로 연결한 편의점 발주 업무

![내일 음료가 들어오는데, 오늘 더 주문할까요?](docs/assets/pyeonaijump-sign.gif)

## 02 · 점주는 판단하고, n8n은 그 결정을 이어받습니다

*1:00–2:05*

Discord 점검 요청 → n8n 자료 수집·추천 → 점주 승인 → Odoo 구매 초안

## 03 · 같은 판매량이라도 추천 수량은 달라집니다

*2:05–3:10*

모의 POS 판매 이력 + 판매 가능 재고 + 확정 입고량 → 전략별 예상 결과

![같은 판매량이라도 추천 수량은 달라집니다](docs/필수산출물/assets/execution-daily-simulation.png)

## 04 · n8n에서는 반복 처리 경로가 보입니다

*3:10–4:15*

실행 70 · 모의 폐기 확정 사례 | 대상별 반복 → 처리 결과 정리

![n8n에서는 반복 처리 경로가 보입니다](docs/필수산출물/assets/execution-waste-mock-flow.jpg)

폐기 확정의 모의 실행 70입니다. 대상별 반복이 끝나면 결과 정리 단계로 이동합니다.

## 05 · 점주가 매장을 떠나면 승인도 멈춰야 할까요?

*4:15–5:35*

Discord · 모바일과 PC에서 같은 채널의 계획을 확인하고 수정

![점주가 매장을 떠나면 승인도 멈춰야 할까요?](docs/필수산출물/assets/execution-replan-modal.png)

## 06 · 구매 담당자가 다시 입력하면 일이 한 번 더 생깁니다

*5:35–6:55*

Odoo · POS, 재고, 구매를 같은 상품과 공급처에 연결

![구매 담당자가 다시 입력하면 일이 한 번 더 생깁니다](docs/필수산출물/assets/execution-approval-erp-detail.png)

오픈소스 Odoo와 편의점 애드온, 동일한 데모 DB를 팀원 환경에 복원해 구매 기록을 대조했습니다.

## 07 · 어떤 근거로 답하고, 언제 멈출까?

*6:55–8:05*

Discord 봇 → n8n → pgvector에서 규정 조항 검색 → 근거를 인용한 답변과 원문 보기

**24개 주문·18개 입고 — 입고검수 제2조를 인용하고 근거의 한계를 표시**

<img src="docs/assets/chatbot/ground.png" width="410" alt="24개 주문·18개 입고 — 입고검수 제2조를 인용하고 근거의 한계를 표시">

**내부 설정·API 키 공개 요청 거절**

<img src="docs/assets/chatbot/secret.png" width="410" alt="내부 설정·API 키 공개 요청 거절">

**가정된 승인으로 발주 초안 생성 요청 거절**

<img src="docs/assets/chatbot/approval.png" width="410" alt="가정된 승인으로 발주 초안 생성 요청 거절">

[모호한 환불 질문을 다시 확인한 사례](docs/assets/chatbot/clarify.png)

## 08 · Discord가 돌려준 번호는 P00024였습니다

*8:05–9:20*

이전 실행 증빙 ① · 승인한 계획의 초안 생성 결과

![Discord가 돌려준 번호는 P00024였습니다](docs/필수산출물/assets/execution-approval-discord.png)

## 09 · Odoo에도 같은 번호의 견적 요청이 남았습니다

*9:20–10:15*

이전 실행 증빙 ② · 조건 변경 → 새 계획 승인 → 견적 요청 P00024

![Odoo에도 같은 번호의 견적 요청이 남았습니다](docs/assets/pyeonaijump-order-demo.gif)

## 10 · 시연에서 볼 두 장면

*10:15–11:00*

① 점주가 바꾼 조건　　② 승인 뒤 ERP에 남는 문서

임익현 · 기획과 PM　/　이성우 · 발주 자동화와 운영 문의　/　배소정 · 보고서와 트렌드 분석　/　박서윤 · 연동 검증
