# 완전탐색·백트래킹

> 문제 8개 · 🟢 Lv.1 2 · 🟡 Lv.2 3 · 🔴 Lv.3 3

[← 목차로](../README.md)

---

### 37. 두 거래의 합이 목표 금액이 되는 쌍 세기  🟢 `Lv.1` `완전탐색` `조합` `이중반복`

**문제**

한 계좌의 거래 내역 금액 리스트 amounts와 목표 금액 target이 주어진다. 서로 다른 두 거래를 골라 그 금액의 합이 정확히 target이 되는 (순서를 구분하지 않는) 쌍의 개수를 반환하는 solution(amounts, target) 함수를 작성하라. 같은 인덱스를 두 번 사용할 수는 없으며, 금액 값이 같더라도 인덱스가 다르면 다른 거래로 본다.

입력: 정수 리스트 amounts와 정수 target.
출력: 합이 target이 되는 두 거래(인덱스 쌍)의 개수(정수).

**제약**

2 <= len(amounts) <= 1000, 1 <= amounts[i] <= 1,000,000, 2 <= target <= 2,000,000

**예시**

- 입력: `amounts = [10000, 20000, 30000, 40000], target = 50000` → 출력: `2` — (10000,40000)과 (20000,30000) 두 쌍의 합이 50000이라 2다.
- 입력: `amounts = [5, 5, 5, 5], target = 10` → 출력: `6` — 값은 모두 같지만 인덱스가 다른 4개에서 두 개를 고르는 모든 쌍 C(4,2)=6이 전부 합 10을 만든다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

가장 직관적인 완전탐색 입문 문제다. 핵심 통찰은 '두 거래를 고르는 모든 경우'를 빠짐없이 한 번씩만 세면 된다는 점이다.

1. 두 거래를 고를 때 (i, j)와 (j, i)는 같은 쌍이므로 한 번만 세야 한다. 이를 위해 항상 i < j 조건으로 순회한다.
2. 바깥 루프 i를 0부터 n-1까지, 안쪽 루프 j를 i+1부터 n-1까지 돌리면 모든 쌍을 중복 없이 정확히 한 번씩 방문한다.
3. 각 쌍에서 amounts[i] + amounts[j] == target인지 검사하고 맞으면 카운트를 1 올린다.
4. 입력 크기가 최대 1000이므로 쌍의 개수는 최대 약 50만 개로, 이중 반복(O(n^2)) 완전탐색으로 충분히 시간 안에 든다.

조합을 직접 itertools.combinations로 생성해도 되지만, 인덱스 기반 이중 루프가 가장 기본기에 충실한 형태다.

```python
def solution(amounts, target):
    cnt = 0
    n = len(amounts)
    for i in range(n):
        for j in range(i + 1, n):
            if amounts[i] + amounts[j] == target:
                cnt += 1
    return cnt
```

- ⏱️ 시간 `O(n^2)` · 💾 공간 `O(1)`
- ⚠️ **함정** 안쪽 루프를 j=0부터 돌리거나 i!=j 조건만 쓰면 같은 쌍을 두 번 세서 답이 2배가 된다. 반드시 j를 i+1부터 시작해 i<j인 쌍만 세야 한다. 또 값이 같은 거래도 인덱스가 다르면 별개로 세야 한다는 점에 주의.

</details>

---

### 38. PIN 후보 자릿수 조합의 가짓수  🟢 `Lv.1` `완전탐색` `중복순열` `곱집합`

**문제**

어떤 모바일뱅킹 앱은 PIN을 만들 때, 사용자가 허용한 서로 다른 숫자 집합 digits 안의 숫자들만 사용해 길이 length의 PIN을 만들 수 있다. 같은 숫자를 여러 번 써도 되고 자리 순서가 중요하다(예: '12'와 '21'은 다른 PIN). 만들 수 있는 서로 다른 PIN의 총 가짓수를 반환하는 solution(digits, length) 함수를 작성하라. digits에는 중복이 없다고 가정한다.

