# SQL

> 문제 10개 · 🟢 Lv.1 2 · 🟡 Lv.2 4 · 🔴 Lv.3 4

[← 목차로](../README.md)

---

### 112. VIP 고객 계좌 잔액 조회  🟢 `Lv.1` `SELECT` `WHERE` `ORDER BY` `필터링`

**문제**

은행 고객 계좌 테이블 ACCOUNT가 있다. 컬럼은 ACCOUNT_ID(계좌번호), CUSTOMER_NAME(고객명), BALANCE(잔액, 원), ACCOUNT_TYPE(계좌유형: 'CHECKING' 또는 'SAVINGS')이다. 잔액(BALANCE)이 1,000,000원 이상인 계좌만 조회하되, 잔액이 큰 순서대로 정렬하라. 잔액이 같으면 ACCOUNT_ID 오름차순으로 정렬한다. ACCOUNT_ID, CUSTOMER_NAME, BALANCE 세 컬럼을 출력하라.

**제약**

1 <= 행 수 <= 100,000
BALANCE는 0 이상 10,000,000,000 이하 정수
ACCOUNT_ID는 고유한 정수

**예시**

- 입력: `ACCOUNT 테이블:
ACCOUNT_ID | CUSTOMER_NAME | BALANCE | ACCOUNT_TYPE
101 | 김철수 | 2000000 | SAVINGS
102 | 이영희 | 500000 | CHECKING
103 | 박민수 | 2000000 | SAVINGS
104 | 최지우 | 1000000 | CHECKING` → 출력: `ACCOUNT_ID | CUSTOMER_NAME | BALANCE
101 | 김철수 | 2000000
103 | 박민수 | 2000000
104 | 최지우 | 1000000` — 102는 잔액 50만원으로 100만원 미만이라 제외. 101·103은 잔액이 같으므로 ACCOUNT_ID 오름차순으로 101이 먼저 온다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 이 문제는 가장 기본적인 '필터 → 정렬 → 컬럼 선택' 3단계 패턴이다.

1단계 (필터): WHERE 절로 BALANCE >= 1000000 조건을 건다. WHERE는 GROUP BY나 집계 없이 개별 행을 거르는 가장 단순한 도구다.

2단계 (정렬): 출력 순서가 '잔액 내림차순, 동점이면 계좌번호 오름차순'이므로 ORDER BY BALANCE DESC, ACCOUNT_ID ASC 처럼 정렬 키를 콤마로 나열한다. 앞쪽 키가 1순위, 뒤쪽 키가 2순위(타이브레이커)다.

3단계 (선택): SELECT에 요구된 3개 컬럼만 적는다. SELECT * 로 모든 컬럼을 뽑으면 채점 기준 컬럼과 어긋날 수 있으니 명시한다.

정렬 안정성을 위해 동점 처리(타이브레이커)를 명시적으로 넣는 것이 중요하다.

```sql
SELECT ACCOUNT_ID, CUSTOMER_NAME, BALANCE
FROM ACCOUNT
WHERE BALANCE >= 1000000
ORDER BY BALANCE DESC, ACCOUNT_ID ASC;
```

- ⏱️ 시간 `- (BALANCE에 인덱스가 있으면 범위 스캔, 없으면 풀 스캔 후 정렬)` · 💾 공간 `-`
- ⚠️ **함정** 동점(잔액이 같은 행)일 때 ORDER BY를 BALANCE 하나만 주면 ACCOUNT_ID 순서가 보장되지 않아 채점에서 틀린다. 2차 정렬 키를 반드시 명시해야 한다. 또 '이상(>=)'을 '초과(>)'로 잘못 써서 정확히 100만원인 행을 누락하는 실수도 잦다.

</details>

---

### 113. 계좌 유형별 평균 잔액  🟢 `Lv.1` `GROUP BY` `집계함수` `AVG` `ROUND`

**문제**

계좌 테이블 ACCOUNT(ACCOUNT_ID, CUSTOMER_NAME, BALANCE, ACCOUNT_TYPE)에서 계좌 유형(ACCOUNT_TYPE)별로 계좌 수(ACCOUNT_COUNT)와 평균 잔액(AVG_BALANCE)을 구하라. 평균 잔액은 소수점 첫째 자리에서 반올림하여 정수로 출력한다. 결과는 ACCOUNT_TYPE 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 100,000
BALANCE는 0 이상 10,000,000,000 이하 정수
ACCOUNT_TYPE은 문자열

**예시**

- 입력: `ACCOUNT 테이블:
ACCOUNT_ID | CUSTOMER_NAME | BALANCE | ACCOUNT_TYPE
1 | 김철수 | 100000 | CHECKING
2 | 이영희 | 300000 | CHECKING
3 | 박민수 | 500000 | SAVINGS
4 | 최지우 | 700000 | SAVINGS` → 출력: `ACCOUNT_TYPE | ACCOUNT_COUNT | AVG_BALANCE
CHECKING | 2 | 200000
SAVINGS | 2 | 600000` — CHECKING은 (100000+300000)/2=200000, SAVINGS는 (500000+700000)/2=600000. ACCOUNT_TYPE 알파벳 순으로 C가 S보다 먼저 온다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '유형별'이라는 표현이 나오면 GROUP BY가 정답 신호다. 같은 ACCOUNT_TYPE 값을 가진 행들을 한 그룹으로 묶고, 각 그룹마다 집계값을 한 줄로 계산한다.

