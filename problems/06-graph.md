# BFS·DFS·그래프

> 문제 9개 · 🟢 Lv.1 3 · 🟡 Lv.2 4 · 🔴 Lv.3 2

[← 목차로](../README.md)

---

### 45. 송금 도달 가능성 판정  🟢 `Lv.1` `DFS` `BFS` `그래프탐색` `도달성`

**문제**

한 핀테크 송금 플랫폼에는 1번부터 n번까지 번호가 매겨진 계좌가 있다. 이 플랫폼의 송금 규약상 자금은 정해진 방향으로만 흐를 수 있다. transfers는 [a, b] 형태의 리스트로, 'a 계좌에서 b 계좌로 직접 송금이 가능함'을 의미하는 단방향 간선이다.

출발 계좌 start에서 시작해 0번 이상의 직접 송금을 거쳐 목표 계좌 target에 자금이 도달할 수 있는지 판정하라. start와 target이 같다면(0회 송금) 항상 도달 가능한 것으로 본다.

도달 가능하면 True, 불가능하면 False를 반환하는 solution(n, transfers, start, target) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ transfers의 길이 ≤ 200,000
- 각 간선 [a, b]: 1 ≤ a, b ≤ n, a ≠ b
- 1 ≤ start, target ≤ n
- 같은 간선이 중복될 수 있고, 자기 자신으로의 간선은 없다.

**예시**

- 입력: `n=5, transfers=[[1,2],[2,3],[3,4],[1,5]], start=1, target=4` → 출력: `True` — 1→2→3→4 경로로 자금이 흘러갈 수 있으므로 도달 가능하다.
- 입력: `n=5, transfers=[[1,2],[2,3],[3,4],[1,5]], start=5, target=4` → 출력: `False` — 5번 계좌에서 나가는 간선이 없어 어디로도 송금할 수 없으므로 도달 불가.
- 입력: `n=3, transfers=[], start=2, target=2` → 출력: `True` — start와 target이 같아 0회 송금이므로 항상 도달 가능하다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '자금이 흐를 수 있는가'는 곧 방향 그래프에서 start 정점으로부터 target 정점에 경로가 존재하는가의 문제다. 이는 그래프 탐색(DFS 또는 BFS)의 가장 기본적인 도달성 문제다.

알고리즘 선택 이유: 단순히 '도달 가능 여부'만 묻고 경로의 길이는 묻지 않으므로 DFS든 BFS든 무방하다. 방문 표시(visited)로 같은 정점을 두 번 방문하지 않게 하면 각 정점과 간선을 한 번씩만 보므로 O(n+E)에 끝난다.

단계:
1) 인접 리스트 graph를 만든다. transfers의 각 [a, b]에 대해 graph[a]에 b를 추가한다(단방향).
2) visited 배열을 만들고 start를 방문 처리한 뒤 스택(또는 큐)에 넣는다.
3) 스택에서 정점을 꺼내며, 그 정점이 target이면 즉시 True를 반환한다.
4) 아직 방문 안 한 인접 정점을 방문 처리하고 스택에 넣는다.
5) 스택이 빌 때까지 target을 못 만나면, start==target인 경우만 True(0회 송금), 그 외엔 False.

```python
from collections import defaultdict

def solution(n, transfers, start, target):
    graph = defaultdict(list)
    for a, b in transfers:
        graph[a].append(b)

    visited = [False] * (n + 1)
    stack = [start]
    visited[start] = True
    while stack:
        cur = stack.pop()
        if cur == target:
            return True
        for nxt in graph[cur]:
            if not visited[nxt]:
                visited[nxt] = True
                stack.append(nxt)
    return target == start
```

- ⏱️ 시간 `O(n + E) (E는 간선 수)` · 💾 공간 `O(n + E)`
- ⚠️ **함정** 송금은 단방향인데 무심코 양방향 간선으로 만들면 오답이 된다. 또한 start==target인 0회 송금 케이스를 True로 처리하는 것을 빠뜨리기 쉽다. visited를 큐/스택에 '넣을 때' 표시해야 하며, '꺼낼 때' 표시하면 같은 정점이 중복 push되어 비효율(최악의 경우 시간초과)이 발생한다.

</details>

---

### 46. 거래 네트워크의 분리된 그룹 수  🟢 `Lv.1` `연결요소` `DFS` `BFS` `Union-Find`

**문제**

한 은행의 사기 탐지 팀이 계좌 간 거래 관계를 분석한다. 계좌는 1번부터 n번까지 있고, links는 [a, b] 형태로 'a와 b 사이에 거래 관계가 있음'을 나타내는 양방향 관계다.