입력: 서로 다른 한 자리 숫자들의 리스트 digits와 PIN 길이 length.
출력: 만들 수 있는 서로 다른 PIN의 개수(정수).

**제약**

1 <= len(digits) <= 10, digits의 원소는 0~9 사이 서로 다른 정수, 1 <= length <= 6

**예시**

- 입력: `digits = [1, 2, 3], length = 2` → 출력: `9` — 3개의 숫자로 각 자리를 채우므로 3^2=9가지(11,12,13,21,...,33)다.
- 입력: `digits = [0, 9], length = 3` → 출력: `8` — 2개의 숫자로 3자리를 채우므로 2^3=8가지다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

각 자리를 digits의 어떤 숫자로든 채울 수 있고 자리마다 독립적으로 선택하므로, 이는 '중복을 허용하는 순열(곱집합)'의 가짓수를 세는 문제다.

1. 핵심 통찰: 자리가 length개이고 각 자리마다 len(digits)가지 선택지가 있으므로 곱의 법칙에 의해 답은 len(digits)의 length제곱이다.
2. 다만 이 문제는 완전탐색의 개념을 익히는 것이 목적이므로, 모든 경우를 실제로 생성해 세는 방식으로 푼다. itertools.product(digits, repeat=length)는 모든 (자리1, 자리2, ...) 조합을 만들어 준다.
3. digits에 중복이 없으므로 생성되는 튜플도 서로 겹치지 않지만, 안전하게 집합(set)에 담아 서로 다른 PIN의 개수를 센다.
4. 입력 한계가 작아(최대 10^6가지) 완전탐색으로 충분하다.

수학적으로는 len(digits) ** length 한 줄로도 풀리지만, 완전탐색 흐름을 직접 체험하도록 product로 모든 경우를 펼쳐 세는 구현을 제시한다.

```python
def solution(digits, length):
    from itertools import product
    results = set()
    for combo in product(digits, repeat=length):
        results.add(combo)
    return len(results)
```

- ⏱️ 시간 `O(d^L * L) (d=len(digits), L=length)` · 💾 공간 `O(d^L)`
- ⚠️ **함정** 순서가 중요한데 itertools.combinations(순서 무시)나 permutations(중복 사용 불가)를 쓰면 안 된다. 같은 숫자 반복 사용이 허용되고 순서가 다르면 다른 PIN이므로 product(곱집합)를 써야 한다.

</details>

---

### 39. 부분집합 합으로 정확히 목표 금액 만들기  🟡 `Lv.2` `백트래킹` `부분집합` `부분집합합`

**문제**

지갑에 든 동전(또는 지폐) 금액 리스트 coins가 있다. 이 중 일부(0개 이상)를 골라 그 합이 정확히 target이 되도록 만들 수 있으면 1을, 만들 수 없으면 0을 반환하는 solution(coins, target) 함수를 작성하라. 각 동전은 최대 한 번만 사용할 수 있다.

입력: 양의 정수 리스트 coins와 양의 정수 target.
출력: 정확히 target을 만드는 부분집합이 존재하면 1, 아니면 0.

**제약**

1 <= len(coins) <= 20, 1 <= coins[i] <= 1,000,000, 1 <= target <= 20,000,000

**예시**

- 입력: `coins = [3, 7, 1, 8, 5], target = 14` → 출력: `1` — 1+5+8=14가 되는 부분집합이 있으므로 1이다.
- 입력: `coins = [2, 4, 6], target = 5` → 출력: `0` — 모두 짝수라 어떤 부분집합 합도 홀수 5를 만들 수 없으므로 0이다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

각 동전을 '쓴다 / 안 쓴다' 두 갈래로 나누는 전형적인 부분집합 탐색(백트래킹) 문제다.