1단계 (그룹 키 결정): '계좌 유형별'이므로 GROUP BY ACCOUNT_TYPE.

2단계 (집계 함수 선택): 그룹별 행 개수는 COUNT(*), 평균은 AVG(BALANCE)를 쓴다. SELECT 절에는 그룹 키(ACCOUNT_TYPE)와 집계 함수만 올 수 있다. 그룹 키가 아닌 일반 컬럼(예: CUSTOMER_NAME)을 SELECT에 넣으면 표준 SQL에서 오류다.

3단계 (반올림): AVG는 소수가 나오므로 ROUND(AVG(BALANCE), 0)로 소수점 첫째 자리에서 반올림한다.

4단계 (정렬): ORDER BY ACCOUNT_TYPE으로 마무리한다.

GROUP BY를 쓰면 '그룹당 한 행'이 출력된다는 점을 항상 기억하라.

```sql
SELECT
    ACCOUNT_TYPE,
    COUNT(*) AS ACCOUNT_COUNT,
    ROUND(AVG(BALANCE), 0) AS AVG_BALANCE
FROM ACCOUNT
GROUP BY ACCOUNT_TYPE
ORDER BY ACCOUNT_TYPE;
```

- ⏱️ 시간 `- (ACCOUNT_TYPE 인덱스가 있으면 그룹 집계 가속)` · 💾 공간 `-`
- ⚠️ **함정** AVG(BALANCE)는 정수 컬럼이라도 소수를 반환하므로 ROUND를 빼면 200000.0000 같은 형태로 나와 정수 출력 요구와 어긋난다. 또 GROUP BY 키가 아닌 컬럼을 SELECT에 넣는 실수가 흔하다(MySQL only_full_group_by 모드에서 에러).

</details>

---

### 114. 고액 결제가 한 번이라도 있는 카드 회원  🟡 `Lv.2` `GROUP BY` `HAVING` `MAX` `집계조건`

**문제**

카드 승인 내역 테이블 CARD_TXN(TXN_ID 승인번호, CARD_ID 카드번호, AMOUNT 승인금액, TXN_DATE 승인일자)이 있다. 한 건이라도 1,000,000원 이상 결제한 적이 있는 카드(CARD_ID)에 대해, 해당 카드의 총 결제 건수(TXN_COUNT)와 총 결제 금액(TOTAL_AMOUNT)을 구하라. 결과는 총 결제 금액 내림차순, 동점이면 CARD_ID 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 500,000
AMOUNT는 1 이상 50,000,000 이하 정수
CARD_ID는 정수, TXN_DATE는 DATE 타입

**예시**

- 입력: `CARD_TXN 테이블:
TXN_ID | CARD_ID | AMOUNT | TXN_DATE
1 | 10 | 1200000 | 2026-01-05
2 | 10 | 30000 | 2026-01-06
3 | 20 | 50000 | 2026-01-05
4 | 20 | 40000 | 2026-01-07
5 | 30 | 2000000 | 2026-02-01` → 출력: `CARD_ID | TXN_COUNT | TOTAL_AMOUNT
30 | 1 | 2000000
10 | 2 | 1230000` — 카드 10은 120만원 건이 있어 포함(2건 합 123만원), 카드 30은 200만원 건이 있어 포함. 카드 20은 최고 결제가 5만원이라 100만원 기준 미달로 제외. 금액 내림차순이라 30(200만)이 10(123만)보다 먼저.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '한 건이라도 X 이상'이라는 조건은 '그룹 내 최댓값이 X 이상'과 같다. 그래서 그룹 집계 후 그 집계값을 조건으로 거는 HAVING이 핵심이다.

1단계 (그룹화): 카드별 통계이므로 GROUP BY CARD_ID.

2단계 (WHERE vs HAVING 구분): 여기서 가장 헷갈리는 부분이다. WHERE는 '그룹을 만들기 전, 개별 행'에 적용된다. HAVING은 '그룹을 만든 후, 그룹 단위 집계값'에 적용된다. '한 건이라도 100만 이상'은 그룹 단위로 MAX(AMOUNT) >= 1000000 이라고 표현해야 하므로 HAVING을 쓴다.

주의: WHERE AMOUNT >= 1000000 로 쓰면 100만 미만 결제 행들이 그룹 만들기 전에 사라져서 TXN_COUNT와 TOTAL_AMOUNT가 100만 이상 건만 합산되어 틀린 답(카드 10이 1건/120만으로 나옴)이 된다.

3단계 (집계): COUNT(*)와 SUM(AMOUNT)로 건수·합계를 구하고, HAVING MAX(AMOUNT) >= 1000000 으로 자격 조건을 건다.

