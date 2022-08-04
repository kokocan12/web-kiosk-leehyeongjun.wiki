### CATEGORY_TB
카테고리 테이블, 음료의 종류에 해당

### FOOD_TB
음료에 해당

### TEMPERATURE_OPTION_TB, SIZE_OPTION_TB
음료의 옵션에 해당, 옵션은 nullable하며 null인 경우 해당 음료에서 선택할 수 없는 옵션.

### ORDER_HISTORY_TB
여러 가지 음료를 선택 후 주문 시 ROW가 생성되는 테이블.

### ORDER_ITEM_TB
주문한 음료 한 종류에 해당하는 테이블, ORDER_HISTORY_TB와 다대일 관계.

### ERD
<img width="952" alt="스크린샷 2022-08-04 오후 10 14 57" src="https://user-images.githubusercontent.com/49009864/182857127-04181078-5eb6-47e2-945b-5c3f70869046.png">