서로 거래 관계로 (직접 또는 간접적으로) 연결된 계좌들은 하나의 '거래 그룹'을 이룬다. 어떤 계좌와도 거래가 없는 계좌는 혼자서 하나의 그룹이다.

전체 거래 네트워크가 몇 개의 서로 분리된 거래 그룹으로 나뉘는지(연결요소의 개수) 반환하는 solution(n, links) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ links의 길이 ≤ 200,000
- 각 관계 [a, b]: 1 ≤ a, b ≤ n, a ≠ b
- 관계는 양방향이며 중복될 수 있다.

**예시**

- 입력: `n=6, links=[[1,2],[2,3],[4,5]]` → 출력: `3` — 그룹은 {1,2,3}, {4,5}, 그리고 거래가 없는 {6} 총 3개다.
- 입력: `n=4, links=[]` → 출력: `4` — 거래 관계가 하나도 없으므로 각 계좌가 단독 그룹이 되어 4개다.
- 입력: `n=1, links=[]` → 출력: `1` — 계좌가 하나뿐이고 거래도 없으므로 그룹은 1개다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '서로 연결된 계좌 묶음의 개수'는 무방향 그래프의 연결요소(connected component) 개수와 정확히 같다.

알고리즘 선택 이유: 연결요소 개수는 DFS/BFS로 미방문 정점에서 탐색을 시작한 횟수로도 셀 수 있지만, 여기서는 Union-Find(서로소 집합)를 쓴다. 간선을 합치며 묶고 마지막에 서로 다른 루트의 개수를 세면 되어 구현이 짧고, 경로 압축을 쓰면 거의 O(α(n))로 매우 빠르다.

단계:
1) parent 배열을 자기 자신으로 초기화한다(각 계좌가 독립 집합).
2) find(x): 경로 압축을 적용하며 x가 속한 집합의 대표(루트)를 찾는다.
3) 각 link [a, b]에 대해 두 집합의 루트를 찾아 다르면 하나를 다른 쪽 밑으로 붙여 합친다(union).
4) 마지막에 1..n의 각 계좌에 대해 find로 루트를 구하고, 서로 다른 루트의 개수를 집합(set)으로 세어 반환한다.

```python
def solution(n, links):
    parent = list(range(n + 1))

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    for a, b in links:
        ra, rb = find(a), find(b)
        if ra != rb:
            parent[ra] = rb

    return len({find(i) for i in range(1, n + 1)})
```

- ⏱️ 시간 `O(n + E·α(n)) ≈ O(n + E)` · 💾 공간 `O(n)`
- ⚠️ **함정** 관계가 하나도 없는 고립 계좌(예: 6번)를 빠뜨려 세지 않는 실수가 흔하다. 반드시 1..n 모든 정점에 대해 루트를 세어야 한다. 또한 마지막에 parent[i]를 그대로 쓰면 안 되고 반드시 find(i)로 최종 루트를 구해야 한다(경로 압축이 모든 노드에 적용된 상태가 아닐 수 있음).

</details>

---

### 47. 제휴 ATM 클러스터 개수  🟢 `Lv.1` `섬개수` `격자BFS` `DFS` `연결요소`

**문제**

한 카드사가 도시를 격자 지도로 관리한다. grid는 0과 1로 이루어진 2차원 배열로, 1은 자사 제휴 ATM이 설치된 구역, 0은 ATM이 없는 구역을 의미한다.

상하좌우로 인접한 ATM 구역끼리는 하나의 '클러스터'로 묶인다(대각선은 인접으로 보지 않는다). 지도 전체에 ATM 클러스터가 몇 개 있는지 반환하는 solution(grid) 함수를 작성하라.

**제약**

- 1 ≤ grid의 행 수 R ≤ 1,000
- 1 ≤ grid의 열 수 C ≤ 1,000
- grid[i][j] ∈ {0, 1}
- 인접은 상하좌우 4방향만 고려한다.

**예시**

- 입력: `grid=[[1,1,0,0],[1,0,0,1],[0,0,1,1],[0,0,0,0]]` → 출력: `2` — 좌상단 {(0,0),(0,1),(1,0)} 한 덩어리와 우측 {(1,3),(2,2),(2,3)} 한 덩어리로 총 2개다.
- 입력: `grid=[[0,0],[0,0]]` → 출력: `0` — ATM(1)이 하나도 없으므로 클러스터는 0개다.
- 입력: `grid=[[1]]` → 출력: `1` — 칸이 하나뿐이고 ATM이 설치돼 있으므로 클러스터는 1개다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 격자에서 '상하좌우로 붙은 1들의 덩어리 수'는 전형적인 '섬의 개수' 문제이고, 본질은 그리드를 그래프로 본 연결요소 세기다.

