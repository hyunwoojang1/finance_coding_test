# 이분탐색·파라메트릭

> 문제 7개 · 🟢 Lv.1 2 · 🟡 Lv.2 3 · 🔴 Lv.3 2

[← 목차로](../README.md)

---

### 65. 거래 금액 구간 조회  🟢 `Lv.1` `이분탐색` `lower bound` `upper bound` `정렬` `bisect`

**문제**

한 은행의 일별 거래 금액 목록 amounts가 주어진다. 감사팀은 여러 개의 금액 구간을 조사하려 한다. 각 조사 항목은 [lo, hi] 형태로 주어지며, 거래 금액이 lo 이상 hi 이하인 거래가 몇 건인지 알고 싶다.

거래 금액 배열 amounts와 조사 구간 목록 queries가 주어질 때, 각 구간에 해당하는 거래 건수를 순서대로 담은 리스트를 반환하라.

**제약**

1 <= len(amounts) <= 200,000
1 <= amounts[i] <= 1,000,000,000
1 <= len(queries) <= 200,000
각 query는 [lo, hi]이며 1 <= lo <= hi <= 1,000,000,000

**예시**

- 입력: `amounts = [10000, 50000, 30000, 50000, 70000]
queries = [[30000, 50000], [80000, 100000]]` → 출력: `[3, 0]` — 정렬하면 [10000,30000,50000,50000,70000]이고 30000~50000 구간엔 30000,50000,50000 세 건, 80000 이상은 없어 0건.
- 입력: `amounts = [5, 5, 5, 5]
queries = [[5, 5], [1, 4], [6, 10]]` → 출력: `[4, 0, 0]` — 모두 같은 값 5일 때 [5,5] 구간은 4건 전부 포함되고, 5를 벗어난 두 구간은 0건. 중복 값을 bisect_left/right가 정확히 포함함을 보여준다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '정렬된 배열에서 어떤 값 이하/미만이 몇 개인가'는 이분탐색의 lower/upper bound로 O(log n)에 구할 수 있다. 구간 [lo, hi]에 속한 개수는 (hi 이하 개수) - (lo 미만 개수)로 분해된다.

왜 이분탐색인가: 매 query마다 배열을 처음부터 훑으면 O(n)이라 query가 많으면 O(n*q)로 느리다. 배열을 한 번 정렬해두면 정렬된 배열은 단조 증가하므로, 경계 위치를 이분탐색으로 바로 찾을 수 있다.

단계:
1) amounts를 오름차순 정렬한다(한 번만).
2) 각 query [lo, hi]에 대해 bisect_right(amounts, hi)로 'hi 이하 원소 개수'를 구한다. bisect_right는 hi보다 큰 첫 위치를 반환하므로 그 인덱스가 곧 hi 이하 개수다.
3) bisect_left(amounts, lo)로 'lo 미만 원소 개수'를 구한다. bisect_left는 lo가 들어갈 가장 왼쪽 위치라서 lo 미만 개수와 같다.
4) 두 값을 빼면 lo 이상 hi 이하 개수가 된다.

bisect_left와 bisect_right를 짝지어 쓰면 중복 값(예: 50000이 두 개)도 정확히 포함된다.

```python
from bisect import bisect_left, bisect_right

def solution(amounts, queries):
    amounts = sorted(amounts)
    answer = []
    for lo, hi in queries:
        count = bisect_right(amounts, hi) - bisect_left(amounts, lo)
        answer.append(count)
    return answer
```

- ⏱️ 시간 `O((n + q) log n) — 정렬 O(n log n), 각 query 이분탐색 O(log n)` · 💾 공간 `O(n) — 정렬된 배열 보관`
- ⚠️ **함정** 경계 포함 여부를 헷갈려 bisect_left/right를 바꿔 쓰면 오답이 난다. hi는 '이하'(포함)이므로 bisect_right, lo는 '미만'을 빼야 하므로 bisect_left를 써야 양끝이 정확히 포함된다. 또 정렬을 query 루프 안에서 반복하면 O(q n log n)으로 느려진다.

</details>

---

### 66. 목표 잔액 도달 첫 날 찾기  🟢 `Lv.1` `이분탐색` `lower bound` `정렬 배열 탐색` `bisect`

