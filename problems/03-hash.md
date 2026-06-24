# 해시·맵

> 문제 9개 · 🟢 Lv.1 3 · 🟡 Lv.2 3 · 🔴 Lv.3 3

[← 목차로](../README.md)

---

### 20. 목표 금액을 만드는 두 거래  🟢 `Lv.1` `해시맵` `두 수의 합` `투포인터 대안`

**문제**

한 고객의 하루치 거래 금액 목록 transactions가 주어진다. 이 중 서로 다른 두 건의 거래 금액을 합쳐서 정확히 target 원이 되는 경우를 찾아, 그 두 거래의 인덱스를 [작은 인덱스, 큰 인덱스] 순서로 반환하라. 가장 먼저 조건을 만족시키는(두 번째 거래의 인덱스가 가장 작은) 한 쌍을 반환하면 된다. 답이 없으면 [-1, -1]을 반환한다. 정답이 존재한다면 유일하다고 가정한다.

**제약**

2 <= len(transactions) <= 100000, 1 <= transactions[i] <= 10^9, 2 <= target <= 2*10^9. 한 거래를 두 번 사용할 수 없다.

**예시**

- 입력: `transactions = [10000, 25000, 30000, 15000], target = 40000` → 출력: `[0, 2]` — transactions[0]=10000 와 transactions[2]=30000 의 합이 40000이며, 이보다 앞서 완성되는 쌍은 없다.
- 입력: `transactions = [5000, 5000], target = 10000` → 출력: `[0, 1]` — 같은 값 5000이 두 번 있어 인덱스 0과 1의 합이 10000이 된다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 각 거래 amount에 대해 'target - amount'(보수)가 이미 지나온 거래들 중에 있는지만 알면 된다. 모든 쌍을 이중 반복으로 검사하면 O(n^2)이라 거래가 10만 건이면 느리다. 대신 '값 -> 인덱스' 해시맵을 쓰면 보수 존재 여부를 O(1)에 확인할 수 있다.

알고리즘 선택 이유: 해시맵은 '특정 값이 앞에 등장했는가'를 평균 O(1)에 답하므로, 합이 target이 되는 짝을 한 번의 순회로 찾을 수 있다.

단계:
1) 빈 딕셔너리 seen을 만든다 (key=거래금액, value=그 금액이 처음 나온 인덱스).
2) transactions를 인덱스 i와 함께 앞에서부터 순회한다.
3) 현재 금액 amount의 보수 complement = target - amount 를 계산한다.
4) complement가 seen에 있으면 [seen[complement], i]를 즉시 반환한다. seen에 저장된 인덱스는 i보다 항상 작으므로 순서가 보장된다.
5) 없으면 seen[amount] = i 로 기록하고 다음으로 넘어간다.
6) 끝까지 못 찾으면 [-1, -1].

```python
def solution(transactions, target):
    seen = {}
    for i, amount in enumerate(transactions):
        complement = target - amount
        if complement in seen:
            return [seen[complement], i]
        seen[amount] = i
    return [-1, -1]
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(n)`
- ⚠️ **함정** 같은 거래를 두 번 쓰지 않도록, 현재 원소를 seen에 넣기 '전에' 보수를 검사해야 한다. 먼저 넣고 검사하면 target이 짝수일 때 자기 자신과 더해 잘못된 답이 나온다. 또 보수 검사 순서 때문에 seen의 인덱스가 항상 i보다 작다는 점을 이용해 정렬을 생략할 수 있다.

</details>

---

### 21. 최다 결제 가맹점 찾기  🟢 `Lv.1` `해시맵` `빈도수` `Counter` `최빈값`

**문제**

카드 승인 내역에 등장한 가맹점 이름 목록 merchants가 주어진다. 가장 많이 결제한(가장 자주 등장한) 가맹점 이름을 반환하라. 최다 횟수가 같은 가맹점이 여럿이면 이름이 사전순으로 가장 앞서는 것을 반환한다.