4단계 (정렬): TOTAL_AMOUNT DESC, CARD_ID ASC.

```sql
SELECT
    CARD_ID,
    COUNT(*) AS TXN_COUNT,
    SUM(AMOUNT) AS TOTAL_AMOUNT
FROM CARD_TXN
GROUP BY CARD_ID
HAVING MAX(AMOUNT) >= 1000000
ORDER BY TOTAL_AMOUNT DESC, CARD_ID ASC;
```

- ⏱️ 시간 `- (CARD_ID 인덱스로 그룹 집계 가속 가능)` · 💾 공간 `-`
- ⚠️ **함정** WHERE AMOUNT >= 1000000 으로 거르면 안 된다. 그러면 100만 미만 결제까지 합쳐야 할 TXN_COUNT/TOTAL_AMOUNT가 잘못 계산된다. '자격 조건'은 HAVING MAX(...)로, '합산 대상'은 전체 행으로 분리해야 한다.

</details>

---

### 115. 고객별 거래 내역 조인  🟡 `Lv.2` `JOIN` `INNER JOIN` `GROUP BY` `SUM`

**문제**

고객 테이블 CUSTOMER(CUSTOMER_ID 고객번호, CUSTOMER_NAME 고객명, GRADE 등급)와 송금 거래 테이블 TRANSFER(TRANSFER_ID 거래번호, CUSTOMER_ID 고객번호, AMOUNT 송금액)가 있다. 송금 거래가 1건 이상 있는 고객에 대해 고객명(CUSTOMER_NAME), 등급(GRADE), 총 송금 건수(TRANSFER_COUNT), 총 송금액(TOTAL_AMOUNT)을 구하라. 결과는 총 송금액 내림차순, 동점이면 CUSTOMER_ID 오름차순으로 정렬하라. 송금 거래가 한 건도 없는 고객은 결과에 포함하지 않는다.

**제약**

1 <= CUSTOMER 행 수 <= 100,000
0 <= TRANSFER 행 수 <= 1,000,000
AMOUNT는 1 이상 100,000,000 이하 정수
CUSTOMER_ID는 두 테이블의 연결 키

**예시**

- 입력: `CUSTOMER 테이블:
CUSTOMER_ID | CUSTOMER_NAME | GRADE
1 | 김철수 | VIP
2 | 이영희 | NORMAL
3 | 박민수 | NORMAL

TRANSFER 테이블:
TRANSFER_ID | CUSTOMER_ID | AMOUNT
100 | 1 | 500000
101 | 1 | 300000
102 | 2 | 200000` → 출력: `CUSTOMER_NAME | GRADE | TRANSFER_COUNT | TOTAL_AMOUNT
김철수 | VIP | 2 | 800000
이영희 | NORMAL | 1 | 200000` — 김철수는 2건 합 80만원, 이영희는 1건 20만원. 박민수는 송금 거래가 없어 INNER JOIN 결과에서 빠진다. 금액 내림차순이라 김철수가 먼저.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 두 테이블의 정보를 합쳐야 하고(고객 정보 + 거래 정보), '거래가 있는 고객만'이라는 조건이 있으므로 INNER JOIN이 적합하다.

1단계 (JOIN 종류 선택): '거래가 1건 이상 있는 고객만'이므로 양쪽에 매칭되는 행만 남기는 INNER JOIN을 쓴다. 만약 '거래 없는 고객도 0으로 표시'였다면 LEFT JOIN을 썼을 것이다. 여기서는 거래 없는 박민수를 제외해야 하므로 INNER JOIN이 맞다.

2단계 (조인 조건): CUSTOMER_ID가 공통 키이므로 ON c.CUSTOMER_ID = t.CUSTOMER_ID.

3단계 (그룹화): 한 고객이 여러 거래를 가지므로 조인 후 행이 늘어난다. 고객 단위로 다시 묶기 위해 GROUP BY로 고객별 집계한다. SELECT의 비집계 컬럼(CUSTOMER_NAME, GRADE)도 GROUP BY에 넣어 only_full_group_by 모드 호환성을 확보한다.

4단계 (집계·정렬): COUNT(*)와 SUM(AMOUNT)로 건수·합계, ORDER BY TOTAL_AMOUNT DESC, c.CUSTOMER_ID ASC.

```sql
SELECT
    c.CUSTOMER_NAME,
    c.GRADE,
    COUNT(*) AS TRANSFER_COUNT,
    SUM(t.AMOUNT) AS TOTAL_AMOUNT
FROM CUSTOMER c
INNER JOIN TRANSFER t
    ON c.CUSTOMER_ID = t.CUSTOMER_ID
GROUP BY c.CUSTOMER_ID, c.CUSTOMER_NAME, c.GRADE
ORDER BY TOTAL_AMOUNT DESC, c.CUSTOMER_ID ASC;
```