1. 핵심 통찰: 동전이 n개면 부분집합은 2^n개다. 각 동전마다 포함 여부를 결정하며 깊이 우선으로 내려가면 모든 부분집합 합을 탐색할 수 있다.
2. dfs(idx, total): idx번째 동전까지 결정했고 현재까지 고른 합이 total인 상태. total==target에 도달하면 성공 표시 후 종료한다.
3. 가지치기(pruning): coins가 모두 양수이므로 total이 이미 target을 넘으면 더 더해봤자 줄지 않으니 그 가지는 즉시 버린다. 또 이미 해를 찾았으면(found) 더 탐색하지 않고 빠져나온다.
4. 각 idx에서 '이 동전을 더한다(total+coins[idx])'와 '안 더한다(total)' 두 재귀를 호출한다.
5. n이 최대 20이라 최악의 경우(모든 동전이 작아 total>target 가지치기가 늦게 작동) 2^20 ≈ 100만 수준이므로 백트래킹으로 안전하게 통과한다.

```python
def solution(coins, target):
    n = len(coins)
    found = [False]
    def dfs(idx, total):
        if found[0]:
            return
        if total == target:
            found[0] = True
            return
        if idx == n or total > target:
            return
        dfs(idx + 1, total + coins[idx])
        dfs(idx + 1, total)
    dfs(0, 0)
    return 1 if found[0] else 0
```

- ⏱️ 시간 `O(2^n) (가지치기로 평균은 더 작음)` · 💾 공간 `O(n) (재귀 깊이)`
- ⚠️ **함정** total>target 가지치기를 빼면 불필요한 경로까지 모두 탐색해 느려진다. 다만 동전이 모두 작은 값(예: 전부 1)이고 target이 도달 불가능한 큰 값이면 이 가지치기가 거의 끝까지 작동하지 않으므로, 입력 크기 n이 커지면(예: 25) 2^n이 그대로 터져 시간 초과가 난다 — 그래서 이 문제는 n<=20으로 제한해 단순 백트래킹이 안전하도록 했다. 또 '0개를 고르는 빈 부분집합'(합 0)도 경우에 포함되지만 target이 1 이상이라 빈 집합이 답이 되는 일은 없다. found 플래그로 조기 종료하지 않으면 첫 해를 찾고도 끝까지 도는 낭비가 생긴다.

</details>

---

### 40. n개 종목 중 k개로 만드는 최대 기대수익 포트폴리오  🟡 `Lv.2` `완전탐색` `조합` `최적화`

**문제**

후보 종목들의 기대수익(이익은 양수, 손실은 음수일 수 있음) 리스트 returns가 있다. 이 중 정확히 k개의 서로 다른 종목을 골라 포트폴리오를 구성할 때, 고른 종목들의 기대수익 합이 최대가 되도록 하는 그 최댓값을 반환하는 solution(returns, k) 함수를 작성하라.

입력: 정수 리스트 returns와 정수 k(1 <= k <= len(returns)).
출력: k개를 골랐을 때 가능한 기대수익 합의 최댓값(정수).

**제약**

1 <= len(returns) <= 18, -1000 <= returns[i] <= 1000, 1 <= k <= len(returns)

**예시**

- 입력: `returns = [5, -2, 8, 3, -1], k = 3` → 출력: `16` — 가장 큰 3개 8,5,3을 고르면 합 16으로 최대다.
- 입력: `returns = [10, 20, 30], k = 2` → 출력: `50` — 3개 중 2개를 고르는 경우 중 30+20=50이 최대다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

'n개 중 k개를 고르는 모든 조합'을 완전탐색해 합의 최댓값을 찾는 문제다.

1. 핵심 통찰: 종목 수가 최대 18개로 작아서 모든 조합 C(n,k)를 직접 만들어 비교해도 시간 안에 든다(C(18,9)=48620이 최대 근처).
2. itertools.combinations(returns, k)로 k개를 고르는 모든 조합을 생성한다. 각 조합은 정확히 k개의 값으로 이뤄진 튜플이다.
3. 각 조합의 합을 구해, 지금까지의 최댓값 best보다 크면 갱신한다. best는 처음엔 None으로 두고 첫 조합에서 초기화해 음수 합도 올바르게 처리한다.
4. 모든 조합을 본 뒤 best를 반환한다.