**제약**

1 <= len(merchants) <= 100000, 각 이름은 길이 1~20의 문자열(한글/영문/숫자).

**예시**

- 입력: `merchants = ["스타벅스", "배달의민족", "스타벅스", "쿠팡", "배달의민족", "스타벅스"]` → 출력: `"스타벅스"` — 스타벅스가 3회로 배달의민족(2회), 쿠팡(1회)보다 많다.
- 입력: `merchants = ["A", "B", "A", "B"]` → 출력: `"A"` — A와 B가 각 2회로 동률이라 사전순으로 앞서는 'A'를 반환한다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '각 가맹점이 몇 번 나왔는가'는 전형적인 빈도수 집계 문제다. 해시맵(딕셔너리)에 이름을 key, 등장 횟수를 value로 누적하면 한 번의 순회로 모든 빈도를 셀 수 있다.

알고리즘 선택 이유: 정렬 후 세는 방식은 O(n log n)이지만, 해시맵 집계는 O(n)이다. 동률 처리는 최댓값을 먼저 구한 뒤 후보들만 사전순 정렬하면 간단하다.

단계:
1) collections.Counter로 merchants의 빈도를 한 번에 센다.
2) 가장 큰 등장 횟수 max_count를 구한다.
3) 빈도가 max_count와 같은 가맹점 이름만 모아 candidates 리스트를 만든다.
4) candidates를 사전순으로 정렬한 뒤 첫 번째를 반환한다. (후보가 하나면 그대로 반환된다.)

```python
from collections import Counter

def solution(merchants):
    cnt = Counter(merchants)
    max_count = max(cnt.values())
    candidates = sorted(name for name, c in cnt.items() if c == max_count)
    return candidates[0]
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(k) (k는 서로 다른 가맹점 수)`
- ⚠️ **함정** 동률 처리를 빼먹고 max(cnt, key=cnt.get)만 쓰면, 딕셔너리 순서에 따라 사전순 우선이 아닌 임의의 동률 후보가 반환될 수 있다. 반드시 동률일 때 사전순 규칙을 명시적으로 적용해야 한다.

</details>

---

### 22. 중복 거래 탐지  🟢 `Lv.1` `해시셋` `중복 탐지` `튜플 키`

**문제**

결제 시스템에서 동일한 (카드번호, 금액, 시각) 조합이 두 번 이상 들어오면 중복 승인(이중 청구) 위험이 있다. 거래 목록 transactions가 주어지며 각 원소는 [카드번호, 금액, 시각] 형태의 문자열 리스트다. 세 값이 모두 같은 거래가 한 번이라도 중복으로 등장하면 1을, 모든 거래가 서로 다르면 0을 반환하라.

**제약**

1 <= len(transactions) <= 200000, 각 원소는 길이 3의 문자열 리스트, 각 문자열 길이 1~20.

**예시**

- 입력: `transactions = [["1001","20000","1430"], ["1002","5000","0900"], ["1001","20000","1430"]]` → 출력: `1` — 첫 번째와 세 번째 거래가 (카드번호, 금액, 시각)이 완전히 동일해 중복이다.
- 입력: `transactions = [["1001","20000","1430"], ["1002","5000","0900"]]` → 출력: `0` — 두 거래의 조합이 서로 달라 중복이 없다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 중복 여부 판단은 '이미 본 적 있는 조합인가'를 빠르게 확인하는 문제다. 리스트는 해시 불가능하지만 튜플로 바꾸면 해시셋에 넣을 수 있다.

알고리즘 선택 이유: 모든 거래 쌍을 비교하면 O(n^2)이지만, 해시셋을 쓰면 각 거래를 한 번씩 보며 평균 O(1)에 중복을 확인해 전체 O(n)이다.

