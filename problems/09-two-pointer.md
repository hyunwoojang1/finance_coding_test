# 투포인터·슬라이딩윈도우

> 문제 7개 · 🟢 Lv.1 2 · 🟡 Lv.2 3 · 🔴 Lv.3 2

[← 목차로](../README.md)

---

### 72. 연속 K일 거래액 최대 구간  🟢 `Lv.1` `슬라이딩윈도우` `고정길이` `구간합`

**문제**

한 계좌의 일별 거래 순증감액이 배열 transactions로 주어진다. transactions[i]는 i번째 날의 거래 순증감액(원)이며 음수일 수도 있다. 연속된 K일 동안의 거래액 합이 최대가 되는 구간을 찾아, 그 최대 합을 반환하라.

입력: 정수 배열 transactions, 정수 K
출력: 연속 K일 합의 최댓값(정수)

**제약**

1 ≤ K ≤ len(transactions) ≤ 100,000
-1,000,000 ≤ transactions[i] ≤ 1,000,000

**예시**

- 입력: `transactions = [3, 1, 5, 2, 8, 1, 4], K = 3` → 출력: `15` — 구간 [5, 2, 8]의 합이 15로 모든 길이 3 구간 중 최대다.
- 입력: `transactions = [10, -2, 3], K = 2` → 출력: `8` — [10, -2]=8 과 [-2, 3]=1 중 8이 최대다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 길이가 K로 고정된 연속 구간의 합을 매번 처음부터 더하면 O(N*K)로 느려진다. 하지만 한 칸 오른쪽으로 윈도우를 옮길 때 새로 들어오는 원소를 더하고 빠져나가는 원소를 빼면 합을 O(1)로 갱신할 수 있다. 이것이 고정 길이 슬라이딩 윈도우다.

알고리즘 선택 이유: 구간 길이가 K로 고정되어 있고 '연속' 구간의 합을 비교하는 전형적인 고정 윈도우 문제다. 투포인터 중에서도 두 포인터 간격이 항상 K로 유지되는 형태다.

단계:
1) 처음 K개 원소의 합을 구해 window 변수에 저장하고, 이를 정답 후보 best의 초깃값으로 둔다.
2) i를 K부터 끝까지 이동시키며, 새로 들어온 transactions[i]를 더하고 윈도우에서 빠지는 transactions[i-K]를 뺀다.
3) 매 단계마다 best와 현재 window 중 큰 값으로 best를 갱신한다.
4) 모든 윈도우를 본 뒤 best를 반환한다.

```python
def solution(transactions, K):
    n = len(transactions)
    window = sum(transactions[:K])
    best = window
    for i in range(K, n):
        window += transactions[i] - transactions[i - K]
        best = max(best, window)
    return best
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(1)`
- ⚠️ **함정** 음수가 섞여 있으므로 best의 초깃값을 0으로 두면 모든 구간 합이 음수일 때 틀린다. 반드시 첫 윈도우 합으로 초기화해야 한다. 또한 윈도우를 옮길 때 더하기와 빼기 인덱스를 헷갈리지 말아야 한다(들어오는 인덱스 i, 나가는 인덱스 i-K).

</details>

---

### 73. 목표 송금액을 만드는 두 계좌  🟢 `Lv.1` `투포인터` `정렬배열` `두수의합`

**문제**

오름차순으로 정렬된 계좌 잔액 배열 balances가 주어진다. 서로 다른 두 계좌의 잔액을 합쳐 정확히 target 원을 만들 수 있는지 확인하라. 가능하면 합이 target이 되는 두 잔액을 [작은 값, 큰 값] 형태의 배열로 반환하고, 불가능하면 빈 배열을 반환하라. 여러 쌍이 가능하면 어느 것을 반환해도 된다.

입력: 오름차순 정수 배열 balances, 정수 target
출력: 두 잔액으로 이루어진 배열 또는 빈 배열

**제약**

2 ≤ len(balances) ≤ 200,000
1 ≤ balances[i] ≤ 1,000,000,000
balances는 오름차순 정렬되어 있다.
1 ≤ target ≤ 2,000,000,000