이 문제의 정답은 사실 '값을 정렬해 상위 k개를 더하는' 그리디로도 구할 수 있지만, 여기서는 조합 완전탐색의 골격을 익히는 것이 목표이므로 모든 조합을 직접 평가한다. 음수 수익이 섞여 있어도 '정확히 k개'를 강제하므로 그리디 논리(상위 k개)와 완전탐색 결과가 일치한다.

```python
def solution(returns, k):
    from itertools import combinations
    best = None
    for combo in combinations(returns, k):
        s = sum(combo)
        if best is None or s > best:
            best = s
    return best
```

- ⏱️ 시간 `O(C(n,k) * k)` · 💾 공간 `O(k)`
- ⚠️ **함정** best를 0으로 초기화하면 모든 수익이 음수이고 합도 음수일 때 잘못된 0을 반환한다. None으로 시작해 첫 조합에서 초기화하거나 float('-inf')를 써야 한다. 또 '정확히 k개'라는 조건을 놓치고 '최대 k개'로 풀면 안 된다.

</details>

---

### 41. 잔액이 음수가 되지 않는 입출금 처리 순서의 수  🟡 `Lv.2` `완전탐색` `순열` `백트래킹`

**문제**

한 계좌에 대해 처리해야 할 입출금 거래 금액 리스트 transfers가 있다(입금은 양수, 출금은 음수). 시작 잔액 balance에서 출발해 이 거래들을 어떤 순서로든 한 번씩 모두 처리할 때, 처리 도중 어느 시점에도 잔액이 음수가 되지 않는 처리 순서(순열)의 개수를 반환하는 solution(transfers, balance) 함수를 작성하라.

입력: 정수 리스트 transfers와 정수 balance.
출력: 모든 중간 시점에서 잔액 >= 0을 유지하는 거래 처리 순서의 개수(정수).

**제약**

1 <= len(transfers) <= 8, -1,000,000 <= transfers[i] <= 1,000,000, 0 <= balance <= 10,000,000

**예시**

- 입력: `transfers = [-3, 5, -4], balance = 5` → 출력: `4` — 6가지 순열 중 출금을 먼저 너무 많이 해 잔액이 음수가 되는 2가지를 빼면 4가지가 유효하다.
- 입력: `transfers = [-10], balance = 5` → 출력: `0` — 유일한 순서에서 5-10=-5로 음수가 되므로 유효한 순서가 없다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

거래들을 처리하는 '모든 순서(순열)'를 완전탐색하면서, 각 순서가 제약(중간 잔액 항상 0 이상)을 만족하는지 검사해 세는 문제다.

1. 핵심 통찰: transfers가 최대 8개라 순열의 수는 8!=40320으로 작다. 따라서 모든 순열을 만들어 하나씩 검증하는 완전탐색이 가능하다.
2. itertools.permutations(range(n))로 인덱스의 모든 처리 순서를 만든다. 인덱스 기반으로 다뤄야 transfers에 같은 값이 있어도 서로 다른 거래로 구분해 정확히 센다.
3. 각 순서마다 잔액 bal을 balance로 초기화하고, 순서대로 거래를 더한다. 처리 직후 bal이 음수가 되면 그 순서는 무효이므로 중단(break)하고 다음 순열로 넘어간다.
4. 끝까지 한 번도 음수가 되지 않았으면 유효 순서로 카운트한다.

순열 기반 완전탐색의 전형으로, '경우를 모두 만들고 제약으로 거르는' 구조를 보여준다.

```python
def solution(transfers, balance):
    from itertools import permutations
    n = len(transfers)
    cnt = 0
    for perm in permutations(range(n)):
        bal = balance
        ok = True
        for idx in perm:
            bal += transfers[idx]
            if bal < 0:
                ok = False
                break
        if ok:
            cnt += 1
    return cnt
```