단계:
1) 빈 집합 seen을 만든다.
2) 각 거래 t에 대해 (t[0], t[1], t[2]) 튜플 key를 만든다.
3) key가 이미 seen에 있으면 중복이므로 즉시 1을 반환한다.
4) 없으면 seen에 key를 추가한다.
5) 끝까지 중복이 없으면 0을 반환한다.

```python
def solution(transactions):
    seen = set()
    for t in transactions:
        key = (t[0], t[1], t[2])
        if key in seen:
            return 1
        seen.add(key)
    return 0
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(n)`
- ⚠️ **함정** 리스트를 그대로 집합에 넣으려 하면 'unhashable type: list' 오류가 난다. 반드시 튜플로 변환해야 한다. 또 세 필드 중 일부만 키로 쓰면(예: 금액만) 중복 판정이 너무 느슨해진다 — 문제에서 요구한 세 값 전부를 키로 묶어야 한다.

</details>

---

### 23. 계좌 별칭 애너그램 개수  🟡 `Lv.2` `해시맵` `애너그램` `문자 빈도`

**문제**

내부 시스템에서 같은 계좌의 별칭은 글자 구성이 동일하고 순서만 다른 '애너그램' 형태로 저장된다. 별칭 후보 목록 names와 기준 별칭 target이 주어질 때, target과 애너그램 관계(글자 구성이 완전히 같음)인 후보가 names 안에 몇 개 있는지 반환하라. target 자신이 names에 포함되어 있다면 그것도 센다.

**제약**

1 <= len(names) <= 50000, 1 <= len(names[i]), len(target) <= 30, 모든 문자열은 영소문자.

**예시**

- 입력: `names = ["abc", "bca", "cab", "abd"], target = "cba"` → 출력: `3` — abc, bca, cab은 모두 a,b,c로 구성되어 cba의 애너그램이지만 abd는 d가 있어 아니다.
- 입력: `names = ["save", "aves", "vase"], target = "saev"` → 출력: `3` — 세 후보 모두 a,e,s,v로 구성되어 saev와 글자 구성이 같다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 두 문자열이 애너그램인지 판단하려면 '글자 구성이 같은가'만 보면 된다. 글자 구성을 하나의 정규화된 키로 표현하면 비교가 쉬워진다. 정렬한 문자열(예: 'cba' -> 'abc')이나 문자 빈도 카운트가 그 키가 된다.

알고리즘 선택 이유: 매 후보마다 target과 직접 글자수를 비교해도 되지만, target의 시그니처(정렬 문자열)를 한 번만 만들어 두고 각 후보의 시그니처와 비교하면 코드가 간결하고 빠르다. 문자열 길이가 짧아(<=30) 정렬 비용이 작다.

단계:
1) target을 정렬한 문자열 시그니처 t를 만든다 (예: tuple(sorted(target))).
2) count = 0 으로 시작한다.
3) names의 각 후보 n에 대해 정렬 시그니처를 만들어 t와 같으면 count를 1 늘린다.
4) count를 반환한다.

```python
def solution(names, target):
    def sig(s):
        return tuple(sorted(s))
    t = sig(target)
    count = 0
    for n in names:
        if sig(n) == t:
            count += 1
    return count
```

- ⏱️ 시간 `O(n * m log m) (m은 문자열 길이)` · 💾 공간 `O(m)`
- ⚠️ **함정** 길이가 다르면 절대 애너그램이 아닌데, 길이 체크 없이 글자 카운트만 비교하면 한쪽이 다른 쪽의 부분집합일 때 오답이 날 수 있다. 정렬 시그니처를 쓰면 길이까지 자연히 반영되어 안전하다. 또 Counter로 비교할 때는 빈도가 0인 글자 처리에 주의해야 한다.

</details>

---

### 24. 동일 구성 계좌 그룹핑  🟡 `Lv.2` `해시맵` `애너그램 그룹` `defaultdict`

**문제**