- ⏱️ 시간 `- (CUSTOMER_ID에 인덱스가 있으면 조인 가속)` · 💾 공간 `-`
- ⚠️ **함정** 거래 없는 고객을 0건으로 표시하려고 LEFT JOIN을 쓰면 박민수가 NULL로 끼어들어 '거래 1건 이상' 요구와 어긋난다. 반대로 INNER JOIN이 정답. 또 GROUP BY에 CUSTOMER_ID만 넣고 SELECT에 NAME/GRADE를 두면 MySQL only_full_group_by 모드에서 에러가 날 수 있다.

</details>

---

### 116. 전체 평균보다 잔액이 많은 계좌  🟡 `Lv.2` `서브쿼리` `스칼라서브쿼리` `WHERE` `비교`

**문제**

계좌 테이블 ACCOUNT(ACCOUNT_ID, CUSTOMER_NAME, BALANCE)가 있다. 전체 계좌의 평균 잔액보다 BALANCE가 큰(초과) 계좌만 조회하라. ACCOUNT_ID, CUSTOMER_NAME, BALANCE를 출력하고, BALANCE 내림차순, 동점이면 ACCOUNT_ID 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 100,000
BALANCE는 0 이상 10,000,000,000 이하 정수

**예시**

- 입력: `ACCOUNT 테이블:
ACCOUNT_ID | CUSTOMER_NAME | BALANCE
1 | 김철수 | 100000
2 | 이영희 | 200000
3 | 박민수 | 300000
4 | 최지우 | 400000` → 출력: `ACCOUNT_ID | CUSTOMER_NAME | BALANCE
4 | 최지우 | 400000
3 | 박민수 | 300000` — 전체 평균은 (10+20+30+40)만/4 = 25만원. 25만 초과는 30만(박민수)·40만(최지우)뿐. 100만/200만은 평균 이하라 제외.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '전체 평균과 각 행을 비교'하려면 평균이라는 단일 값을 먼저 구해야 한다. 이때 결과가 값 하나(1행 1열)인 스칼라 서브쿼리를 WHERE 절 안에서 사용한다.

1단계 (왜 서브쿼리인가): WHERE BALANCE > AVG(BALANCE) 처럼 WHERE 안에 집계 함수를 직접 쓰는 것은 불가능하다. WHERE는 개별 행을 평가하는 시점이라 그룹 전체의 평균을 알 수 없기 때문이다. 그래서 평균을 별도 서브쿼리로 미리 계산해 하나의 숫자로 만든 뒤 비교한다.

2단계 (스칼라 서브쿼리 작성): (SELECT AVG(BALANCE) FROM ACCOUNT)는 전체 평균 하나를 반환한다. 이를 메인 쿼리의 WHERE BALANCE > (...)에 끼워 넣는다.

3단계 (비교 연산): '많은(초과)'이므로 > 를 쓴다. '이상'이면 >= 를 썼을 것이다.

4단계 (정렬): BALANCE DESC, ACCOUNT_ID ASC.

이 패턴은 '전체 통계 대비 개별 비교'의 전형이다.

```sql
SELECT ACCOUNT_ID, CUSTOMER_NAME, BALANCE
FROM ACCOUNT
WHERE BALANCE > (SELECT AVG(BALANCE) FROM ACCOUNT)
ORDER BY BALANCE DESC, ACCOUNT_ID ASC;
```

- ⏱️ 시간 `- (서브쿼리는 1회 계산, 메인은 풀 스캔)` · 💾 공간 `-`
- ⚠️ **함정** WHERE BALANCE > AVG(BALANCE)처럼 WHERE에 집계 함수를 직접 쓰면 에러다. 평균은 반드시 서브쿼리로 분리해야 한다. 또 '초과(>)'와 '이상(>=)'을 혼동해 평균과 정확히 같은 잔액의 처리 여부가 달라질 수 있으니 문제 조건을 정확히 읽어야 한다.

</details>

---

### 117. 월별 카드 매출 집계  🟡 `Lv.2` `날짜집계` `DATE_FORMAT` `GROUP BY` `SUM`

**문제**

카드 승인 내역 CARD_TXN(TXN_ID, CARD_ID, AMOUNT 승인금액, TXN_DATE 승인일자 DATE)이 있다. 연-월(YYYY-MM) 단위로 월별 승인 건수(TXN_COUNT)와 월별 총 매출(MONTHLY_SALES)을 구하라. 출력 컬럼은 SALES_MONTH(YYYY-MM 형식 문자열), TXN_COUNT, MONTHLY_SALES이며, SALES_MONTH 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 1,000,000
AMOUNT는 1 이상 50,000,000 이하 정수
TXN_DATE는 '2020-01-01' ~ '2026-12-31' 범위의 DATE

**예시**