- ⏱️ 시간 `O(n! * n)` · 💾 공간 `O(n)`
- ⚠️ **함정** transfers의 값으로 직접 순열을 만들면 같은 금액의 서로 다른 거래를 하나로 묶어 개수를 적게 센다. 반드시 인덱스(range(n))로 순열을 만들어야 한다. 또 잔액 검사는 '각 거래 처리 직후마다' 해야 하며, 마지막에 한 번만 확인하면 중간에 음수가 됐던 순서를 잘못 통과시킨다.

</details>

---

### 42. 지점 배치: N×N 격자에 충돌 없이 N개 ATM 놓기 (N-퀸)  🔴 `Lv.3` `백트래킹` `N-퀸` `제약탐색`

**문제**

N×N 격자의 본점 부지에 N대의 특수 ATM을 설치하려 한다. 각 ATM은 같은 행, 같은 열, 그리고 두 대각선 방향으로 신호 간섭을 일으키므로, 어떤 두 ATM도 같은 행/같은 열/같은 대각선에 놓이면 안 된다(N-퀸 규칙). 이 조건을 만족하도록 N대를 모두 배치하는 서로 다른 방법의 수를 반환하는 solution(n) 함수를 작성하라.

입력: 정수 n.
출력: 충돌 없이 N대를 배치하는 경우의 수(정수).

**제약**

1 <= n <= 12

**예시**

- 입력: `n = 4` → 출력: `2` — 4-퀸 문제로 서로 간섭 없이 놓는 배치가 정확히 2가지다.
- 입력: `n = 1` → 출력: `1` — 1×1 격자에 1대만 놓으면 끝이라 1가지다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

대표적인 백트래킹 문제인 N-퀸이다. 모든 칸을 무작정 탐색하는 대신, 제약을 이용해 탐색 공간을 행 단위로 줄이는 것이 핵심이다.

1. 핵심 통찰: 같은 행에 두 대를 놓을 수 없으므로 '각 행에 정확히 한 대'가 강제된다. 따라서 row를 0부터 n-1까지 한 행씩 내려가며 그 행에서 ATM을 놓을 열만 결정하면 된다.
2. 충돌 검사를 O(1)로 하기 위해 세 집합을 유지한다. cols: 이미 쓴 열. diag1: (row-col) 값이 같으면 같은 '↘' 대각선. diag2: (row+col) 값이 같으면 같은 '↙' 대각선.
3. dfs(row): 현재 row행에 놓을 차례. 가능한 모든 col(0..n-1)에 대해, col이 cols/diag1/diag2 중 어디에도 걸리지 않으면 놓을 수 있다.
4. 놓기로 하면 세 집합에 표시(add)하고 dfs(row+1)로 다음 행으로 내려간다. 돌아오면 표시를 되돌린다(remove). 이 add/remove가 백트래킹의 핵심이다.
5. row==n에 도달하면 N대를 모두 충돌 없이 놓은 것이므로 카운트를 1 올린다.

n이 최대 12라 이 가지치기 백트래킹으로 충분히 빠르다.

```python
def solution(n):
    count = [0]
    cols = set()
    diag1 = set()
    diag2 = set()
    def dfs(row):
        if row == n:
            count[0] += 1
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            dfs(row + 1)
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col)
    dfs(0)
    return count[0]
```

- ⏱️ 시간 `O(n!) 상한 (가지치기로 실제는 훨씬 적음)` · 💾 공간 `O(n)`
- ⚠️ **함정** 대각선 식을 헷갈려 두 대각선을 같은 키로 묶으면(예: 둘 다 row+col) 한쪽 방향 충돌을 놓친다. ↘ 대각선은 (row-col)이, ↙ 대각선은 (row+col)이 일정하다. 또 재귀에서 돌아온 뒤 세 집합 모두에서 표시를 되돌리지(remove) 않으면 다른 가지의 탐색이 오염된다.

</details>

---

### 43. 결제 단말 최소 분할: 각 단말 한도 내에 모든 결제 배분하기  🔴 `Lv.3` `백트래킹` `분할` `가지치기최적화`

**문제**