**문제**

어떤 적금 계좌의 일자별 누적 잔액이 단조 증가하는 배열 balances로 주어진다(balances[i]는 i번째 날의 잔액, 1일차부터 시작). 고객이 목표 금액 target을 처음으로 달성하거나 넘긴 날이 며칠째인지 알고 싶다.

잔액이 target 이상이 되는 가장 빠른 날(1부터 시작하는 일자 번호)을 반환하라. 끝까지 한 번도 target에 도달하지 못하면 -1을 반환하라.

**제약**

1 <= len(balances) <= 1,000,000
0 <= balances[i] <= 10,000,000,000
balances는 오름차순(비감소) 정렬되어 있다
0 <= target <= 10,000,000,000

**예시**

- 입력: `balances = [100, 250, 250, 400, 800]
target = 300` → 출력: `4` — 잔액이 300 이상이 되는 첫 날은 400이 되는 4일차(인덱스 3)다.
- 입력: `balances = [100, 200, 300]
target = 500` → 출력: `-1` — 마지막 잔액 300도 500 미만이라 도달하지 못해 -1.
- 입력: `balances = [100, 200]
target = 0` → 출력: `1` — target이 0이면 1일차 잔액 100으로 이미 충족되므로 첫 날 1을 반환. target=0 같은 하한 엣지케이스를 확인한다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 배열이 비감소(단조 증가)하므로 'target 이상인가'라는 조건은 어느 지점부터 거짓→참으로 한 번만 바뀐다. 이런 단조 조건의 경계는 이분탐색(lower bound)으로 찾는다.

왜 이분탐색인가: 앞에서부터 선형 탐색하면 O(n)인데, 배열이 정렬되어 있으면 경계를 O(log n)에 찾을 수 있다. 데이터가 최대 100만 개라 차이가 크다.

단계:
1) bisect_left(balances, target)을 호출한다. 이것은 'target을 끼워 넣을 수 있는 가장 왼쪽 위치'를 반환하며, 동시에 'target 이상인 첫 원소의 인덱스'와 같다.
2) 반환된 인덱스 idx가 배열 길이와 같다면, target 이상인 원소가 하나도 없다는 뜻이므로 -1을 반환한다.
3) 그렇지 않으면 인덱스는 0부터 시작하지만 일자는 1부터 시작하므로 idx + 1을 반환한다.

```python
from bisect import bisect_left

def solution(balances, target):
    idx = bisect_left(balances, target)
    if idx == len(balances):
        return -1
    return idx + 1
```

- ⏱️ 시간 `O(log n)` · 💾 공간 `O(1)`
- ⚠️ **함정** 인덱스(0부터)와 일자(1부터)를 혼동해 +1을 빼먹는 실수가 잦다. 또 bisect_right를 쓰면 target과 정확히 같은 값을 건너뛰어 '도달한 날'을 한 칸 뒤로 밀어버린다. '이상'(>=)을 원하므로 bisect_left가 맞다.

</details>

---

### 67. 송금 일일 한도 최소화  🟡 `Lv.2` `파라메트릭 서치` `이분탐색` `최소화` `그리디 검증`

**문제**

한 핀테크 앱이 처리해야 할 송금 건들이 순서대로 transfers 배열로 주어진다(transfers[i]는 i번째 송금 금액). 이 송금들을 순서를 바꾸지 않고 연속된 묶음으로 잘라 최대 days일 안에 모두 처리해야 한다. 하루에 처리하는 송금들의 금액 합을 그날의 '처리량'이라 한다.

어느 하루의 처리량이 한도 L을 넘지 않도록 하면서 전체를 days일 이내에 끝낼 수 있는, 가능한 가장 작은 한도 L을 구하라.

**제약**

1 <= len(transfers) <= 100,000
1 <= transfers[i] <= 1,000,000
1 <= days <= len(transfers)

**예시**