**예시**

- 입력: `balances = [1, 3, 5, 8, 12, 15], target = 17` → 출력: `[5, 12]` — 5 + 12 = 17 로 정확히 목표 금액을 만든다.
- 입력: `balances = [2, 4, 6, 10], target = 100` → 출력: `[]` — 가장 큰 두 값 6 + 10 = 16 < 100 이라 어떤 쌍도 100을 만들 수 없다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 배열이 이미 정렬되어 있으므로, 양 끝에서 포인터 두 개를 좁혀오며 합을 target과 비교하면 모든 후보를 한 번씩만 확인할 수 있다. 합이 너무 작으면 더 큰 값이 필요하니 왼쪽 포인터를 올리고, 너무 크면 오른쪽 포인터를 내린다.

알고리즘 선택 이유: 정렬된 배열에서 두 수의 합을 찾는 가장 대표적인 투포인터 패턴이다. 해시셋으로도 O(N)에 풀 수 있지만, 정렬이 보장되어 있으면 추가 메모리 없이 양끝 투포인터로 O(N)에 푸는 것이 깔끔하다.

단계:
1) lo를 0, hi를 마지막 인덱스로 둔다.
2) lo < hi 인 동안 두 잔액의 합 s를 계산한다.
3) s == target 이면 [balances[lo], balances[hi]]를 반환한다.
4) s < target 이면 합을 키우기 위해 lo를 1 증가시킨다.
5) s > target 이면 합을 줄이기 위해 hi를 1 감소시킨다.
6) 두 포인터가 만날 때까지 못 찾으면 빈 배열을 반환한다.

```python
def solution(balances, target):
    lo, hi = 0, len(balances) - 1
    while lo < hi:
        s = balances[lo] + balances[hi]
        if s == target:
            return [balances[lo], balances[hi]]
        elif s < target:
            lo += 1
        else:
            hi -= 1
    return []
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(1)`
- ⚠️ **함정** 두 포인터가 같은 원소를 가리키지 않도록 반복 조건을 lo < hi 로 두어야 한다(같은 계좌를 두 번 쓰면 안 됨). 또한 합이 int 범위를 넘을 수 있는 언어에서는 오버플로를 조심해야 하지만 파이썬은 큰 정수를 자동 처리하므로 문제없다.

</details>

---

### 74. 한도 내 최장 연속 결제 구간  🟡 `Lv.2` `슬라이딩윈도우` `가변길이` `최장부분배열`

**문제**

카드 결제 내역이 시간순 양수 배열 amounts로 주어진다. amounts[i]는 i번째 결제 금액(원)이다. 연속된 결제 구간의 금액 합이 limit 이하가 되도록 유지할 때, 가장 긴 연속 구간의 길이를 반환하라. 어떤 단일 결제도 limit을 초과하면 해당 결제는 구간에 포함될 수 없다.

입력: 양의 정수 배열 amounts, 정수 limit
출력: 합이 limit 이하인 가장 긴 연속 구간의 길이(정수)

**제약**

1 ≤ len(amounts) ≤ 200,000
1 ≤ amounts[i] ≤ 1,000,000
1 ≤ limit ≤ 1,000,000,000,000

**예시**

- 입력: `amounts = [2, 1, 5, 1, 3, 2], limit = 8` → 출력: `3` — [2, 1, 5] 합이 8로 limit 이하이며 길이 3, 더 긴 구간은 합이 8을 넘는다.
- 입력: `amounts = [4, 5, 6], limit = 3` → 출력: `0` — 모든 단일 결제가 limit 3을 초과하므로 유효한 구간이 없다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 모든 원소가 양수이므로, 오른쪽 포인터를 늘려 합이 limit을 넘으면 왼쪽 포인터를 줄여 합을 다시 limit 이하로 만들 수 있다. 합이 단조적으로 변하기 때문에 가변 길이 슬라이딩 윈도우가 성립한다.