- 입력: `CARD_TXN 테이블:
TXN_ID | CARD_ID | AMOUNT | TXN_DATE
1 | 10 | 30000 | 2026-01-05
2 | 11 | 50000 | 2026-01-20
3 | 10 | 70000 | 2026-02-03
4 | 12 | 20000 | 2026-02-15
5 | 11 | 10000 | 2026-02-28` → 출력: `SALES_MONTH | TXN_COUNT | MONTHLY_SALES
2026-01 | 2 | 80000
2026-02 | 3 | 100000` — 2026년 1월은 2건(3만+5만=8만), 2월은 3건(7만+2만+1만=10만). 일자가 달라도 같은 연-월이면 한 그룹으로 묶인다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '월별 집계'의 핵심은 날짜에서 '연-월'만 추출해 그것을 그룹 키로 삼는 것이다. 2026-01-05와 2026-01-20처럼 일자가 달라도 연-월이 같으면 같은 그룹이어야 한다.

1단계 (연-월 추출): MySQL에서는 DATE_FORMAT(TXN_DATE, '%Y-%m')으로 '2026-01' 형태 문자열을 만든다. (표준 SQL이라면 EXTRACT(YEAR_MONTH) 또는 TO_CHAR를 쓸 수 있다.)

2단계 (그룹화): 추출한 연-월로 GROUP BY 한다. SELECT 별칭(SALES_MONTH)을 GROUP BY에서 그대로 쓰는 건 MySQL은 허용하지만 호환성을 위해 동일 식을 반복하거나 별칭을 사용한다. 여기서는 MySQL 기준으로 별칭을 GROUP BY에 쓴다.

3단계 (집계): COUNT(*)로 건수, SUM(AMOUNT)로 매출을 구한다.

4단계 (정렬): SALES_MONTH는 'YYYY-MM' 문자열이라 문자열 오름차순 정렬이 곧 시간순 정렬과 일치한다.

```sql
SELECT
    DATE_FORMAT(TXN_DATE, '%Y-%m') AS SALES_MONTH,
    COUNT(*) AS TXN_COUNT,
    SUM(AMOUNT) AS MONTHLY_SALES
FROM CARD_TXN
GROUP BY DATE_FORMAT(TXN_DATE, '%Y-%m')
ORDER BY SALES_MONTH ASC;
```

- ⏱️ 시간 `- (TXN_DATE에 함수를 씌우면 인덱스 미사용; 대용량은 생성 컬럼 인덱스 고려)` · 💾 공간 `-`
- ⚠️ **함정** GROUP BY를 MONTH(TXN_DATE)로만 하면 연도가 다른 같은 달(2025-01과 2026-01)이 한 그룹으로 합쳐지는 치명적 오류가 난다. 반드시 연+월을 함께 묶어야 한다. 또 TXN_DATE에 함수를 적용하면 인덱스를 못 타므로 대용량에서 느려질 수 있다.

</details>

---

### 118. 고객별 거래액 순위 매기기  🔴 `Lv.3` `윈도우함수` `RANK` `PARTITION BY` `OVER`

**문제**

주식 거래 테이블 STOCK_TRADE(TRADE_ID 거래번호, CUSTOMER_ID 고객번호, STOCK_CODE 종목코드, TRADE_AMOUNT 거래금액)이 있다. 각 고객(CUSTOMER_ID) 내에서 거래금액(TRADE_AMOUNT)이 큰 순서대로 순위를 매겨라. 같은 고객 안에서 거래금액이 같으면 같은 순위를 부여하고, 다음 순위는 건너뛴다(표준 RANK 규칙). CUSTOMER_ID, STOCK_CODE, TRADE_AMOUNT, 그리고 순위 TRADE_RANK를 출력하고, CUSTOMER_ID 오름차순 → TRADE_RANK 오름차순 → STOCK_CODE 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 500,000
TRADE_AMOUNT는 1 이상 1,000,000,000 이하 정수
CUSTOMER_ID, STOCK_CODE는 식별자

**예시**

- 입력: `STOCK_TRADE 테이블:
TRADE_ID | CUSTOMER_ID | STOCK_CODE | TRADE_AMOUNT
1 | 100 | A | 5000
2 | 100 | B | 9000
3 | 100 | C | 9000
4 | 100 | D | 3000
5 | 200 | A | 1000` → 출력: `CUSTOMER_ID | STOCK_CODE | TRADE_AMOUNT | TRADE_RANK
100 | B | 9000 | 1
100 | C | 9000 | 1
100 | A | 5000 | 3
100 | D | 3000 | 4
200 | A | 1000 | 1` — 고객 100 안에서 9000원 거래 2건(B,C)이 공동 1위, 다음은 2위를 건너뛰고 5000원(A)이 3위, 3000원(D)이 4위. 고객 200은 거래가 하나라 1위. 파티션이 고객별로 나뉘어 순위가 고객마다 1부터 다시 시작한다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '각 고객 내에서 순위'는 윈도우 함수 RANK()와 PARTITION BY의 전형적 사용처다. 그룹별 집계(GROUP BY)는 그룹당 한 행으로 줄여버리지만, 윈도우 함수는 원본 행을 그대로 유지하면서 각 행 옆에 순위를 붙여준다는 점이 결정적 차이다.

1단계 (왜 윈도우 함수인가): 각 거래 행을 그대로 두면서 순위만 추가해야 하므로 GROUP BY로는 불가능하다. RANK() OVER(...)를 쓴다.