알고리즘 선택 이유: 각 칸이 정점, 인접한 1끼리가 간선이다. 미방문 1을 만날 때마다 그 칸에서 BFS(또는 DFS)로 연결된 모든 1을 방문 처리하고 카운트를 1 늘린다. BFS를 쓰면 재귀 깊이 제한 걱정이 없어 1000x1000 같은 큰 격자에서도 안전하다.

단계:
1) visited 2차원 배열을 만든다.
2) 모든 칸을 순회하며, grid[i][j]==1이고 아직 방문 안 했으면 클러스터를 하나 발견한 것이므로 cnt를 1 늘린다.
3) 그 칸에서 BFS를 시작해, 상하좌우 인접 칸 중 격자 범위 안이고 값이 1이며 미방문인 칸을 큐에 넣고 방문 처리한다.
4) 큐가 빌 때까지 한 클러스터를 모두 표시한다.
5) 전체 순회가 끝나면 cnt를 반환한다.

```python
from collections import deque

def solution(grid):
    if not grid or not grid[0]:
        return 0
    R, C = len(grid), len(grid[0])
    visited = [[False] * C for _ in range(R)]
    cnt = 0
    for i in range(R):
        for j in range(C):
            if grid[i][j] == 1 and not visited[i][j]:
                cnt += 1
                q = deque([(i, j)])
                visited[i][j] = True
                while q:
                    x, y = q.popleft()
                    for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                        nx, ny = x + dx, y + dy
                        if 0 <= nx < R and 0 <= ny < C and grid[nx][ny] == 1 and not visited[nx][ny]:
                            visited[nx][ny] = True
                            q.append((nx, ny))
    return cnt
```

- ⏱️ 시간 `O(R·C)` · 💾 공간 `O(R·C)`
- ⚠️ **함정** 대각선을 인접으로 잘못 포함하면 클러스터가 합쳐져 오답이 된다. 큰 격자(1000x1000)에서 재귀 DFS를 쓰면 파이썬 재귀 한도에 걸려 RecursionError가 날 수 있으니 BFS(반복문)나 명시적 스택을 쓰는 편이 안전하다. 경계 검사(0<=nx<R, 0<=ny<C)를 인덱싱보다 먼저 해야 IndexError를 피한다.

</details>

---

### 48. 최소 송금 단계 찾기  🟡 `Lv.2` `BFS` `최단경로` `무가중치그래프`

**문제**

한 간편송금 앱에서는 사용자끼리 서로 친구로 연결되어 있으면 한 번에 송금할 수 있다. friends는 [a, b] 형태로 'a와 b가 서로 송금 가능한 친구 관계'임을 나타내는 양방향 관계다. 친구가 아닌 사이로 돈을 보내려면 중간 친구들을 거쳐 단계별로 전달해야 한다.

사용자 start의 돈이 사용자 target에게 도달하기까지 필요한 최소 송금 횟수를 구하라. 도달이 불가능하면 -1을 반환한다. start와 target이 같으면 0을 반환한다.

solution(n, friends, start, target) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ friends의 길이 ≤ 200,000
- 각 관계 [a, b]: 1 ≤ a, b ≤ n, a ≠ b (양방향)
- 1 ≤ start, target ≤ n

**예시**

- 입력: `n=6, friends=[[1,2],[2,3],[3,4],[1,4],[4,5]], start=1, target=5` → 출력: `2` — 1→4→5로 2번 송금이면 도달, 1→2→3→4→5(4번)보다 짧으므로 최소는 2.
- 입력: `n=4, friends=[[1,2],[3,4]], start=1, target=4` → 출력: `-1` — {1,2}와 {3,4}가 분리되어 어떤 경로로도 연결되지 않으므로 -1.
- 입력: `n=3, friends=[], start=2, target=2` → 출력: `0` — start와 target이 같으면 송금이 필요 없으므로 0이다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 모든 송금 한 번의 '비용'이 동일하게 1인 무가중치 그래프에서의 최단 거리 문제다. 가중치가 모두 같으므로 다익스트라까지 갈 필요 없이 BFS가 정확한 최단 거리를 보장한다.

알고리즘 선택 이유: BFS는 시작점에서 가까운 정점부터 순서대로 방문하므로, 어떤 정점을 처음 방문하는 순간의 거리가 곧 최단 거리다. 큐와 거리 배열만 있으면 된다.

단계:
1) 양방향 인접 리스트를 만든다(각 [a,b]에 대해 graph[a]에 b, graph[b]에 a 추가).
2) dist 배열을 -1(미방문)로 초기화하고 dist[start]=0, 큐에 start를 넣는다.
3) 큐에서 정점 cur를 꺼내 target이면 dist[cur]를 즉시 반환한다.
4) cur의 인접 정점 중 dist가 -1인 것은 dist[cur]+1로 갱신하고 큐에 넣는다.
5) 큐가 비도록 target에 도달 못 하면 -1을 반환한다(애초에 dist[target]이 -1이면 도달 불가).