알고리즘 선택 이유: '합이 조건을 만족하는 최장 연속 구간'은 양수 배열에서 투포인터 가변 윈도우의 정석이다. 모든 부분배열을 보는 O(N^2) 대신, 두 포인터가 각자 한 방향으로만 움직여 O(N)에 끝낸다.

단계:
1) lo=0, 현재 윈도우 합 cur=0, 정답 best=0 으로 초기화한다.
2) hi를 0부터 끝까지 옮기며 amounts[hi]를 cur에 더한다.
3) cur > limit 인 동안 amounts[lo]를 빼고 lo를 1 늘려 합을 줄인다.
4) 이 시점의 윈도우 [lo, hi]는 합이 limit 이하이므로 길이 hi-lo+1 로 best를 갱신한다.
5) 끝까지 반복한 뒤 best를 반환한다. (단일 결제도 limit 초과 시 lo가 hi 다음으로 밀려 길이 0이 되어 자동 처리된다)

```python
def solution(amounts, limit):
    lo = 0
    cur = 0
    best = 0
    for hi in range(len(amounts)):
        cur += amounts[hi]
        while cur > limit:
            cur -= amounts[lo]
            lo += 1
        best = max(best, hi - lo + 1)
    return best
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(1)`
- ⚠️ **함정** 이 가변 윈도우 기법은 모든 원소가 양수일 때만 성립한다. 음수가 섞이면 합의 단조성이 깨져 투포인터로 풀 수 없다. 또한 단일 결제가 limit을 넘는 경우 while 루프가 lo를 hi+1까지 밀어 hi-lo+1 이 0이 되며, 이때 best가 0 미만으로 떨어지지 않는다(길이는 항상 0 이상)는 점을 이해해야 한다.

</details>

---

### 75. 의심 금액 정찰: 합이 정확히 target인 거래 묶음 개수  🟡 `Lv.2` `슬라이딩윈도우` `투포인터` `정확한합`

**문제**

이상거래 탐지 시스템이 양수 거래 금액 배열 amounts를 시간순으로 받는다. 연속된 거래 구간의 금액 합이 정확히 target 원이 되는 서로 다른 구간(시작·끝 위치가 다르면 다른 구간)의 개수를 반환하라.

입력: 양의 정수 배열 amounts, 정수 target
출력: 합이 정확히 target인 연속 구간의 개수(정수)

**제약**

1 ≤ len(amounts) ≤ 200,000
1 ≤ amounts[i] ≤ 1,000,000
1 ≤ target ≤ 1,000,000,000,000

**예시**

- 입력: `amounts = [1, 2, 1, 3, 2, 1], target = 3` → 출력: `4` — [1,2], [2,1](인덱스1~2), [3], [2,1](인덱스4~5) 네 구간의 합이 정확히 3이다.
- 입력: `amounts = [5, 5, 5], target = 5` → 출력: `3` — 단일 거래 [5]가 세 위치에 있어 각각 합 5를 만든다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 모든 거래 금액이 양수이므로 윈도우를 오른쪽으로 넓히면 합이 단조 증가하고, 왼쪽을 줄이면 단조 감소한다. 따라서 오른쪽 끝 hi마다 합이 target을 넘지 않을 때까지 왼쪽을 줄이고, 그 결과 합이 정확히 target이면 한 개를 센다. 양수 배열에서는 각 hi에 대해 합이 정확히 target인 시작점이 최대 하나뿐이라는 점이 핵심이다.

알고리즘 선택 이유: 정확한 합을 만드는 구간 개수 세기는 prefix-sum + 해시맵으로도 풀 수 있으나, 모든 원소가 양수면 단조성이 보장되어 추가 메모리 없이 투포인터 O(N)으로 더 간단히 풀린다.

단계:
1) lo=0, 윈도우 합 cur=0, 개수 count=0 으로 시작한다.
2) hi를 0부터 끝까지 옮기며 amounts[hi]를 cur에 더한다.
3) cur > target 이고 lo ≤ hi 인 동안 amounts[lo]를 빼고 lo를 늘려 합을 target 이하로 만든다.
4) 줄인 뒤 cur == target 이면 그 구간이 정확히 target이므로 count를 1 증가시킨다.
5) 끝까지 반복 후 count를 반환한다.