여러 지점에서 등록된 계좌 코드 문자열 목록 accounts가 주어진다. 글자 구성이 같은(애너그램 관계인) 코드끼리는 같은 실계좌를 가리킨다고 본다. 글자 구성이 같은 코드들을 한 그룹으로 묶어 반환하라. 각 그룹 내부의 코드는 사전순으로 정렬하고, 그룹들 전체도 (각 그룹의 정렬된 리스트 기준) 사전순으로 정렬해 반환한다.

**제약**

1 <= len(accounts) <= 50000, 1 <= len(accounts[i]) <= 30, 영소문자. 같은 코드 문자열이 중복되어 들어올 수 있다.

**예시**

- 입력: `accounts = ["eat", "tea", "tan", "ate", "nat", "bat"]` → 출력: `[["ate", "eat", "tea"], ["bat"], ["nat", "tan"]]` — eat/tea/ate는 a,e,t로 같은 그룹, tan/nat은 a,n,t 그룹, bat은 단독 그룹이다. 각 그룹 내·외부 모두 사전순으로 정렬되었다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 애너그램 그룹핑은 '같은 정규화 키를 가진 것끼리 모으기' 문제다. 각 코드의 글자를 정렬한 문자열을 키로 삼으면 애너그램끼리 같은 키를 가진다.

알고리즘 선택 이유: 해시맵(키 -> 리스트)에 한 번의 순회로 모든 코드를 적절한 그룹에 넣을 수 있어 O(n * m log m)이다. defaultdict(list)를 쓰면 키 존재 여부를 따로 확인하지 않아도 된다.

단계:
1) defaultdict(list) groups를 만든다.
2) 각 코드 acc에 대해 sorted된 문자열을 join한 key를 만들고 groups[key].append(acc).
3) 모든 그룹을 순회하며 각 그룹 리스트를 사전순 정렬해 결과 리스트에 담는다.
4) 결과 리스트 자체를 사전순 정렬해 반환한다. (출력 순서를 결정적으로 만들기 위함.)

```python
from collections import defaultdict

def solution(accounts):
    groups = defaultdict(list)
    for acc in accounts:
        key = "".join(sorted(acc))
        groups[key].append(acc)
    result = [sorted(members) for members in groups.values()]
    result.sort()
    return result
```

- ⏱️ 시간 `O(n * m log m)` · 💾 공간 `O(n * m)`
- ⚠️ **함정** 파이썬 딕셔너리 순회 순서는 삽입 순서라 입력에 따라 그룹 순서가 달라진다. 채점이 순서를 따진다면 반드시 그룹 내부와 그룹 전체를 정렬해 결정적인 출력으로 만들어야 한다. 또 정렬 키를 tuple로 두면 같은 그룹이어도 join 문자열과 혼용 시 비교가 꼬일 수 있으니 키 표현을 일관되게 유지한다.

</details>

---

### 25. 첫 일회성 거래 위치  🟡 `Lv.2` `해시맵` `빈도수` `두 번 순회`

**문제**

고객의 거래 금액 목록 transactions가 주어진다. 목록 전체에서 딱 한 번만 등장하는(반복되지 않는) 금액 중, 가장 앞에 나오는 거래의 인덱스를 반환하라. 그런 거래가 하나도 없으면 -1을 반환한다.

**제약**

1 <= len(transactions) <= 200000, 1 <= transactions[i] <= 10^9.

**예시**

- 입력: `transactions = [100, 200, 100, 300, 200, 400]` → 출력: `3` — 100과 200은 두 번씩 나오고, 한 번만 나오는 값 중 가장 앞선 것은 인덱스 3의 300이다(400도 1회지만 더 뒤).
- 입력: `transactions = [5, 5, 5]` → 출력: `-1` — 모든 값이 반복되어 일회성 거래가 없다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '한 번만 등장하는 첫 원소'를 찾으려면 각 값의 전체 등장 횟수를 먼저 알아야 한다. 한 번 순회로는 뒤에 또 나올지 알 수 없으므로 빈도를 먼저 집계하고, 다시 앞에서부터 순회하며 빈도가 1인 첫 값을 찾는다.