```python
from collections import deque, defaultdict

def solution(n, friends, start, target):
    graph = defaultdict(list)
    for a, b in friends:
        graph[a].append(b)
        graph[b].append(a)

    dist = [-1] * (n + 1)
    dist[start] = 0
    q = deque([start])
    while q:
        cur = q.popleft()
        if cur == target:
            return dist[cur]
        for nxt in graph[cur]:
            if dist[nxt] == -1:
                dist[nxt] = dist[cur] + 1
                q.append(nxt)
    return dist[target]
```

- ⏱️ 시간 `O(n + E)` · 💾 공간 `O(n + E)`
- ⚠️ **함정** DFS로 최단 거리를 구하려 하면 안 된다 — DFS는 먼저 찾은 경로가 최단임을 보장하지 못한다. 무가중치 최단 경로는 반드시 BFS다. 또 visited 대신 dist==-1로 미방문을 판단하면 방문 표시와 거리 기록을 한 번에 처리할 수 있고, 큐에 넣는 시점에 dist를 채워야 같은 정점이 중복 삽입되지 않는다.

</details>

---

### 49. 순환 송금(자금 세탁) 탐지  🟡 `Lv.2` `사이클탐지` `방향그래프` `DFS` `3색칠`

**문제**

한 은행 컴플라이언스 시스템이 계좌 간 단방향 송금 흐름을 감시한다. transfers는 [a, b] 형태로 'a에서 b로 자금이 흐른다'는 방향 간선이다. 자금이 어떤 계좌들을 거쳐 결국 출발 계좌로 되돌아오는 순환 흐름이 존재하면 자금 세탁 의심 신호로 본다.

이 송금 네트워크에 방향 사이클이 하나라도 존재하면 True, 없으면 False를 반환하는 solution(n, transfers) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ transfers의 길이 ≤ 200,000
- 각 간선 [a, b]: 1 ≤ a, b ≤ n, a ≠ b (단방향)
- 같은 간선이 중복될 수 있다.

**예시**

- 입력: `n=4, transfers=[[1,2],[2,3],[3,1]]` → 출력: `True` — 1→2→3→1로 자금이 출발지로 되돌아오는 순환이 존재한다.
- 입력: `n=4, transfers=[[1,2],[2,3],[3,4]]` → 출력: `False` — 자금이 한 방향으로만 흘러 되돌아오는 경로가 없으므로 사이클이 없다.
- 입력: `n=3, transfers=[[1,2],[1,3],[2,3]]` → 출력: `False` — 1→3, 2→3으로 정점 3에 두 번 닿지만 되돌아오는 경로가 없어 사이클이 아니다(black 노드 오탐 방지 확인용).

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 방향 그래프의 사이클은 DFS 탐색 중 '현재 재귀 경로상에 있는 정점'으로 되돌아가는 간선(back edge)이 존재하는 것과 동치다.

알고리즘 선택 이유: 3색칠(white/gray/black) DFS가 표준 기법이다. white=미방문, gray=현재 탐색 경로상(아직 끝나지 않음), black=탐색 완료. gray 정점으로 향하는 간선을 만나면 그것이 back edge = 사이클이다. 단순 visited 한 개로는 '이미 끝난 정점'과 '경로상의 정점'을 구분하지 못해 오탐이 생기므로 3색이 필요하다.

구현 주의: n이 최대 100,000이라 일자형 그래프에서 재귀 DFS는 호출 깊이가 10만에 달해 sys.setrecursionlimit을 올려도 C 스택 한계로 죽을 수 있다. 따라서 명시적 스택을 쓴 반복형 DFS로 구현한다. 스택에 (정점, 다음 자식 인덱스)를 넣어 자식을 하나씩 진행하고, gray 자식을 만나면 즉시 사이클, 모든 자식을 다 본 정점은 black으로 칠한 뒤 스택에서 제거한다.

단계:
1) 인접 리스트를 만든다(단방향).
2) color 배열을 모두 0(white)으로 둔다.
3) white인 정점마다 명시적 스택으로 DFS를 시작한다. 스택 top의 다음 자식 v를 본다 — v가 gray면 True; v가 white면 gray로 칠하고 스택에 push; 자식을 다 본 정점은 black으로 칠하고 pop.
4) 하나라도 사이클을 만나면 True, 끝까지 못 만나면 False.