```python
def solution(amounts, target):
    lo = 0
    cur = 0
    count = 0
    for hi in range(len(amounts)):
        cur += amounts[hi]
        while cur > target and lo <= hi:
            cur -= amounts[lo]
            lo += 1
        if cur == target:
            count += 1
    return count
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(1)`
- ⚠️ **함정** 양수 배열에서만 '각 hi마다 정확히 target 구간이 최대 하나'라는 단조성이 성립한다. 0이나 음수가 섞이면 같은 hi에 대해 여러 시작점이 가능해져 이 풀이가 틀린다(그 경우 prefix-sum 해시맵 필요). 또한 while 조건에서 lo <= hi 를 빼먹으면 빈 윈도우에서 cur가 음수가 되어 오작동할 수 있다.

</details>

---

### 76. 가맹점 다양성 한도 내 최장 결제 구간  🟡 `Lv.2` `슬라이딩윈도우` `해시맵` `최장부분배열`

**문제**

고객의 카드 결제가 시간순으로 가맹점 ID 배열 merchants로 주어진다(merchants[i]는 i번째 결제의 가맹점 ID). 한 연속 구간 안에 서로 다른 가맹점이 최대 K곳까지만 등장하도록 할 때, 가능한 가장 긴 연속 결제 구간의 길이를 반환하라.

입력: 정수 배열 merchants, 정수 K
출력: 서로 다른 가맹점이 K개 이하인 가장 긴 연속 구간의 길이(정수)

**제약**

1 ≤ len(merchants) ≤ 200,000
1 ≤ merchants[i] ≤ 1,000,000,000
1 ≤ K ≤ len(merchants)

**예시**

- 입력: `merchants = [1, 2, 1, 3, 4, 2, 3], K = 2` → 출력: `3` — [1,2,1]은 서로 다른 가맹점이 {1,2} 2곳뿐이라 길이 3이며, 더 길게 늘리면 3번째 가맹점이 등장한다.
- 입력: `merchants = [7, 7, 7], K = 1` → 출력: `3` — 모두 같은 가맹점이라 서로 다른 가맹점은 1곳, K=1 한도 안에서 전체 길이 3이 가능하다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 윈도우 안 '서로 다른 가맹점 수'는 오른쪽으로 넓히면 늘거나 같고, 왼쪽을 줄이면 줄거나 같다. 이 단조성 덕분에 가변 슬라이딩 윈도우로 distinct 수가 K를 넘으면 왼쪽을 줄여 다시 K 이하로 맞출 수 있다. 각 가맹점의 등장 횟수를 해시맵으로 관리하면 윈도우에서 빠질 때 그 가맹점이 완전히 사라졌는지 O(1)에 판단할 수 있다.

알고리즘 선택 이유: '서로 다른 원소 K개 이하 최장 구간'은 빈도 카운트를 동반한 투포인터의 대표 문제다. 빈도 해시맵으로 distinct 개수를 추적하는 것이 핵심이다.

단계:
1) 빈도 해시맵 cnt, distinct=0, lo=0, best=0 으로 초기화한다.
2) hi를 옮기며 merchants[hi]의 빈도가 0에서 1이 되면 distinct를 1 늘리고 빈도를 증가시킨다.
3) distinct > K 인 동안 merchants[lo]의 빈도를 줄이고, 0이 되면 distinct를 1 줄인 뒤 lo를 늘린다.
4) 이 시점 윈도우는 distinct ≤ K 이므로 길이 hi-lo+1 로 best를 갱신한다.
5) 끝까지 반복 후 best를 반환한다.