알고리즘 선택 이유: 해시맵으로 빈도를 O(n)에 집계한 뒤, 원래 순서대로 다시 한 번 순회하면 '가장 앞선 일회성'을 O(n)에 찾을 수 있다. 정렬은 순서를 깨뜨리므로 쓰면 안 된다.

단계:
1) Counter로 transactions의 각 금액 빈도를 센다.
2) transactions를 인덱스 i와 함께 앞에서부터 순회한다.
3) 현재 값의 빈도가 1이면 그 i를 즉시 반환한다.
4) 끝까지 빈도 1인 값이 없으면 -1을 반환한다.

```python
from collections import Counter

def solution(transactions):
    cnt = Counter(transactions)
    for i, t in enumerate(transactions):
        if cnt[t] == 1:
            return i
    return -1
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(n)`
- ⚠️ **함정** 빈도를 집계하면서 동시에 첫 일회성을 찾으려 하면, 아직 뒤에 같은 값이 나올지 몰라 잘못 판단한다. 반드시 '집계 -> 다시 순회' 두 단계로 분리해야 한다. 또 값(value)이 아니라 인덱스를 반환해야 함에 주의한다.

</details>

---

### 26. 가장 긴 연속 거래일 구간  🔴 `Lv.3` `해시셋` `최장 연속 수열` `O(n)`

**문제**

한 계좌에 거래가 발생한 날짜들이 정수 days 배열로 주어진다(같은 날 여러 거래가 있어도 날짜는 한 번만 의미를 가진다). 날짜가 1씩 연속으로 이어지는 가장 긴 구간의 길이를 반환하라. 예를 들어 1,2,3,4가 모두 있으면 길이 4다. days가 비어있지 않다고 가정하지 않으며, 비면 0을 반환한다.

**제약**

0 <= len(days) <= 200000, -10^9 <= days[i] <= 10^9. 중복 날짜가 있을 수 있다.

**예시**

- 입력: `days = [100, 4, 200, 1, 3, 2]` → 출력: `4` — 1,2,3,4가 연속이라 길이 4이고, 100과 200은 고립되어 각 길이 1이다.
- 입력: `days = [10, 5, 12, 11, 6, 13]` → 출력: `4` — 10,11,12,13이 연속이라 길이 4, 5,6은 길이 2라서 최댓값은 4다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 정렬하면 O(n log n)에 풀리지만, 해시셋을 쓰면 O(n)에 가능하다. 핵심은 '연속 구간의 시작점에서만 길이를 세는 것'이다. 어떤 값 d가 구간의 시작이려면 d-1이 집합에 없어야 한다.

알고리즘 선택 이유: 집합 멤버십 검사가 평균 O(1)이라, 각 시작점에서 d+1, d+2... 를 따라가며 길이를 잰다. 시작점에서만 확장하므로 각 원소는 전체에서 한 번씩만 방문되어 총 O(n)이 보장된다.

단계:
1) days를 집합 s로 만든다(중복 제거 + O(1) 조회).
2) best = 0 으로 시작한다.
3) s의 각 원소 d에 대해, d-1이 s에 없을 때만(즉 d가 구간 시작일 때) 처리한다.
4) cur = d 에서 시작해 cur+1이 s에 있는 동안 cur를 늘리며 length를 센다.
5) best를 length와 비교해 갱신한다.
6) 모든 처리 후 best를 반환한다(빈 입력이면 0).