- 입력: `transfers = [10, 20, 30, 40, 50]
days = 3` → 출력: `60` — 한도 60이면 [10,20,30]=60, [40], [50]로 3일에 처리 가능하지만 59면 4일이 필요해 최소 한도는 60.
- 입력: `transfers = [7, 2, 5, 10, 8]
days = 2` → 출력: `18` — 한도 18이면 [7,2,5]=14, [10,8]=18로 2일 처리 가능. 17이면 [10,8]=18을 한 묶음에 못 담아 3일이 필요하므로 최소 한도는 18.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '한도 L로 days일 안에 처리 가능한가?'라는 판정은 L이 커질수록 더 쉬워진다(단조성). 즉 가능/불가능의 경계가 한 군데뿐이라 답 L 자체를 이분탐색할 수 있다 — 이것이 파라메트릭 서치다.

왜 파라메트릭인가: 가능한 한도 후보는 max(transfers)부터 sum(transfers)까지 범위가 매우 넓다. 후보를 하나씩 시도하면 느리지만, 단조 판정 함수가 있으면 답을 이분탐색으로 O(log(범위))번의 판정으로 좁힐 수 있다.

단계:
1) 판정 함수 feasible(L): 묶음 개수를 1로 시작해 송금을 순서대로 더한다. 현재 묶음 합에 다음 송금을 더했을 때 L을 넘으면 새 묶음(=새로운 날)을 연다. 단, 송금 하나가 L보다 크면 어떤 식으로도 불가능하니 False. 마지막에 사용한 날 수가 days 이하면 True.
2) 탐색 범위: 하한은 max(transfers)(한 건은 무조건 하루에 넣어야 하므로 한도가 최소 가장 큰 송금만큼은 돼야 함), 상한은 sum(transfers)(하루에 다 처리).
3) lo<hi 동안 mid=(lo+hi)//2를 잡아 feasible(mid)가 참이면 hi=mid(더 줄여보기), 거짓이면 lo=mid+1.
4) 수렴하면 lo가 최소 한도다.