2단계 (PARTITION BY): '고객별로 순위를 다시 시작'하려면 PARTITION BY CUSTOMER_ID로 고객마다 독립된 윈도우를 만든다. 파티션이 바뀌면 순위가 1부터 재시작한다.

3단계 (ORDER BY in OVER): 순위 기준은 '거래금액 큰 순서'이므로 OVER 절 안에 ORDER BY TRADE_AMOUNT DESC를 넣는다. 이 ORDER BY는 순위 계산 기준이지 최종 출력 정렬이 아니다.

4단계 (RANK vs DENSE_RANK): 문제는 '동점이면 같은 순위, 다음은 건너뛴다'고 했으므로 RANK()가 맞다(1,1,3,4). 건너뛰지 않는 게 필요했다면 DENSE_RANK(1,1,2,3)였을 것이다.

5단계 (최종 정렬): 출력 정렬은 쿼리 맨 끝 ORDER BY로 따로 지정한다.

```sql
SELECT
    CUSTOMER_ID,
    STOCK_CODE,
    TRADE_AMOUNT,
    RANK() OVER (
        PARTITION BY CUSTOMER_ID
        ORDER BY TRADE_AMOUNT DESC
    ) AS TRADE_RANK
FROM STOCK_TRADE
ORDER BY CUSTOMER_ID ASC, TRADE_RANK ASC, STOCK_CODE ASC;
```

- ⏱️ 시간 `- (정렬 기반, 파티션·정렬 키 인덱스가 도움)` · 💾 공간 `-`
- ⚠️ **함정** RANK()와 DENSE_RANK()를 혼동하면 동점 이후 순위가 달라진다(RANK는 1,1,3 / DENSE_RANK는 1,1,2). 또 PARTITION BY를 빼면 전체에서 하나의 순위가 매겨져 고객별 재시작이 안 된다. OVER 안의 ORDER BY(순위 기준)와 쿼리 끝의 ORDER BY(출력 정렬)를 헷갈리지 말 것.

</details>

---

### 119. 일별 누적 입금액 계산  🔴 `Lv.3` `윈도우함수` `SUM OVER` `누적합` `프레임`

**문제**

특정 계좌의 일별 입금 합계 테이블 DAILY_DEPOSIT(DEPOSIT_DATE 입금일자 DATE, DEPOSIT_AMOUNT 그 날의 입금 합계)가 있다(날짜는 중복 없이 하루당 한 행). 날짜 오름차순으로 그 날까지의 누적 입금액(CUMULATIVE_AMOUNT)을 계산하라. DEPOSIT_DATE, DEPOSIT_AMOUNT, CUMULATIVE_AMOUNT를 출력하고 DEPOSIT_DATE 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 100,000
DEPOSIT_AMOUNT는 0 이상 1,000,000,000 이하 정수
DEPOSIT_DATE는 고유한 DATE (하루당 한 행)

**예시**

- 입력: `DAILY_DEPOSIT 테이블:
DEPOSIT_DATE | DEPOSIT_AMOUNT
2026-03-01 | 1000
2026-03-02 | 2000
2026-03-03 | 500
2026-03-04 | 1500` → 출력: `DEPOSIT_DATE | DEPOSIT_AMOUNT | CUMULATIVE_AMOUNT
2026-03-01 | 1000 | 1000
2026-03-02 | 2000 | 3000
2026-03-03 | 500 | 3500
2026-03-04 | 1500 | 5000` — 각 날짜의 누적합은 그 날까지 모든 입금의 합. 3/2는 1000+2000=3000, 3/3은 3500, 3/4는 5000. 윈도우 프레임이 '시작부터 현재 행까지'로 누적된다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 누적합(running total)은 SUM() OVER(ORDER BY ...) 윈도우 함수의 대표 용도다. 일반 SUM(GROUP BY)은 전체 합 하나만 주지만, OVER에 ORDER BY를 붙이면 '정렬된 순서대로 현재 행까지의 누적'을 행마다 계산해준다.

1단계 (왜 윈도우 함수인가): 각 날짜 행을 유지하면서 그 행까지의 누적값을 옆에 붙여야 한다. 행 수가 줄면 안 되므로 GROUP BY가 아니라 윈도우 함수다.

2단계 (ORDER BY가 핵심): SUM(DEPOSIT_AMOUNT) OVER (ORDER BY DEPOSIT_DATE)처럼 OVER 안에 ORDER BY를 넣으면, 기본 프레임이 'UNBOUNDED PRECEDING ~ CURRENT ROW'(시작부터 현재 행까지)로 적용되어 누적합이 된다. ORDER BY를 빼면 전체 합이 모든 행에 똑같이 나온다.

3단계 (프레임 명시 권장): 기본 프레임은 RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW다. 날짜가 고유하므로 ROWS와 RANGE 결과가 같지만, 동점 날짜가 있을 가능성을 차단하려면 ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW를 명시하는 것이 안전하다.

4단계 (정렬): 최종 출력도 DEPOSIT_DATE 오름차순.