```python
def solution(merchants, K):
    from collections import defaultdict
    cnt = defaultdict(int)
    lo = 0
    distinct = 0
    best = 0
    for hi in range(len(merchants)):
        if cnt[merchants[hi]] == 0:
            distinct += 1
        cnt[merchants[hi]] += 1
        while distinct > K:
            cnt[merchants[lo]] -= 1
            if cnt[merchants[lo]] == 0:
                distinct -= 1
            lo += 1
        best = max(best, hi - lo + 1)
    return best
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(N)`
- ⚠️ **함정** 윈도우에서 가맹점이 빠질 때 빈도가 0이 된 경우에만 distinct를 줄여야 한다. 빈도가 아직 남아 있는데 distinct를 줄이면 카운트가 어긋난다. 또한 distinct 증가는 '빈도가 0에서 1로 바뀔 때'만 해야지, 무조건 더하면 같은 가맹점을 중복으로 세게 된다.

</details>

---

### 77. 누적 손익에서 목표 손익을 낸 최단 거래 구간  🔴 `Lv.3` `투포인터` `prefix-sum` `해시맵` `음수포함`

**문제**

한 트레이더의 거래별 손익이 시간순 배열 profits로 주어진다. profits[i]는 i번째 거래의 손익(원)으로 이익이면 양수, 손실이면 음수일 수 있다. 연속된 거래 구간의 손익 합이 정확히 target이 되는 가장 짧은 구간의 길이를 반환하라. 그런 구간이 없으면 -1을 반환하라.

입력: 정수 배열 profits(음수 포함 가능), 정수 target
출력: 합이 정확히 target인 가장 짧은 연속 구간의 길이, 없으면 -1

**제약**

1 ≤ len(profits) ≤ 200,000
-1,000,000 ≤ profits[i] ≤ 1,000,000
-2,000,000,000 ≤ target ≤ 2,000,000,000

**예시**

- 입력: `profits = [1, 2, -1, 3, -2, 1], target = 4` → 출력: `3` — 누적합으로 보면 [2,-1,3] 구간 합이 4이며 길이 3, 합이 4인 더 짧은 구간은 없다.
- 입력: `profits = [2, -1, 2, 1, -3, 4], target = 3` → 출력: `2` — [2, 1](인덱스2~3) 합이 3으로 길이 2가 최단이다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 음수가 섞이면 윈도우 합의 단조성이 깨져 단순 투포인터로 풀 수 없다. 대신 누적합(prefix sum)을 쓴다. 구간 [j+1..i] 합이 target이라는 것은 prefix[i] - prefix[j] = target, 즉 prefix[j] = prefix[i] - target 을 만족하는 j가 존재한다는 뜻이다. 각 i에서 prefix[i]-target 값을 가진 이전 인덱스를 해시맵에서 즉시 찾으면 된다.

알고리즘 선택 이유: 음수 포함 배열에서 '정확한 합' 구간을 찾는 문제는 prefix-sum과 해시맵 조합이 정석이다. 최단 길이를 원하므로, 각 누적합 값에 대해 가장 최근(가장 큰) 인덱스를 저장해야 i와의 거리가 최소가 된다.

단계:
1) 해시맵 prefix에 {0: -1}을 넣는다(거래 0개 시점, 누적합 0, 인덱스 -1).
2) cur(누적합)=0, best=None 으로 시작한다.
3) i마다 cur에 profits[i]를 더하고, need = cur - target 을 계산한다.
4) need가 prefix에 있으면 구간 길이 i - prefix[need] 로 best를 최소 갱신한다.
5) prefix[cur]를 현재 인덱스 i로 갱신한다(최단 길이를 위해 항상 최신 인덱스로 덮어쓴다).
6) 끝까지 본 뒤 best가 있으면 그 값, 없으면 -1을 반환한다.

```python
def solution(profits, target):
    prefix = {0: -1}
    cur = 0
    best = None
    for i, v in enumerate(profits):
        cur += v
        need = cur - target
        if need in prefix:
            length = i - prefix[need]
            if best is None or length < best:
                best = length
        prefix[cur] = i
    return best if best is not None else -1
```

- ⏱️ 시간 `O(N)` · 💾 공간 `O(N)`
- ⚠️ **함정** 최단 구간을 찾을 때는 같은 누적합 값에 대해 '가장 최근' 인덱스를 저장해야 하므로 prefix[cur]를 항상 덮어써야 한다(최장 구간 문제라면 반대로 최초 인덱스를 보존해야 함 — 둘을 혼동하기 쉽다). 또한 {0: -1} 초기화를 빼먹으면 배열 맨 앞부터 시작하는 구간을 놓친다. 음수가 있으므로 양수 전용 투포인터로 풀려는 시도는 틀린다.