```python
def solution(days):
    s = set(days)
    best = 0
    for d in s:
        if d - 1 not in s:
            cur = d
            length = 1
            while cur + 1 in s:
                cur += 1
                length += 1
            best = max(best, length)
    return best
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(n)`
- ⚠️ **함정** 시작점 조건(d-1 not in s)을 빼고 모든 원소에서 while로 확장하면, 같은 구간을 여러 번 훑어 최악 O(n^2)이 된다. 또 days를 그대로 순회하지 말고 집합으로 순회해야 중복 날짜로 인한 불필요한 반복을 막는다. 빈 입력에서 best=0 초기화로 안전하게 0을 반환하는지 확인한다.

</details>

---

### 27. 균형 송금 구간 개수  🔴 `Lv.3` `해시맵` `누적합` `부분배열 합` `prefix sum`

**문제**

계좌의 일별 잔액 증감(입금은 양수, 출금은 음수)이 정수 배열 deltas로 주어진다. 연속한 며칠 구간의 증감 합이 정확히 target이 되는 '구간'의 개수를 반환하라. 시작일과 종료일이 다른 두 구간은 합이 같아도 별개로 센다.

**제약**

1 <= len(deltas) <= 200000, -10^4 <= deltas[i] <= 10^4, -10^9 <= target <= 10^9.

**예시**

- 입력: `deltas = [1, 1, 1], target = 2` → 출력: `2` — 인덱스 [0,1] 구간 합 2, [1,2] 구간 합 2로 두 개다.
- 입력: `deltas = [3, 4, 7, 2, -3, 1, 4, 2], target = 7` → 출력: `4` — 합이 7인 연속 구간이 [3,4],[7],[7,2,-3,1],[1,4,2] 처럼 정확히 4개 존재한다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 연속 구간 [i..j]의 합은 누적합(prefix)을 쓰면 prefix[j] - prefix[i-1]로 표현된다. 이 값이 target이라는 것은 prefix[j] - prefix[i-1] = target, 즉 '현재 누적합 - target' 값이 이전에 몇 번 등장했는가와 같다.

알고리즘 선택 이유: 모든 구간을 직접 더하면 O(n^2)이다. 대신 '누적합 값 -> 등장 횟수' 해시맵을 유지하면, 각 위치에서 (현재 누적합 - target)이 과거에 나온 횟수만큼 새로운 유효 구간이 끝난다. 한 번의 순회로 O(n)에 센다.

단계:
1) prefix=0, count=0, seen=defaultdict(int)로 시작하고 seen[0]=1로 둔다(빈 접두 구간 = 시작 전 상태).
2) deltas를 순회하며 prefix에 현재 값을 더한다.
3) count += seen[prefix - target] : 현재 위치에서 끝나며 합이 target인 구간 수를 더한다.
4) seen[prefix] += 1 로 현재 누적합 등장 횟수를 갱신한다.
5) 순회가 끝나면 count를 반환한다.

```python
from collections import defaultdict

def solution(deltas, target):
    prefix = 0
    count = 0
    seen = defaultdict(int)
    seen[0] = 1
    for d in deltas:
        prefix += d
        count += seen[prefix - target]
        seen[prefix] += 1
    return count
```

- ⏱️ 시간 `O(n)` · 💾 공간 `O(n)`
- ⚠️ **함정** seen[0]=1 초기화를 빼먹으면, 배열 맨 앞부터 시작해 합이 target이 되는 구간을 누락한다. 또 'seen 갱신을 count 계산보다 먼저' 하면 길이 0짜리 구간(자기 자신)을 잘못 세므로, 반드시 count를 먼저 더한 뒤 seen[prefix]를 갱신해야 한다. 음수 증감이 있어 슬라이딩 윈도우(투포인터)로는 풀 수 없고 누적합+해시가 정석이다.

</details>

---

### 28. 실시간 시세 LRU 캐시  🔴 `Lv.3` `해시맵` `LRU 캐시` `OrderedDict` `자료구조 설계`

**문제**