```sql
SELECT
    DEPOSIT_DATE,
    DEPOSIT_AMOUNT,
    SUM(DEPOSIT_AMOUNT) OVER (
        ORDER BY DEPOSIT_DATE
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS CUMULATIVE_AMOUNT
FROM DAILY_DEPOSIT
ORDER BY DEPOSIT_DATE ASC;
```

- ⏱️ 시간 `- (DEPOSIT_DATE 정렬 기반, 인덱스 도움)` · 💾 공간 `-`
- ⚠️ **함정** OVER 절에서 ORDER BY를 빼면 누적합이 아니라 전체 총합이 모든 행에 동일하게 찍힌다. 또 기본 프레임이 RANGE라 동점 정렬 키가 있으면 같은 값 행들이 한꺼번에 합산될 수 있으니, 정확한 행 단위 누적이 필요하면 ROWS 프레임을 명시해야 한다.

</details>

---

### 120. 종목별 거래액 상위 3개 거래 추출  🔴 `Lv.3` `윈도우함수` `ROW_NUMBER` `상위N` `서브쿼리`

**문제**

주식 거래 테이블 STOCK_TRADE(TRADE_ID 거래번호, STOCK_CODE 종목코드, TRADE_AMOUNT 거래금액)이 있다. 각 종목(STOCK_CODE)별로 거래금액이 큰 상위 3개의 거래만 추출하라. 거래금액이 같으면 TRADE_ID가 작은 거래를 우선한다. STOCK_CODE, TRADE_ID, TRADE_AMOUNT를 출력하고 STOCK_CODE 오름차순 → TRADE_AMOUNT 내림차순 → TRADE_ID 오름차순으로 정렬하라.

**제약**

1 <= 행 수 <= 500,000
TRADE_AMOUNT는 1 이상 1,000,000,000 이하 정수
TRADE_ID는 고유한 정수

**예시**

- 입력: `STOCK_TRADE 테이블:
TRADE_ID | STOCK_CODE | TRADE_AMOUNT
1 | AAA | 100
2 | AAA | 300
3 | AAA | 200
4 | AAA | 50
5 | BBB | 1000
6 | BBB | 1000` → 출력: `STOCK_CODE | TRADE_ID | TRADE_AMOUNT
AAA | 2 | 300
AAA | 3 | 200
AAA | 1 | 100
BBB | 5 | 1000
BBB | 6 | 1000` — AAA는 금액 큰 순 300·200·100·50 중 상위 3개(50인 TRADE_ID 4 제외). BBB는 거래가 2건뿐이라 둘 다 포함되고, 금액 동점이라 TRADE_ID 작은 5가 먼저.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '그룹별 상위 N개'는 윈도우 함수로 그룹 내 순번을 매긴 뒤 그 순번을 필터링하는 것이 정석 패턴이다. 순번 매기기 자체는 SELECT 단계에서 일어나고, WHERE로는 윈도우 함수 결과를 직접 거를 수 없어서 서브쿼리(또는 CTE)로 한 번 감싸야 한다.

1단계 (ROW_NUMBER 선택): 상위 N개를 '정확히 N개'로 자르려면 동점이어도 서로 다른 번호를 매기는 ROW_NUMBER()가 적합하다. RANK()를 쓰면 동점이 많을 때 3개를 초과해 나올 수 있다. 문제는 동점 시 'TRADE_ID 작은 것 우선'이라는 명확한 타이브레이커를 주었으므로 ROW_NUMBER로 1,2,3을 깔끔히 부여할 수 있다.

2단계 (PARTITION + ORDER): PARTITION BY STOCK_CODE로 종목마다 번호를 재시작하고, ORDER BY TRADE_AMOUNT DESC, TRADE_ID ASC로 '금액 큰 순, 동점이면 ID 작은 순'을 반영한다.

3단계 (서브쿼리로 감싸기): 윈도우 함수는 같은 쿼리의 WHERE에서 참조할 수 없다(WHERE가 SELECT보다 먼저 평가됨). 그래서 순번을 매긴 결과를 서브쿼리로 만든 뒤 바깥에서 WHERE rn <= 3으로 거른다.

4단계 (정렬): 바깥 쿼리에서 요구된 출력 정렬을 적용한다.

```sql
SELECT STOCK_CODE, TRADE_ID, TRADE_AMOUNT
FROM (
    SELECT
        STOCK_CODE,
        TRADE_ID,
        TRADE_AMOUNT,
        ROW_NUMBER() OVER (
            PARTITION BY STOCK_CODE
            ORDER BY TRADE_AMOUNT DESC, TRADE_ID ASC
        ) AS rn
    FROM STOCK_TRADE
) ranked
WHERE rn <= 3
ORDER BY STOCK_CODE ASC, TRADE_AMOUNT DESC, TRADE_ID ASC;
```