```python
def solution(transfers, days):
    def feasible(limit):
        count = 1
        current = 0
        for t in transfers:
            if t > limit:
                return False
            if current + t > limit:
                count += 1
                current = t
            else:
                current += t
        return count <= days

    lo, hi = max(transfers), sum(transfers)
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

- ⏱️ 시간 `O(n log(sum)) — 판정 O(n)을 log(합) 번 수행` · 💾 공간 `O(1)`
- ⚠️ **함정** 하한을 0이나 1로 잡으면 송금 한 건보다 작은 한도가 후보가 되어 영원히 불가능한 구간을 탐색하게 된다. 하한은 반드시 max(transfers)여야 한다. 또 feasible 안에서 't > limit' 조기 반환을 빼먹으면 무한히 묶음을 늘려도 못 담는 경우를 놓친다.

</details>

---

### 68. 목표 수익 달성 최소 이율  🟡 `Lv.2` `파라메트릭 서치` `이분탐색` `최소화` `복리`

**문제**

원금 principal을 연 복리로 years년 동안 굴린다. 연이율은 정수 퍼센트 r(%)이며, 매년 말 잔액은 (직전 잔액 * (100 + r)) // 100으로 갱신된다(원 단위 절사, 정수 연산).

years년 뒤 잔액이 목표 금액 target 이상이 되도록 하는 가장 낮은 정수 이율 r을 구하라. r은 0 이상 100 이하의 정수이며, 100%로도 목표에 못 미치는 경우는 입력으로 주어지지 않는다.

**제약**

1 <= principal <= 1,000,000,000
1 <= years <= 50
1 <= target <= 10,000,000,000,000,000
0 <= 답(r) <= 100

**예시**

- 입력: `principal = 1000
years = 2
target = 1200` → 출력: `10` — r=10이면 1000→1100→1210으로 1200 이상이지만, r=9면 1090→1188로 모자라 최소 이율은 10.
- 입력: `principal = 5000
years = 3
target = 5000` → 출력: `0` — 이미 원금이 목표와 같아 0% 이율로도 충족되므로 답은 0.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 이율 r이 높을수록 years년 뒤 잔액은 더 커진다(단조 증가). 따라서 '잔액이 target 이상인가'는 r에 대해 거짓→참으로 한 번만 바뀌므로, 답인 최소 이율을 이분탐색할 수 있다.

왜 파라메트릭인가: 0~100 사이 모든 정수 이율을 다 시도해도 101번이라 작지만, 더 중요한 건 '판정 가능 + 단조'라는 구조를 인식하는 것이다. 이 패턴은 범위가 클 때 위력을 발휘하며, 여기선 깔끔하게 lower bound 형태로 푼다.

단계:
1) 판정 함수 reaches(r): 잔액을 principal에서 시작해 years번 (잔액*(100+r))//100으로 갱신하고, 결과가 target 이상이면 True.
2) 탐색 범위: lo=0, hi=100.
3) lo<hi 동안 mid=(lo+hi)//2. reaches(mid)가 참이면 더 낮은 이율도 되는지 보려고 hi=mid, 거짓이면 lo=mid+1.
4) lo가 답(최소 이율)이다. 정수 절사 연산을 그대로 시뮬레이션하므로 부동소수 오차 걱정이 없다.

```python
def solution(principal, years, target):
    def reaches(rate):
        amount = principal
        for _ in range(years):
            amount = amount * (100 + rate) // 100
        return amount >= target

    lo, hi = 0, 100
    while lo < hi:
        mid = (lo + hi) // 2
        if reaches(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

- ⏱️ 시간 `O(years * log 100) — 판정 O(years)을 약 7번` · 💾 공간 `O(1)`
- ⚠️ **함정** 복리를 float로 (1 + r/100)**years 처럼 계산하면 부동소수 오차로 경계에서 1원 차이로 오답이 난다. 문제의 정수 절사 규칙(// 100)을 그대로 반복 적용해야 한다. 또 r=0으로도 충족되는 경우(원금>=target)를 lo=1로 시작하면 놓친다 — 하한은 0이어야 한다.

</details>

---

### 69. 세금 환수액 균등 상한 결정  🟡 `Lv.2` `파라메트릭 서치` `이분탐색` `자금 분배` `최소화`

**문제**

여러 계좌의 잔액이 balances 배열로 주어진다. 국세청이 모든 계좌에 동일한 환수 상한 t를 적용해 미납 세금 need를 채우려 한다. 각 계좌에서 실제로 환수되는 금액은 min(잔액, t)이다(잔액이 상한보다 적으면 잔액 전부만 환수).

모든 계좌에서 환수한 금액의 합이 need 이상이 되도록 하는 가장 작은 정수 상한 t를 구하라. 전체 잔액 합이 need에 못 미치면 -1을 반환하라.

**제약**

1 <= len(balances) <= 200,000
0 <= balances[i] <= 1,000,000,000
1 <= need <= 200,000,000,000,000

**예시**

- 입력: `balances = [100, 200, 300, 400]
need = 600` → 출력: `167` — t=167이면 100+167+167+167=601 >= 600이지만 t=166이면 598 < 600이라 최소 상한은 167.
- 입력: `balances = [50, 50, 50]
need = 120` → 출력: `40` — t=40이면 40+40+40=120으로 정확히 충족되지만 t=39면 117 < 120이라 최소 상한은 40. 모든 잔액이 상한보다 커서 전 계좌가 t만큼 환수되는 경우다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 상한 t가 커질수록 각 계좌에서 거두는 min(잔액, t)는 줄지 않고, 따라서 총 환수액도 단조 증가한다. '총 환수액 >= need'는 t에 대해 한 번만 거짓→참으로 바뀌므로 최소 t를 이분탐색할 수 있다.

왜 파라메트릭인가: t의 후보 범위는 0부터 가장 큰 잔액까지로 최대 10억이라 일일이 시도하면 느리다. 총합을 계산하는 판정 함수가 t에 대해 단조이므로, 답을 직접 이분탐색해 O(n log(maxbal))로 줄인다.

단계:
1) 먼저 sum(balances) < need면 어떤 상한으로도 불가능하므로 -1.
2) 판정 함수 collected(t) = sum(min(b, t) for b in balances). 이 값이 need 이상인지 본다.
3) 탐색 범위: lo=0, hi=max(balances). 상한을 최대 잔액으로 올리면 모든 계좌가 전액 환수돼 총합이 sum(balances)가 되므로, 가능하다면 이 범위 안에 답이 있다.
4) lo<hi 동안 mid=(lo+hi)//2. collected(mid) >= need면 hi=mid, 아니면 lo=mid+1.
5) lo가 최소 상한.