```python
from collections import defaultdict

def solution(n, transfers):
    graph = defaultdict(list)
    for a, b in transfers:
        graph[a].append(b)

    color = [0] * (n + 1)  # 0=white, 1=gray, 2=black
    for s in range(1, n + 1):
        if color[s] != 0:
            continue
        stack = [(s, 0)]
        color[s] = 1
        while stack:
            u, idx = stack[-1]
            if idx < len(graph[u]):
                stack[-1] = (u, idx + 1)
                v = graph[u][idx]
                if color[v] == 1:
                    return True
                if color[v] == 0:
                    color[v] = 1
                    stack.append((v, 0))
            else:
                color[u] = 2
                stack.pop()
    return False
```

- ⏱️ 시간 `O(n + E)` · 💾 공간 `O(n + E)`
- ⚠️ **함정** 방문 여부를 boolean 하나로만 관리하면 '이미 탐색을 끝낸(black) 정점'을 사이클로 오인한다. 예컨대 1→3, 2→3에서 3은 두 번 닿지만 사이클이 아니다 — 반드시 gray/black을 구분해야 한다. 또한 n이 10만까지 가므로 재귀 DFS는 일자형 그래프에서 스택 오버플로(RecursionError 또는 C 스택 세그폴트) 위험이 있어 명시적 스택의 반복형 DFS가 안전하다. 무방향 그래프의 사이클 탐지(부모 제외 방식)와 혼동하면 안 된다.

</details>

---

### 50. 정산 작업 처리 순서 결정  🟡 `Lv.2` `위상정렬` `DAG` `Kahn알고리즘` `의존성`

**문제**

한 증권사의 일일 마감 정산 시스템은 여러 정산 작업(1번~n번)을 처리한다. 일부 작업은 다른 작업이 끝나야만 시작할 수 있다. deps는 [a, b] 형태로 '작업 a가 작업 b보다 먼저 완료되어야 함'을 나타낸다.

모든 의존 관계를 지키면서 작업을 처리할 수 있는 하나의 순서를 배열로 반환하라. 단, 동시에 처리 가능한(선행 작업이 모두 끝난) 작업이 여러 개면 작업 번호가 작은 것을 먼저 처리한다. 만약 의존 관계에 모순(순환)이 있어 어떤 순서로도 처리할 수 없으면 빈 배열을 반환한다.

solution(n, deps) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ deps의 길이 ≤ 200,000
- 각 관계 [a, b]: 1 ≤ a, b ≤ n, a ≠ b
- 결과는 1..n 모든 작업 번호를 정확히 한 번씩 포함해야 한다.

**예시**

- 입력: `n=4, deps=[[1,2],[1,3],[3,4]]` → 출력: `[1, 2, 3, 4]` — 1을 끝내야 2,3 가능 → 둘 중 작은 2 먼저, 그다음 3, 3을 끝내야 4 가능.
- 입력: `n=3, deps=[[1,2],[2,3],[3,1]]` → 출력: `[]` — 1→2→3→1로 의존이 순환하여 시작 가능한 작업이 없으므로 처리 불가.
- 입력: `n=3, deps=[]` → 출력: `[1, 2, 3]` — 의존이 없으면 번호가 작은 순서대로 1,2,3이 처리된다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: '선행 조건을 지키는 처리 순서'는 방향 비순환 그래프(DAG)의 위상 정렬이다. 순환이 있으면 위상 정렬이 불가능하므로 그 사실로 모순도 함께 판정할 수 있다.

알고리즘 선택 이유: Kahn 알고리즘(진입차수 기반 BFS)을 쓴다. 진입차수 0인 작업은 선행 작업이 없어 바로 처리 가능하다. 처리할 때마다 그 작업이 가리키는 작업들의 진입차수를 1씩 줄이고, 0이 되면 처리 후보가 된다. '번호 작은 것 먼저' 요구사항은 일반 큐 대신 최소 힙(우선순위 큐)으로 후보를 관리하면 자연스럽게 만족된다.

단계:
1) 인접 리스트 graph와 진입차수 indeg를 만든다. [a,b]는 a→b이므로 graph[a]에 b 추가, indeg[b] += 1.
2) indeg가 0인 작업들을 최소 힙에 넣는다.
3) 힙에서 가장 작은 번호 u를 꺼내 결과에 추가한다.
4) u가 가리키는 v마다 indeg[v]를 1 줄이고, 0이 되면 힙에 넣는다.
5) 힙이 빌 때까지 반복. 결과 길이가 n이면 그 순서를 반환, 미만이면 순환이 남은 것이므로 빈 배열 반환.

```python
import heapq
from collections import defaultdict

def solution(n, deps):
    graph = defaultdict(list)
    indeg = [0] * (n + 1)
    for a, b in deps:
        graph[a].append(b)
        indeg[b] += 1

    heap = [i for i in range(1, n + 1) if indeg[i] == 0]
    heapq.heapify(heap)

    result = []
    while heap:
        u = heapq.heappop(heap)
        result.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                heapq.heappush(heap, v)

    return result if len(result) == n else []
```