- ⏱️ 시간 `- (PARTITION/ORDER 정렬 기반)` · 💾 공간 `-`
- ⚠️ **함정** 윈도우 함수 별칭(rn)을 같은 레벨 WHERE에서 바로 쓰려다 에러가 난다. 반드시 서브쿼리/CTE로 한 겹 감싸야 한다. 또 '정확히 상위 3개'가 목적이면 동점 시 개수가 늘어나는 RANK 대신 ROW_NUMBER가 안전하다. 거래가 3건 미만인 종목(BBB)은 있는 만큼만 나오는 것이 정상이다.

</details>

---

### 121. 미사용 포인트 NULL 처리 합산  🔴 `Lv.3` `NULL처리` `COALESCE` `LEFT JOIN` `집계`

**문제**

회원 테이블 MEMBER(MEMBER_ID 회원번호, MEMBER_NAME 회원명)와 포인트 적립 테이블 POINT_LOG(LOG_ID, MEMBER_ID, POINT 적립/차감 포인트, EXPIRED 만료여부 0 또는 1)가 있다. 모든 회원에 대해, 만료되지 않은(EXPIRED=0) 포인트의 합계를 USABLE_POINT로 출력하라. 포인트 기록이 아예 없거나 사용 가능한 포인트가 없는 회원은 USABLE_POINT를 0으로 표시한다. MEMBER_ID, MEMBER_NAME, USABLE_POINT를 출력하고 USABLE_POINT 내림차순 → MEMBER_ID 오름차순으로 정렬하라.

**제약**

1 <= MEMBER 행 수 <= 100,000
0 <= POINT_LOG 행 수 <= 1,000,000
POINT는 -1,000,000 이상 1,000,000 이하 정수(차감은 음수)
EXPIRED는 0 또는 1

**예시**

- 입력: `MEMBER 테이블:
MEMBER_ID | MEMBER_NAME
1 | 김철수
2 | 이영희
3 | 박민수

POINT_LOG 테이블:
LOG_ID | MEMBER_ID | POINT | EXPIRED
10 | 1 | 500 | 0
11 | 1 | 300 | 1
12 | 1 | -200 | 0
13 | 2 | 1000 | 1` → 출력: `MEMBER_ID | MEMBER_NAME | USABLE_POINT
1 | 김철수 | 300
2 | 이영희 | 0
3 | 박민수 | 0` — 김철수는 만료 안 된 것만 합산(500-200=300, 만료된 300은 제외). 이영희는 적립이 있으나 전부 만료라 0. 박민수는 기록이 없어 LEFT JOIN으로 NULL이 되고 COALESCE로 0 처리.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 두 가지 NULL 발생 지점을 동시에 다뤄야 한다. (1) 포인트 기록이 아예 없는 회원, (2) 조건에 맞는 포인트가 하나도 없어 SUM이 NULL이 되는 경우. 둘 다 0으로 보여야 한다.

1단계 (모든 회원 보존 → LEFT JOIN): '모든 회원'을 출력해야 하므로 MEMBER를 왼쪽에 두고 LEFT JOIN한다. INNER JOIN을 쓰면 기록 없는 박민수가 사라진다.

2단계 (조건을 ON으로 옮기는 이유): EXPIRED=0 조건을 WHERE에 두면 박민수처럼 매칭 행이 없어 NULL이 된 행이 WHERE EXPIRED=0 평가에서 탈락한다(NULL=0은 거짓). 그러면 LEFT JOIN의 의미가 사라진다. 그래서 필터를 JOIN의 ON 절에 함께 두어, 조인 단계에서 EXPIRED=0인 행만 붙이고 매칭 없는 회원은 NULL로 남긴다. 이것이 LEFT JOIN + 조건 필터의 핵심 테크닉이다.

3단계 (집계): GROUP BY MEMBER_ID로 회원별 SUM(POINT). 매칭 행이 없으면 SUM은 NULL을 반환한다.

4단계 (NULL → 0): COALESCE(SUM(POINT), 0)로 NULL을 0으로 치환한다. (IFNULL도 가능.)

5단계 (정렬): USABLE_POINT DESC, MEMBER_ID ASC.

```sql
SELECT
    m.MEMBER_ID,
    m.MEMBER_NAME,
    COALESCE(SUM(p.POINT), 0) AS USABLE_POINT
FROM MEMBER m
LEFT JOIN POINT_LOG p
    ON m.MEMBER_ID = p.MEMBER_ID
    AND p.EXPIRED = 0
GROUP BY m.MEMBER_ID, m.MEMBER_NAME
ORDER BY USABLE_POINT DESC, m.MEMBER_ID ASC;
```

- ⏱️ 시간 `- (MEMBER_ID 인덱스로 조인·그룹 가속)` · 💾 공간 `-`
- ⚠️ **함정** EXPIRED=0 필터를 WHERE 절에 두면 LEFT JOIN이 사실상 INNER JOIN처럼 동작해 기록 없는 회원(박민수)과 전부 만료된 회원(이영희)이 누락된다. 조건은 반드시 ON 절에 둬야 한다. 또 SUM이 NULL을 반환하는 경우를 COALESCE로 0 처리하지 않으면 결과에 NULL이 남는다.

</details>

---
