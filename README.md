# 편AI점 | 점주의 발주를 돕는 편의점 운영 자동화

<img src="docs/assets/pyeonaijump-sign.gif" width="600" alt="편AI점 간판">

**20분 발표** · 프로젝트 소개 11분 → 기능 시연 9분  
[프로젝트 소개·설치 안내](https://github.com/munchkin112/PYEON-AI-JUMP/blob/main/README.md) · [매장 프로필과 제품 기획](docs/PRD.md) · [실행 결과서](docs/필수산출물/워크플로우_실행_결과서.md)

## 01. 프로젝트 소개

> **어제 점심에 참치마요 삼각김밥이 일찍 다 팔렸습니다. 점주라면 오늘 몇 개를 발주하시겠습니까?**

어제보다 더 주문하려는 순간, 두 가지가 걸립니다. 지금 냉장고에 몇 개가 남았을까요? 오늘 오후에 이미 몇 개가 들어오기로 했을까요?

**편AI점**은 점주가 매일 내리는 이 결정에서 출발했습니다. 판매 이력과 현재 재고, 입고 예정량을 모아 발주안을 추천하고, 점주가 Discord에서 검토·승인하면 ERP에 발주 초안을 남깁니다.

## 팀 소개 | Shelfie

**Shelfie**는 진열대를 뜻하는 *Shelf*와 자신의 모습을 담는 *Selfie*를 합친 이름입니다. 점주가 자기 매장을 스스로 들여다보고, 진열대에 무엇을 얼마나 채울지 결정하도록 돕겠다는 뜻을 담았습니다.

| 팀원 | 역할 | 담당 영역 |
| :---: | --- | --- |
| <a href="https://github.com/munchkin112?tab=repositories"><strong>임익현</strong><br><img src="https://github.com/munchkin112.png?size=160" width="80" height="80" alt="임익현 GitHub 프로필 사진"></a> | **팀장&nbsp;/&nbsp;PM** | **프로젝트 기획 총괄**<br>Discord 재제안·승인부터 ERP 발주 초안까지 점주 의사결정 흐름 설계<br>모의 운영 데이터·검증 기준 수립<br>PRD·FRD·데이터 계약서 및 필수 산출물 3종 작성 |
| <a href="https://github.com/swoo4446?tab=repositories"><strong>이성우</strong><br><img src="https://github.com/swoo4446.png?size=160" width="80" height="80" alt="이성우 GitHub 프로필 사진"></a> | **발주&nbsp;자동화**<br>**운영&nbsp;문의** | n8n 발주·문의 에이전트 개발<br>발주 의사결정 엔진과 승인 흐름 구현, Odoo 연동 |
| <a href="https://github.com/thwjd9393?tab=repositories"><strong>배소정</strong><br><img src="https://github.com/thwjd9393.png?size=160" width="80" height="80" alt="배소정 GitHub 프로필 사진"></a> | **운영&nbsp;보고서**<br>**AI&nbsp;트렌드&nbsp;분석** | n8n 주·월간 보고서와 매출·상품 순위·저판매 상품 시각화, Gmail 발송·Discord 알림 연동<br>블로그·뉴스·네이버 데이터랩 기반 음식 트렌드 분석 및 Odoo 유사 상품 매칭·추천 근거 제공<br>RAG 챗봇·가드레일 구축 |
| <a href="https://github.com/seoyun-park?tab=repositories"><strong>박서윤</strong><br><img src="https://github.com/seoyun-park.png?size=160" width="80" height="80" alt="박서윤 GitHub 프로필 사진"></a> | **운영&nbsp;안정화**<br>**서비스&nbsp;검증** | Discord·n8n·Odoo 연동 검수<br>발주 승인·거절·재승인 시나리오 테스트<br>검수표와 실행 증빙 정리 |

임익현이 설계 배경과 점주의 이용 흐름을 소개한 뒤, 팀원이 실제 화면에서 발주 과정을 시연합니다.

## 02. 왜 오픈소스 ERP와 Discord인가

**자동화의 목적은 점주가 판단에 쓸 시간을 돌려주는 것.**

- **Odoo ERP**에서 기존 POS·재고·구매 기능을 활용하고, 같은 상품 코드로 판매부터 구매 초안까지 추적합니다.
- **Discord**에서 점주가 매장 안팎에서 추천 근거를 읽고 조건을 바꾸거나 승인합니다.
- **n8n**이 자료 조회, 수량 계산, 승인 확인과 ERP 기록을 연결합니다.

### 기술 스택

![편AI점 기술 스택: ERP, 자동화, 채널, AI, 데이터, 인프라](docs/assets/pyeonaijump-tech-stack.svg)

## 03. 우리가 가정한 점포

**서울 동작구 보라매로 87 · 1~2층 합계 약 30평 · 24시간 단일 점포 · POS 상품 720종**

점주는 교대 직원과 매장을 운영하며 발주를 직접 승인합니다. 모의 POS의 11월 3~30일 집계에서는 **12~14시** 매출이 가장 높고 **18~20시**가 뒤를 이었습니다. 점주의 고민은 점심 품절과 영업 후 남는 신선식품을 함께 줄이는 것입니다.

## 04. 발주 흐름

```mermaid
flowchart TD
    A["정기 점검 또는 Discord 발주점검"] --> B["판매 이력 · 현재 재고 · 확정 입고 조회"]
    B --> C["전략별 수량과 금액 계산"]
    C --> D{"점주의 Discord 검토"}
    D -->|조건 변경| C
    D -->|거절| E["계획 종료"]
    D -->|승인| F{"최신 재고와 단가 재검증"}
    F -->|변경 감지| D
    F -->|통과| G["Odoo 공급업체별 견적 요청 초안"]
```

AI가 추천 이유를 설명하고, 점주가 매입비와 예상 폐기를 비교해 선택합니다. 공급업체에 보낼 발주의 최종 확정은 ERP에서 담당자가 합니다.

## 05. 점주의 하루, 한 주, 한 달

| 언제 | 무엇을 확인하나 |
| --- | --- |
| 발주 전 | Discord 추천 카드에서 보수·균형·공격 전략과 일별 예상 결과 비교 |
| 근무 중 | Discord 챗봇에 환불·입고 절차를 물어 규정 조항 확인, 판매·재고·발주 현황 조회 |
| 주간 | Gmail에서 일별 매출·상품별 피크 시간·소셜 음식 트렌드 확인 |
| 월간 | Gmail에서 주차별 매출·카테고리 비중·저판매 상품 확인. 보고서 발행 알림은 Discord로 수신 |

<img src="docs/필수산출물/assets/execution-periodic-t38-sales-hours.png" width="560" alt="모의 POS 판매 시각을 반영한 2시간 단위 매출 그래프">