- ⏱️ 시간 `O((n + E) log n) (최소 힙 사용)` · 💾 공간 `O(n + E)`
- ⚠️ **함정** 간선 방향을 반대로 해석해 indeg[a]를 늘리면 순서가 완전히 뒤집힌다([a,b]는 a가 먼저이므로 b의 진입차수가 는다). '번호 작은 것 먼저' 조건을 무시하고 일반 deque를 쓰면 의존 관계는 맞아도 채점에서 틀린 순서가 나온다. 마지막에 결과 길이가 n 미만이면 반드시 순환이 있다는 사실(사이클 판정)을 빠뜨리지 말 것.

</details>

---

### 51. 가장 큰 거래 커뮤니티의 규모  🟡 `Lv.2` `Union-Find` `연결요소` `집합크기` `DFS`

**문제**

한 P2P 투자 플랫폼이 회원 간 거래 관계를 분석한다. 회원은 1번~n번이고, links는 [a, b] 형태로 'a와 b가 서로 거래한 적이 있음'을 나타내는 양방향 관계다. 거래로 (직접·간접) 연결된 회원들은 하나의 '커뮤니티'를 이룬다.

전체 네트워크에서 가장 규모가 큰 커뮤니티에 속한 회원 수를 반환하는 solution(n, links) 함수를 작성하라. 거래가 전혀 없는 회원도 자기 자신만으로 크기 1인 커뮤니티다.

**제약**

- 1 ≤ n ≤ 200,000
- 0 ≤ links의 길이 ≤ 400,000
- 각 관계 [a, b]: 1 ≤ a, b ≤ n, a ≠ b (양방향)
- 관계는 중복될 수 있다.

**예시**

- 입력: `n=7, links=[[1,2],[2,3],[3,4],[5,6]]` → 출력: `4` — 커뮤니티는 {1,2,3,4}(크기4), {5,6}(크기2), {7}(크기1) → 최대 4.
- 입력: `n=3, links=[]` → 출력: `1` — 거래가 없어 모든 회원이 크기 1인 단독 커뮤니티이므로 최대도 1.
- 입력: `n=5, links=[[1,2],[2,1],[3,4]]` → 출력: `2` — [1,2]가 중복돼도 {1,2}는 크기 2이고 {3,4}도 2, {5}는 1 → 최대 2(중복 간선 처리 확인용).

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 각 커뮤니티는 무방향 그래프의 연결요소이고, '가장 큰 커뮤니티의 인원수'는 연결요소들의 크기 중 최댓값이다.

알고리즘 선택 이유: Union-Find에 집합 크기(size) 추적을 더하면 합칠 때마다 크기를 누적해 마지막에 한 번에 최댓값을 구할 수 있다. union by size(작은 집합을 큰 집합에 붙이기)와 경로 압축을 함께 쓰면 거의 선형 시간이다.

단계:
1) parent를 자기 자신으로, size를 모두 1로 초기화한다.
2) find(x): 경로 압축으로 루트를 찾는다.
3) 각 link [a,b]에 대해 두 루트를 찾아 다르면, 더 큰 쪽을 새 루트로 삼아 작은 쪽을 붙이고 size를 합산한다.
4) 모든 합치기가 끝난 뒤, 1..n의 각 회원에 대해 find(i)로 루트를 구하고 그 루트의 size 중 최댓값을 반환한다(거래 없는 회원은 size 1로 자연 포함).

```python
def solution(n, links):
    parent = list(range(n + 1))
    size = [1] * (n + 1)

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    for a, b in links:
        ra, rb = find(a), find(b)
        if ra != rb:
            if size[ra] < size[rb]:
                ra, rb = rb, ra
            parent[rb] = ra
            size[ra] += size[rb]

    return max(size[find(i)] for i in range(1, n + 1))
```

- ⏱️ 시간 `O(n + E·α(n)) ≈ O(n + E)` · 💾 공간 `O(n)`
- ⚠️ **함정** size를 루트가 아닌 노드에서 읽으면 잘못된 값을 본다 — 반드시 find로 루트를 구한 뒤 그 루트의 size를 봐야 한다. 또한 단순히 max(size)만 하면 합쳐지면서 갱신 안 된 옛 size가 섞일 수 있으니, size[find(i)] 형태로 현재 루트 기준 크기를 봐야 안전하다. 고립 회원(거래 0건)도 1로 세는 것을 잊지 말 것.

</details>

---

### 52. 정산 가능 여부와 처리 순서 동시 판정  🔴 `Lv.3` `위상정렬` `사이클탐지` `DAG` `Kahn알고리즘`