</details>

---

### 78. 예산 내 매수·매도 호가 조합 개수  🔴 `Lv.3` `투포인터` `정렬배열` `쌍개수세기`

**문제**

두 종목 A와 B의 후보 매수 호가가 각각 정수 배열 buyA, buyB로 주어진다. A에서 가격 하나, B에서 가격 하나를 골라 두 가격의 합이 예산 budget 이하가 되는 (A 가격, B 가격) 조합의 개수를 구하라. 같은 가격이 여러 번 등장하면 각각을 다른 후보로 센다.

입력: 정수 배열 buyA, 정수 배열 buyB, 정수 budget
출력: 합이 budget 이하인 (A, B) 쌍의 개수(정수)

**제약**

1 ≤ len(buyA), len(buyB) ≤ 200,000
1 ≤ buyA[i], buyB[i] ≤ 1,000,000,000
2 ≤ budget ≤ 2,000,000,000
입력 배열은 정렬되어 있지 않을 수 있다.

**예시**

- 입력: `buyA = [1, 5, 9], buyB = [2, 4, 8], budget = 10` → 출력: `5` — (1,2),(1,4),(1,8),(5,2),(5,4) 다섯 쌍만 합이 10 이하이고 나머지는 초과한다.
- 입력: `buyA = [3], buyB = [3, 3, 3], budget = 5` → 출력: `0` — 3+3=6 > 5 이라 어떤 조합도 예산을 넘는다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: A의 한 가격 a에 대해 a + b ≤ budget 을 만족하는 B의 가격 b 개수를 일일이 세면 O(N*M)이다. 하지만 B를 정렬해 두면, a가 커질수록 허용되는 b의 상한은 작아진다. 즉 A를 오름차순으로 보면 B에서 허용되는 경계 포인터는 한 방향(왼쪽)으로만 이동한다. 이 단조성을 이용해 두 배열에 걸친 투포인터로 O(N+M)에 센다.

알고리즘 선택 이유: 두 정렬 배열 사이에서 합 조건을 만족하는 쌍의 '개수'를 세는 것은 투포인터의 응용 형태다. A를 오름차순으로 훑으며 B의 경계 포인터 j를 결코 되돌리지 않으므로 전체가 선형이다.

단계:
1) buyA와 buyB를 각각 오름차순 정렬한다.
2) j를 buyB의 마지막 인덱스로 둔다(현재까지 허용 가능한 b의 상한 위치).
3) buyA를 오름차순으로 하나씩 a로 본다. a가 커졌으므로 a + buyB[j] > budget 인 동안 j를 왼쪽으로 줄인다.
4) 이제 buyB의 0..j 까지가 모두 a와 합이 budget 이하이므로 (j+1)개를 count에 더한다.
5) 모든 a를 본 뒤 count를 반환한다.

```python
def solution(buyA, buyB, budget):
    A = sorted(buyA)
    B = sorted(buyB)
    j = len(B) - 1
    count = 0
    for a in A:
        while j >= 0 and a + B[j] > budget:
            j -= 1
        count += (j + 1)
    return count
```

- ⏱️ 시간 `O(N log N + M log M)` · 💾 공간 `O(1) (정렬 제외, 추가 자료구조 없음)`
- ⚠️ **함정** A를 반드시 오름차순으로 순회해야 j 포인터가 한 방향으로만 움직인다는 단조성이 성립한다. A가 커지는 동안 j는 절대 다시 늘리지 않는다 — j를 매 a마다 끝으로 되돌리면 O(N*M)이 되어 의미가 없다. 또한 입력이 정렬되어 있지 않을 수 있으므로 정렬을 빼먹으면 오답이 된다. 개수를 더할 때 인덱스 j까지 포함이므로 j+1개임에 주의.

</details>

---