동시에 처리해야 할 결제 금액 리스트 charges가 있다. 결제 단말 한 대는 자신에게 배정된 결제 금액의 합이 한도 limit를 넘지 않아야 한다(각 결제는 정확히 한 단말에 통째로 배정된다). 모든 결제를 처리하는 데 필요한 단말의 최소 개수를 반환하는 solution(charges, limit) 함수를 작성하라. 모든 결제 금액은 limit 이하라고 가정한다.

입력: 양의 정수 리스트 charges와 양의 정수 limit.
출력: 모든 결제를 한도 내에 배분하기 위한 단말의 최소 개수(정수).

**제약**

1 <= len(charges) <= 12, 1 <= charges[i] <= limit <= 1,000,000

**예시**

- 입력: `charges = [2, 3, 5, 7], limit = 10` → 출력: `2` — {7,3}=10과 {5,2}=7로 두 단말이면 모두 한도 내에 담겨 최소 2다.
- 입력: `charges = [4, 4, 4, 4], limit = 8` → 출력: `2` — {4,4}와 {4,4}로 한 단말에 8씩, 두 단말이면 충분해 2다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

이것은 빈 패킹(bin packing)의 최솟값을 구하는 문제로, 백트래킹에 강력한 가지치기를 더해야 한다. 결제 수가 작을 때(<=12) 백트래킹이 적합하다.

1. 핵심 통찰: 큰 결제를 먼저 배정하면 빈 자리가 빨리 채워져 실패 가지를 일찍 쳐낼 수 있다. 그래서 charges를 내림차순 정렬한다.
2. groups 리스트는 현재 열려 있는 각 단말의 누적 합을 담는다. dfs(idx, num_groups)는 idx번째 결제까지 배정했고 현재 단말이 num_groups개인 상태다.
3. 최적화 가지치기: 지금 단말 수가 이미 찾은 최선 best 이상이면 더 볼 필요 없이 중단한다.
4. idx번째 결제 c를, 이미 열린 단말 중 'c를 더해도 한도 이하'인 곳에 넣어 본다. 이때 누적 합이 같은 단말은 결과가 같으므로 한 번만 시도한다(seen 집합) — 이 중복 제거가 탐색을 크게 줄인다.
5. 또는 c를 위해 새 단말을 열고 num_groups를 1 늘려 본다.
6. 모든 결제를 배정(idx==n)하면 그때의 단말 수로 best를 갱신한다.

내림차순 정렬 + best 상한 가지치기 + 동일 합 단말 중복 제거, 이 세 가지가 12개 입력을 빠르게 처리하는 비결이다.

```python
def solution(charges, limit):
    charges = sorted(charges, reverse=True)
    n = len(charges)
    best = [n + 1]
    groups = []
    def dfs(idx, num_groups):
        if num_groups >= best[0]:
            return
        if idx == n:
            best[0] = min(best[0], num_groups)
            return
        c = charges[idx]
        seen = set()
        for g in range(len(groups)):
            if groups[g] + c <= limit and groups[g] not in seen:
                seen.add(groups[g])
                groups[g] += c
                dfs(idx + 1, num_groups)
                groups[g] -= c
        groups.append(c)
        dfs(idx + 1, num_groups + 1)
        groups.pop()
    dfs(0, 0)
    return best[0]
```

- ⏱️ 시간 `O(k^n) 상한 (k=단말 수, 가지치기로 실제는 훨씬 적음)` · 💾 공간 `O(n)`
- ⚠️ **함정** 같은 누적 합을 가진 단말 여러 곳에 똑같이 넣어 보면 동일한 상태를 중복 탐색해 지수적으로 느려진다(seen으로 막아야 함). 또 내림차순 정렬을 빼면 가지치기 효과가 약해진다. best 상한 가지치기(num_groups>=best면 중단)를 넣지 않으면 최적해를 찾고도 무의미한 탐색을 계속한다. 새 단말을 열 때 groups에 append하고 재귀 후 pop으로 되돌리는 것을 잊으면 상태가 오염된다.