**문제**

한 카드사의 청산 시스템은 가맹점별 정산 작업(1번~n번)을 처리한다. 일부 작업은 자금 흐름상 다른 작업이 먼저 끝나야 시작할 수 있고, 이 선후 관계는 rules에 [a, b] = '작업 a가 b보다 먼저 끝나야 함'으로 주어진다.

시스템은 다음을 한 번에 판정해야 한다.
- 모든 선후 관계를 만족하는 처리 순서가 존재하는가?
- 존재한다면 그 순서 하나를 제시한다. 동시에 처리 가능한 작업이 여러 개면 번호가 작은 작업을 먼저 처리한다.

[가능여부(bool), 순서(list)] 형태의 결과를 반환하라. 순환 의존이 있어 처리 불가하면 [False, []]를, 가능하면 [True, 처리순서리스트]를 반환하는 solution(n, rules) 함수를 작성하라.

**제약**

- 1 ≤ n ≤ 100,000
- 0 ≤ rules의 길이 ≤ 200,000
- 각 관계 [a, b]: 1 ≤ a, b ≤ n, a ≠ b
- 순서가 존재하면 1..n 모든 작업을 정확히 한 번씩 포함한다.

**예시**

- 입력: `n=5, rules=[[1,2],[1,3],[2,4],[3,4],[4,5]]` → 출력: `[True, [1, 2, 3, 4, 5]]` — 1 다음 2,3(작은 2 먼저), 2와 3이 끝나야 4, 그다음 5 → 유일하게 유효한 순서.
- 입력: `n=3, rules=[[1,2],[2,3],[3,2]]` → 출력: `[False, []]` — 2→3→2 순환이 있어 2와 3을 어떤 순서로도 둘 수 없으므로 처리 불가.
- 입력: `n=2, rules=[]` → 출력: `[True, [1, 2]]` — 의존이 없으면 번호 순으로 처리 가능하므로 [True, [1, 2]].

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 처리 순서 존재 여부 = DAG 여부 = 위상 정렬 성공 여부다. Kahn 알고리즘은 정렬 결과의 길이가 n에 못 미치면 그 순간 순환의 존재를 확정해 주므로, '가능 여부'와 '구체적 순서'를 한 번의 패스로 동시에 얻는다.

알고리즘 선택 이유: 진입차수 기반 위상정렬(Kahn)은 사이클 판정을 부수적으로 제공한다. '번호 작은 것 우선' 조건은 후보 집합을 최소 힙으로 관리해 충족한다.

단계:
1) 인접 리스트 graph와 진입차수 indeg 구성. [a,b]는 a→b이므로 graph[a]에 b, indeg[b]+=1.
2) indeg 0인 작업을 최소 힙에 넣는다.
3) 힙에서 가장 작은 u를 꺼내 order에 추가하고, u→v들의 indeg를 줄여 0이 되면 힙에 넣는다.
4) 힙이 빌 때까지 반복한다.
5) len(order)==n이면 모든 작업이 위상 정렬됐다는 뜻 → [True, order]. 아니면 어디엔가 진입차수를 0으로 못 만든 순환 덩어리가 남은 것 → [False, []].

```python
import heapq
from collections import defaultdict

def solution(n, rules):
    graph = defaultdict(list)
    indeg = [0] * (n + 1)
    for a, b in rules:
        graph[a].append(b)
        indeg[b] += 1

    heap = [i for i in range(1, n + 1) if indeg[i] == 0]
    heapq.heapify(heap)

    order = []
    while heap:
        u = heapq.heappop(heap)
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                heapq.heappush(heap, v)

    if len(order) == n:
        return [True, order]
    return [False, []]
```

- ⏱️ 시간 `O((n + E) log n)` · 💾 공간 `O(n + E)`
- ⚠️ **함정** 순환이 일부에만 있어도 전체가 처리 불가임을 놓치고, 정렬된 일부만 반환하는 실수가 흔하다. 반드시 len(order)==n으로 전체 성공을 확인해야 한다. 또한 사이클 판정을 위해 따로 DFS를 한 번 더 도는 비효율을 쓸 필요 없이 Kahn의 결과 길이로 한 번에 판정하는 것이 핵심이다. 간선 방향(누가 먼저인지) 해석을 거꾸로 하지 않도록 주의.

</details>

---

### 53. 긴급 공지 최소 전파 일수  🔴 `Lv.3` `다중시작점BFS` `격자` `최단거리` `BFS`

**문제**

한 은행이 전국 지점을 격자 형태로 관리한다. grid는 2차원 배열로 각 칸의 값은 다음을 의미한다.
- 1: 본점(긴급 공지를 0일 차에 이미 받은 지점)
- 0: 일반 지점(아직 공지를 못 받음)
- -1: 통신 두절 구역(공지를 받을 수도, 전달할 수도 없음)

