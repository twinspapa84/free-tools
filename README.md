# 퇴근 후 뭐든 만들어 봅니다 — 무료 툴 모음집

직장 다니면서 퇴근 후에 직접 만들어 본 것들을 모아 둡니다. 전부 무료로 쓰셔도 됩니다.
설치할 프로그램 없이 엑셀이나 브라우저만 있으면 바로 돌아가는 것들 위주입니다.

## 들어 있는 것

### 1. SKU 재고관리 (웹)
- 바로 쓰기: https://twinspapa84.github.io/free-tools/sku-stock/
- 소스: [sku-stock/index.html](https://github.com/twinspapa84/free-tools/blob/gh-pages/sku-stock/index.html)

SKU 50~100개 파는 1인 셀러용입니다. 설치할 것도 회원가입도 없이 폰 브라우저에서 열면 바로 쓰입니다.
상품(SKU·상품명/옵션·공급처·현재고·안전재고)을 등록하고, 카드마다 `-1` `+1` `+입고` `출고` 버튼으로 움직임만 적으면 현재고와 이력이 자동으로 맞춰집니다.
안전재고보다 적어진 품목은 위에 따로 뜨고, 발주할 것만 공급처별로 묶어 복사해 카톡에 붙여넣을 수 있습니다.
기록은 서버로 가지 않고 쓰는 사람 브라우저에만 저장되고, 엑셀(CSV)로 내보내기·불러오기가 됩니다.

### 2. 세차장 CRM 현황표 (Excel)
- 내려받기: [carwash-crm-v1.0.xlsx](https://github.com/twinspapa84/free-tools/releases/latest/download/carwash-crm-v1.0.xlsx) (또는 [Releases](../../releases/latest) 페이지)
- 미리보기: [preview.png](carwash-crm/preview.png)
- 사용법: [carwash-crm/README.md](carwash-crm/README.md)

차량번호만 입력하면 최초 세차일, 1년 만료일, 1년 누적 세차 횟수, 다음 방문 회차, 6회차 50% 할인 대상이 자동으로 계산됩니다.
세차가 끝나면 시트에 한 줄만 추가하면 됩니다.

## 쓰실 때

- 실제 개인정보는 들어 있지 않습니다. 들어 있는 차량번호는 전부 예시용 가상 번호입니다.
- 회사나 매장 이름을 바꿔서 쓰셔도 되고, 주변에 다시 나눠 주셔도 됩니다.
- 고쳐서 쓰다가 막히는 부분이 있으면 Issues에 남겨 주세요. 시간 되는 대로 봅니다.

## 앞으로

퇴근 후에 만든 툴이 생길 때마다 이 저장소에 하나씩 올릴 예정입니다.