</details>

---

### 44. 수익률 수열에 +/- 부호를 넣어 목표 수익률 만드는 경우의 수  🔴 `Lv.3` `백트래킹` `완전탐색` `부호조합`

**문제**

어떤 펀드의 기간별 수익률 절댓값 리스트 rates가 주어진다. 첫 번째 수익률은 그대로 더하고(부호 +), 두 번째부터 마지막까지 각 수익률 앞에 +(이익) 또는 -(손실) 부호를 자유롭게 붙여 누적 수익률을 계산한다. 그 누적 결과가 정확히 target이 되도록 부호를 정하는 방법의 수를 반환하는 solution(rates, target) 함수를 작성하라.

입력: 음이 아닌 정수 리스트 rates와 정수 target.
출력: 누적 결과가 target이 되도록 부호를 붙이는 경우의 수(정수). 단, rates에 0이 있으면 +0과 -0은 서로 다른 부호 선택으로 각각 센다.

**제약**

1 <= len(rates) <= 20, 0 <= rates[i] <= 1000, -20,000 <= target <= 20,000

**예시**

- 입력: `rates = [1, 1, 1, 1, 1], target = 3` → 출력: `4` — 첫 1은 고정(+1)이고 나머지 4개 중 3개를 +, 1개를 -로 두면 1+2-... 형태로 합이 3이 된다. 그런 부호 배치가 C(4,1)=4가지다.
- 입력: `rates = [5, 3, 2], target = 0` → 출력: `1` — 첫 5는 고정, 5-3-2=0이 되는 유일한 부호 조합 한 가지뿐이다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

두 번째 원소부터 각 자리에 + 또는 - 두 갈래가 있으므로, 모든 부호 조합을 깊이 우선으로 탐색하는 백트래킹 문제다.

1. 핵심 통찰: 첫 원소는 부호가 고정(+)이고, 나머지 n-1개 각각이 두 가지 선택을 가지므로 전체 경우의 수는 2^(n-1)이다. n이 최대 20이라 2^19 ≈ 52만으로 완전탐색이 가능하다.
2. dfs(idx, acc): idx번째 원소를 처리할 차례이고 지금까지 누적값이 acc인 상태. 시작은 첫 원소를 더한 dfs(1, rates[0])로 한다.
3. 각 idx에서 '더한다(acc + rates[idx])'와 '뺀다(acc - rates[idx])' 두 재귀를 모두 호출해 두 부호 경우를 펼친다.
4. idx==n에 도달하면 모든 부호를 정한 것이므로 acc==target이면 카운트를 1 올린다.
5. rates에 0이 있어도 +0/-0을 각각 다른 선택으로 세야 하므로, 가지를 합치지 말고 두 재귀를 항상 따로 호출한다(그래서 같은 누적값이라도 경로 수가 보존된다).

이 문제는 부분합/DP로도 풀 수 있지만, 여기서는 부호 결정 트리를 모두 펼치는 백트래킹의 기본형을 보여준다.

```python
def solution(rates, target):
    n = len(rates)
    cnt = [0]
    def dfs(idx, acc):
        if idx == n:
            if acc == target:
                cnt[0] += 1
            return
        dfs(idx + 1, acc + rates[idx])
        dfs(idx + 1, acc - rates[idx])
    dfs(1, rates[0])
    return cnt[0]
```

- ⏱️ 시간 `O(2^(n-1))` · 💾 공간 `O(n)`
- ⚠️ **함정** 첫 원소에도 +/- 두 갈래를 주면 경우의 수가 2배로 잘못 세진다(첫 원소는 + 고정이므로 dfs(1, rates[0])로 시작해야 함). 또 0이 들어 있을 때 메모이제이션으로 '같은 (idx, acc)는 한 번만' 처리하면서 경로 수를 더하지 않으면 +0/-0을 각각 세지 못해 답이 어긋날 수 있다 — 단순 백트래킹은 두 재귀를 항상 따로 호출해 자연히 올바르게 센다.

</details>

---