매일 공지를 이미 받은 지점은 상하좌우로 인접한 일반 지점(0)에 공지를 전달한다(-1 구역으로는 전달 불가, 그 너머로도 통과 불가). 본점은 여러 개일 수 있다.

모든 일반 지점이 공지를 받기까지 걸리는 최소 일수를 반환하라. 통신 두절 등으로 끝내 공지를 못 받는 일반 지점이 하나라도 있으면 -1을 반환한다. 일반 지점이 처음부터 하나도 없으면 0을 반환한다.

solution(grid) 함수를 작성하라.

**제약**

- 1 ≤ grid의 행 수 R ≤ 1,000
- 1 ≤ grid의 열 수 C ≤ 1,000
- grid[i][j] ∈ {1, 0, -1}
- 인접은 상하좌우 4방향만 고려한다.

**예시**

- 입력: `grid=[[1,0,0],[0,0,0],[0,0,1]]` → 출력: `2` — 두 본점 (0,0),(2,2)에서 동시 확산 시 중앙(1,1)이 2일 차에 받고 그게 최대치라 2일.
- 입력: `grid=[[1,-1,0]]` → 출력: `-1` — (0,2)는 (0,1)이 두절 구역이라 전달 경로가 막혀 영영 공지를 못 받으므로 -1.
- 입력: `grid=[[1,1],[1,1]]` → 출력: `0` — 모든 칸이 본점이라 일반 지점(0)이 하나도 없으므로 0일이다.

<details>
<summary>💡 <b>풀이 보기</b></summary>


**접근**

핵심 통찰: 여러 본점에서 '동시에' 1일씩 퍼지는 확산의 최소 도달 일수는, 모든 본점을 한꺼번에 큐에 넣고 시작하는 다중 시작점 BFS(multi-source BFS)로 정확히 구한다. 각 일반 칸이 처음 도달되는 시점이 그 칸이 공지를 받는 가장 빠른 날이고, 전체 답은 그 시점들의 최댓값이다.

알고리즘 선택 이유: 본점마다 따로 BFS를 돌려 최솟값을 취하면 O(본점수 × 격자)로 느리다. 모든 본점을 거리 0으로 동시에 큐에 넣으면 단 한 번의 BFS로 모든 칸의 '가장 가까운 본점까지 거리'를 얻어 O(R·C)에 끝난다.

단계:
1) dist를 -1(미도달)로 초기화. grid가 1인 모든 칸을 dist 0으로 두고 큐에 함께 넣는다.
2) BFS: 칸을 꺼내 상하좌우를 보고, 범위 안 + 미도달(dist==-1) + 두절(-1) 아님이면 dist를 현재+1로 채우고 큐에 넣는다(-1 칸은 큐에 넣지 않아 통과도 막힌다).
3) BFS 종료 후 모든 칸을 검사한다. 원래 일반 지점(grid==0)인데 dist가 -1이면 끝내 못 받은 것 → 즉시 -1 반환.
4) 그 외에는 grid==0인 칸들의 dist 최댓값이 답. 일반 지점이 없으면 최댓값 갱신이 없어 0을 반환한다.

```python
from collections import deque

def solution(grid):
    R, C = len(grid), len(grid[0])
    dist = [[-1] * C for _ in range(R)]
    q = deque()
    for i in range(R):
        for j in range(C):
            if grid[i][j] == 1:
                dist[i][j] = 0
                q.append((i, j))

    while q:
        x, y = q.popleft()
        for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nx, ny = x + dx, y + dy
            if 0 <= nx < R and 0 <= ny < C and dist[nx][ny] == -1 and grid[nx][ny] != -1:
                dist[nx][ny] = dist[x][y] + 1
                q.append((nx, ny))

    ans = 0
    for i in range(R):
        for j in range(C):
            if grid[i][j] == 0:
                if dist[i][j] == -1:
                    return -1
                ans = max(ans, dist[i][j])
    return ans
```

- ⏱️ 시간 `O(R·C)` · 💾 공간 `O(R·C)`
- ⚠️ **함정** 본점마다 BFS를 따로 돌리는 대신 모든 본점을 한 번에 큐에 넣어야 한다 — 따로 돌리면 시간초과나 잘못된 합산이 생긴다. -1(두절) 칸은 도달 대상에서도 빼고 큐에도 넣지 말아야 그 너머로 확산이 새지 않는다. 마지막에 '확산이 다 끝났는지'는 BFS 종료 후 grid==0인데 dist==-1인 칸이 있는지로 확인해야 하며, 본점(1)이나 두절(-1) 칸을 답 계산에 포함하면 안 된다.

</details>

---