```python
def solution(balances, need):
    if sum(balances) < need:
        return -1

    def collected(t):
        return sum(min(b, t) for b in balances)

    lo, hi = 0, max(balances)
    while lo < hi:
        mid = (lo + hi) // 2
        if collected(mid) >= need:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

- ⏱️ 시간 `O(n log(max balance))` · 💾 공간 `O(1)`
- ⚠️ **함정** 전체 잔액 합이 need보다 작은 불가능 케이스를 먼저 거르지 않으면, 상한을 max까지 올려도 조건을 못 채워 hi=max에서 잘못된 값을 답으로 낼 수 있다. 또 min(b, t)에서 t가 잔액보다 클 때 잔액만 거둔다는 점을 놓치고 t를 그대로 더하면 과대 계산된다.

</details>

---

### 70. 회전된 주가 배열에서 목표가 탐색  🔴 `Lv.3` `이분탐색` `회전 정렬 배열` `rotated array` `조건 분기`

**문제**

원래 오름차순으로 정렬돼 있던 서로 다른 주가 배열이, 어느 한 지점을 기준으로 회전(앞부분이 뒤로 이동)되어 prices로 주어진다. 예를 들어 [8,15,23,38,45,52,60]이 회전되어 [45,52,60,8,15,23,38]이 될 수 있다.

이 회전된 배열에서 목표 주가 target이 있는 인덱스를 O(log n)에 찾아 반환하라. 없으면 -1을 반환하라. 배열에는 중복 값이 없다.

**제약**

1 <= len(prices) <= 200,000
1 <= prices[i] <= 1,000,000,000
모든 prices[i]는 서로 다르다
1 <= target <= 1,000,000,000

**예시**

- 입력: `prices = [45, 52, 60, 8, 15, 23, 38]
target = 15` → 출력: `4` — 15는 인덱스 4에 있다. 회전 경계를 넘어 오른쪽 정렬 구간에 위치.
- 입력: `prices = [45, 52, 60, 8, 15, 23, 38]
target = 100` → 출력: `-1` — 100은 배열에 없으므로 -1.
- 입력: `prices = [10, 20, 30, 40, 50]
target = 40` → 출력: `3` — 회전이 전혀 없는(완전 정렬) 입력도 동일 코드로 처리됨을 확인한다. 40은 인덱스 3.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 회전된 정렬 배열은 어느 mid를 잡아도 [lo..mid] 또는 [mid..hi] 중 적어도 한쪽은 '정상 정렬된 구간'이다. 정상 구간 안에서는 target이 그 범위에 드는지 단순 비교로 판단할 수 있으므로, 매 단계 탐색 범위를 절반으로 줄일 수 있다.

왜 일반 이분탐색이 안 되나: 배열 전체가 단조가 아니라 한 번 꺾여서, 가운데 값만 보고 좌/우를 결정하지 못한다. 그래서 '어느 쪽이 정렬돼 있는지'를 먼저 판별하는 변형 이분탐색이 필요하다.

단계:
1) lo=0, hi=마지막 인덱스. lo<=hi 동안 반복.
2) mid=(lo+hi)//2. prices[mid]==target이면 mid 반환.
3) prices[lo] <= prices[mid]이면 왼쪽 구간 [lo..mid]가 정렬돼 있다. target이 prices[lo] 이상 prices[mid] 미만이면 왼쪽으로(hi=mid-1), 아니면 오른쪽으로(lo=mid+1).
4) 그렇지 않으면 오른쪽 구간 [mid..hi]가 정렬돼 있다. target이 prices[mid] 초과 prices[hi] 이하면 오른쪽으로(lo=mid+1), 아니면 왼쪽으로(hi=mid-1).
5) 끝까지 못 찾으면 -1.

경계 비교를 등호 포함/미포함까지 정확히 맞춰야 정렬 구간 판별이 옳게 동작한다.

```python
def solution(prices, target):
    lo, hi = 0, len(prices) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if prices[mid] == target:
            return mid
        if prices[lo] <= prices[mid]:
            if prices[lo] <= target < prices[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:
            if prices[mid] < target <= prices[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

- ⏱️ 시간 `O(log n)` · 💾 공간 `O(1)`
- ⚠️ **함정** 정렬 구간 판별에서 prices[lo] <= prices[mid]의 등호를 빠뜨리면 lo==mid인 작은 구간에서 오동작한다. 또 target 범위 비교의 부등호 방향(왼쪽은 < prices[mid], 오른쪽은 <= prices[hi])을 헷갈리면 정답을 가진 구간을 버려 -1이 나온다. 회전이 전혀 안 된(완전 정렬) 입력도 같은 코드로 처리됨을 확인해야 한다.

</details>

---

### 71. 트레이더 배분으로 매도 주문 처리 최소 시간  🔴 `Lv.3` `파라메트릭 서치` `이분탐색` `최소화` `자원 분배`

**문제**

증권사에 k명의 트레이더가 있고, 트레이더 i는 매도 주문 한 건을 처리하는 데 speeds[i]분이 걸린다. 모든 트레이더는 동시에(병렬로) 일하며, 자신의 속도대로 주문을 계속 처리한다. 즉 시간 T분이 지나면 트레이더 i는 T // speeds[i]건을 처리한다.

총 orders건의 매도 주문을 모두 처리하는 데 필요한 최소 시간(분)을 구하라.

**제약**

1 <= len(speeds) <= 100,000
1 <= speeds[i] <= 1,000,000
1 <= orders <= 100,000,000,000

**예시**

- 입력: `speeds = [7, 10]
orders = 6` → 출력: `28` — T=28분이면 28//7=4건 + 28//10=2건 = 6건으로 정확히 충족, T=27이면 3+2=5건이라 부족해 최소 시간은 28.
- 입력: `speeds = [2, 3, 4]
orders = 10` → 출력: `10` — T=10분이면 10//2=5 + 10//3=3 + 10//4=2 = 10건으로 정확히 충족. T=9면 4+3+2=9건이라 부족하므로 최소 시간은 10.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 시간 T가 길수록 모든 트레이더가 처리하는 총 주문 수 sum(T // speeds[i])는 줄지 않고 단조 증가한다. '총 처리량 >= orders'는 T에 대해 거짓→참으로 한 번만 바뀌므로, 최소 시간 T를 이분탐색할 수 있다 — 시간을 답으로 두는 전형적 파라메트릭 서치다.

왜 파라메트릭인가: 답이 될 수 있는 시간 범위가 1부터 매우 크다(가장 느린 트레이더 한 명이 전부 처리하는 시간까지). 가능한 시간을 하나씩 늘려보면 너무 느리지만, 단조 판정이 있으니 답을 직접 이분탐색해 O(k log(범위))로 줄인다.

단계:
1) 판정 함수 processed(T) = sum(T // s for s in speeds). T분 동안의 총 처리 건수.
2) 탐색 범위: lo=1(0분엔 0건), hi = min(speeds) * orders. 가장 빠른 트레이더 한 명만으로도 이 시간이면 orders건을 처리하므로 답의 상한으로 안전하다.
3) lo<hi 동안 mid=(lo+hi)//2. processed(mid) >= orders면 더 줄일 수 있으니 hi=mid, 아니면 lo=mid+1.
4) lo가 최소 시간.

```python
def solution(speeds, orders):
    def processed(T):
        return sum(T // s for s in speeds)

    lo, hi = 1, min(speeds) * orders
    while lo < hi:
        mid = (lo + hi) // 2
        if processed(mid) >= orders:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

- ⏱️ 시간 `O(k log(min(speeds) * orders))` · 💾 공간 `O(1)`
- ⚠️ **함정** 상한 hi를 너무 작게(예: max(orders, max(speeds))) 잡으면 답이 범위를 벗어나 틀린다. min(speeds)*orders가 안전한 상한이다. 또 정수 나눗셈 T // speeds[i]를 실수로 계산하거나 올림하면 처리 건수가 부풀려져 시간을 과소평가한다. orders가 최대 1e11이라 hi가 매우 커질 수 있는데 파이썬 정수는 문제없지만 이분탐색 반복 수(약 60회)를 감안해야 한다.

</details>

---