증권 시세 서버는 종목별 현재가를 용량 capacity개까지만 캐시한다. operations에 연산이 순서대로 주어진다. 각 연산은 ["put", 종목코드, 가격] 또는 ["get", 종목코드] 형태다. put은 해당 종목 가격을 캐시에 저장(이미 있으면 갱신)하고, 캐시가 가득 차 새 종목이 들어오면 '가장 오래 사용되지 않은(Least Recently Used)' 종목을 내보낸다. get은 캐시에 있으면 그 가격을 반환하고 없으면 -1을 반환한다. get/put 모두 해당 종목을 '최근 사용'으로 만든다. 모든 get 연산의 반환값을 순서대로 담은 리스트를 반환하라.

**제약**

1 <= capacity <= 100000, 1 <= len(operations) <= 200000, 가격은 1 이상 10^9 이하의 정수, 종목코드는 문자열.

**예시**

- 입력: `capacity = 2, operations = [["put","005930",70000], ["put","000660",120000], ["get","005930"], ["put","035720",55000], ["get","000660"], ["put","005380",180000], ["get","000660"], ["get","035720"], ["get","005380"]]` → 출력: `[70000, -1, -1, 55000, 180000]` — 순서대로: get 005930=70000(이때 005930이 최신, 000660이 가장 오래됨) -> put 035720 시 용량 초과로 000660 퇴출 -> get 000660=-1 -> put 005380 시 005930 퇴출(남은 항목은 035720,005380) -> get 000660=-1(이미 퇴출됨) -> get 035720=55000 -> get 005380=180000. get이 5번이므로 반환 리스트 길이도 5다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: LRU 캐시는 '키->값의 빠른 조회(해시맵)'와 '사용 순서 유지(순서 있는 구조)'를 동시에 만족해야 한다. 파이썬 OrderedDict는 두 가지를 모두 평균 O(1)에 제공한다(move_to_end, popitem).

알고리즘 선택 이유: 일반 dict는 삽입 순서만 보장하고 '최근 접근 순'으로 재정렬이 어렵다. OrderedDict.move_to_end(key)로 접근한 키를 맨 뒤(최신)로 보내고, popitem(last=False)로 맨 앞(가장 오래된 것)을 제거하면 LRU 정책이 자연스럽게 구현된다.

단계:
1) cache = OrderedDict(), result = [] 준비.
2) put이면: 이미 키가 있으면 move_to_end로 최신화한 뒤 값 갱신, 없으면 그냥 추가. 추가 후 len(cache) > capacity이면 popitem(last=False)로 가장 오래된 항목 퇴출.
3) get이면: 키가 있으면 move_to_end로 최신화하고 그 값을 result에 추가, 없으면 -1을 result에 추가.
4) 모든 연산 후 result 반환.

```python
from collections import OrderedDict

def solution(capacity, operations):
    cache = OrderedDict()
    result = []
    for op in operations:
        if op[0] == "put":
            key, val = op[1], op[2]
            if key in cache:
                cache.move_to_end(key)
            cache[key] = val
            if len(cache) > capacity:
                cache.popitem(last=False)
        else:  # get
            key = op[1]
            if key in cache:
                cache.move_to_end(key)
                result.append(cache[key])
            else:
                result.append(-1)
    return result
```

- ⏱️ 시간 `O(연산 수)` · 💾 공간 `O(capacity)`
- ⚠️ **함정** put으로 '기존 키를 갱신'할 때도 최근 사용으로 올려야 하는데 move_to_end를 빼먹으면 LRU 순서가 틀어진다. 또 get에서 키를 접근하면 반드시 최근 사용으로 갱신해야 하며, 이를 누락하면 퇴출 대상이 잘못 선정된다. popitem 기본값은 last=True(최신 제거)이므로 가장 오래된 것을 빼려면 반드시 last=False를 명시해야 한다. 반환 리스트 길이는 get 연산 수와 같아야 하며, 퇴출된 키를 다시 조회하면 -1이 나옴에 주의한다.

</details>

---
