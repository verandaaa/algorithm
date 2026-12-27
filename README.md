# algorithm

백준 · 프로그래머스 · 코드트리 문제 풀이를 유형별로 모아두는 저장소입니다. (주로 JavaScript, SQL 연습도 함께 기록)

- 파일 이름: `사이트_난이도_문제이름.md` (예: `BOJ_G4_공유기설치.md`, `PG_LV2_숫자변환하기.md`)
- 기록 방식: 틀린 풀이는 `# Fail N`, 통과한 풀이는 `# Pass N`으로 남깁니다. 아래 표의 **기록** 칸에서 ❌ → ✅ 로 보여요.
- 풀이 양식: [TEMPLATE.md](TEMPLATE.md)
- 풀이 추가: 루트에 위 이름 규칙대로 `.md`를 올리고 Claude Code에서 `/organize` → 분류 기준에 맞는 폴더로 옮기고 핵심 아이디어·코드 주석·설명 그림을 채워 줌 → 배운 점을 덧붙이고 커밋·push (README는 push 후 자동 갱신) ([명령 정의](.claude/skills/organize/SKILL.md))
- SQL 풀이: 이름 규칙은 같고, 양식은 [TEMPLATE_SQL.md](TEMPLATE_SQL.md). `/organize`가 `sql/` 폴더로 옮기고 파일 안의 `유형:` 줄(SELECT · SUM, MAX, MIN · GROUP BY · IS NULL · JOIN · String, Date)을 채워 줌. 알고리즘 집계와 섞지 않고 아래 **SQL** 섹션에 따로 모음

## 분류 기준

각 유형의 정의는 아래 **유형별 문제 수** 표에 있습니다. 헷갈릴 때는 이 순서로 정합니다.

1. 문제의 공식 태그가 아니라 **내가 실제로 쓴 핵심 기법**을 기준으로 한다.
2. 여러 기법을 썼다면 **"이게 없으면 못 푸는" 쪽**에 넣는다.
   - DFS + 메모이제이션 → DP
   - 이분탐색 + 그리디로 판정 → 이분탐색
3. 자주 헷갈리는 짝
   - 그래프 탐색 vs 최단거리: 간선마다 **가중치가 다르면** 최단거리
   - 완전탐색 vs 백트래킹: 재귀로 **고르고 되돌리면** 백트래킹
   - 구현 vs 시뮬레이션: **시간이나 턴이 흘러가면** 시뮬레이션

<!-- AUTO-GENERATED:START -->
<!-- 이 영역은 scripts/generate-readme.mjs가 자동으로 생성합니다. 직접 수정하지 마세요. -->

## 📊 요약

총 **374** 문제를 풀었습니다. (SQL 7문제는 아래 SQL 섹션에 따로 모았습니다.)

| 사이트 | 문제 수 | 난이도 분포 |
| --- | --- | --- |
| [백준](https://www.acmicpc.net) | 284 | Platinum 1 · Gold 197 · Silver 86 |
| [프로그래머스](https://school.programmers.co.kr) | 84 | Lv. 3 20 · Lv. 2 33 · Lv. 1 23 · PCCP 8 |
| [코드트리](https://www.codetree.ai) | 6 | Gold 6 |

## 🗂️ 유형별 문제 수

> 헷갈릴 때는 위의 [분류 기준](#분류-기준)을 따릅니다.

| # | 유형 | 이럴 때 여기 | 문제 수 |
| --- | --- | --- | --- |
| 00 | [자료구조](data_structure) | 스택·큐·덱·힙·해시맵·셋 같은 자료구조의 성질이 풀이의 핵심 | 26 |
| 01 | [트리](tree) | 부모-자식 관계, 트리 순회, 서브트리, LCA처럼 트리 구조를 다룸 | 8 |
| 02 | [수학](math) | 소수·약수·GCD, 경우의 수, 식을 세워 푸는 문제 | 16 |
| 03 | [그리디](greedy) | 정렬한 뒤 매번 가장 좋은 것을 고르면 답이 됨 | 29 |
| 04 | [DP](dynamic_programming) | 작은 문제의 답을 저장해서 큰 문제를 풂 (메모이제이션 DFS 포함) | 44 |
| 05 | [투 포인터](two_pointer) | 두 인덱스를 움직이며 구간이나 쌍을 찾음 (슬라이딩 윈도우 포함) | 24 |
| 06 | [구현](implementation) | 문제 조건을 그대로 코드로 옮김 (파싱, 조건 분기, 날짜 계산) | 57 |
| 07 | [그래프 탐색](graph_traversal) | BFS/DFS로 정점·격자·상태를 탐색 (가중치 없는 최단 거리 포함) | 21 |
| 08 | [완전탐색](brute_force) | 가능한 경우를 반복문이나 분할로 전부 직접 확인 | 4 |
| 09 | [시뮬레이션](simulation) | 규칙에 따라 시간이나 턴을 진행시키며 상태 변화를 따라감 | 36 |
| 10 | [이분탐색](binary_search) | 범위나 답(파라메트릭 서치)을 절반씩 줄여서 찾음 | 14 |
| 11 | [백트래킹](backtracking) | 재귀로 하나씩 고르고 되돌리며 순열·조합·부분집합을 만듦 | 30 |
| 12 | [분할정복](divide_and_conquer) | 문제를 쪼개 재귀로 풀고 합침 (거듭제곱, 쿼드트리) | 7 |
| 13 | [누적합](prefix_sum) | 미리 계산한 누적합으로 구간 합을 빠르게 구함 (2차원 포함) | 16 |
| 14 | [문자열](string) | 문자열을 다루는 것 자체가 핵심 (팰린드롬, 패턴 찾기 등) | 6 |
| 15 | [최단거리](shortest_path) | 가중치가 있는 최단 거리 (다익스트라, 플로이드, 벨만-포드, 0-1 BFS) | 24 |
| 16 | [위상정렬](topological_sorting) | 먼저 해야 하는 일이 정해진 작업들의 순서 | 2 |
| 17 | [분리집합](disjoint_set) | Union-Find로 집합을 합치거나 같은 집합인지 판정 | 5 |
| 18 | [최소 스패닝 트리](minimum_spanning_tree) | 모든 정점을 최소 비용으로 연결 (크루스칼, 프림) | 4 |
| 19 | [트라이](trie) | 문자열 접두사 트리 | 1 |

## 🕒 최근 푼 문제

| 문제 | 사이트 | 난이도 | 유형 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- | --- |
| [과자 나눠주기](https://acmicpc.net/problem/16401) | 백준 | Silver 2 | 이분탐색 | [풀이](binary_search/BOJ_S2_%EA%B3%BC%EC%9E%90%20%EB%82%98%EB%88%A0%EC%A3%BC%EA%B8%B0.md) | ✅ 1 | 2026-12-27 |
| [후보 추천하기](https://acmicpc.net/problem/1713) | 백준 | Silver 1 | 시뮬레이션 | [풀이](simulation/BOJ_S1_%ED%9B%84%EB%B3%B4%20%EC%B6%94%EC%B2%9C%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-12-20 |
| [배열 돌리기](https://acmicpc.net/problem/17276) | 백준 | Silver 1 | 구현 | [풀이](implementation/BOJ_S1_%EB%B0%B0%EC%97%B4%20%EB%8F%8C%EB%A6%AC%EA%B8%B0.md) | ✅ 1 | 2026-11-29 |
| [명예의 전당 (1)](https://school.programmers.co.kr/learn/courses/30/lessons/138477) | 프로그래머스 | Lv. 1 | 자료구조 | [풀이](data_structure/PG_LV1_%EB%AA%85%EC%98%88%EC%9D%98%20%EC%A0%84%EB%8B%B9%20(1).md) | ✅ 1 | 2026-11-15 |
| [크기가 작은 부분 문자열](https://school.programmers.co.kr/learn/courses/30/lessons/147355) | 프로그래머스 | Lv. 1 | 투 포인터 | [풀이](two_pointer/PG_LV1_%ED%81%AC%EA%B8%B0%EA%B0%80%20%EC%9E%91%EC%9D%80%20%EB%B6%80%EB%B6%84%20%EB%AC%B8%EC%9E%90%EC%97%B4.md) | ✅ 1 | 2026-11-08 |
| [푸드 파이트 대회](https://school.programmers.co.kr/learn/courses/30/lessons/134240) | 프로그래머스 | Lv. 1 | 구현 | [풀이](implementation/PG_LV1_%ED%91%B8%EB%93%9C%20%ED%8C%8C%EC%9D%B4%ED%8A%B8%20%EB%8C%80%ED%9A%8C.md) | ✅ 1 | 2026-11-01 |
| [달리기 경주](https://school.programmers.co.kr/learn/courses/30/lessons/178871) | 프로그래머스 | Lv. 1 | 자료구조 | [풀이](data_structure/PG_LV1_%EB%8B%AC%EB%A6%AC%EA%B8%B0%20%EA%B2%BD%EC%A3%BC.md) | ✅ 1 | 2026-10-25 |
| [동영상 재생기](https://school.programmers.co.kr/learn/courses/30/lessons/340213) | 프로그래머스 | Lv. 1 | 구현 | [풀이](implementation/PG_LV1_%EB%8F%99%EC%98%81%EC%83%81%20%EC%9E%AC%EC%83%9D%EA%B8%B0.md) | ✅ 1 | 2026-10-18 |
| [택배 상자 꺼내기](https://school.programmers.co.kr/learn/courses/30/lessons/389478) | 프로그래머스 | Lv. 1 | 구현 | [풀이](implementation/PG_LV1_%ED%83%9D%EB%B0%B0%20%EC%83%81%EC%9E%90%20%EA%BA%BC%EB%82%B4%EA%B8%B0.md) | ✅ 1 | 2026-10-11 |
| [기사단원의 무기](https://school.programmers.co.kr/learn/courses/30/lessons/136798) | 프로그래머스 | Lv. 1 | 수학 | [풀이](math/PG_LV1_%EA%B8%B0%EC%82%AC%EB%8B%A8%EC%9B%90%EC%9D%98%20%EB%AC%B4%EA%B8%B0.md) | ✅ 1 | 2026-10-04 |

## 📚 전체 문제

<details>
<summary><b>자료구조</b> (26)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [가운데를말해요](https://www.acmicpc.net/problem/1655) | 백준 | Gold 2 | [풀이](data_structure/BOJ_G2_%EA%B0%80%EC%9A%B4%EB%8D%B0%EB%A5%BC%EB%A7%90%ED%95%B4%EC%9A%94.md) | ✅ 1 | 2023-10-09 |
| [부품대여장](https://www.acmicpc.net/problem/21942) | 백준 | Gold 2 | [풀이](data_structure/BOJ_G2_%EB%B6%80%ED%92%88%EB%8C%80%EC%97%AC%EC%9E%A5.md) | ✅ 2 | 2024-05-18 |
| [싸지방에간준하](https://www.acmicpc.net/problem/12764) | 백준 | Gold 3 | [풀이](data_structure/BOJ_G3_%EC%8B%B8%EC%A7%80%EB%B0%A9%EC%97%90%EA%B0%84%EC%A4%80%ED%95%98.md) | ✅ 1 | 2024-01-31 |
| [전설의JBNU](https://www.acmicpc.net/problem/12757) | 백준 | Gold 3 | [풀이](data_structure/BOJ_G3_%EC%A0%84%EC%84%A4%EC%9D%98JBNU.md) | ✅ 1 | 2024-02-02 |
| 크게만들기 | 백준 | Gold 3 | [풀이](data_structure/BOJ_G3_%ED%81%AC%EA%B2%8C%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2024-02-09 |
| [탑보기](https://www.acmicpc.net/problem/22866) | 백준 | Gold 3 | [풀이](data_structure/BOJ_G3_%ED%83%91%EB%B3%B4%EA%B8%B0.md) | ✅ 1 | 2024-04-05 |
| [문제추천시스템Version1](https://www.acmicpc.net/problem/21939) | 백준 | Gold 4 | [풀이](data_structure/BOJ_G4_%EB%AC%B8%EC%A0%9C%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9CVersion1.md) | ✅ 1 | 2023-09-03 |
| [이중우선순위큐](https://www.acmicpc.net/problem/7662) | 백준 | Gold 4 | [풀이](data_structure/BOJ_G4_%EC%9D%B4%EC%A4%91%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84%ED%81%90.md) | ✅ 2 | 2024-01-12 |
| [전화번호목록](https://www.acmicpc.net/problem/5052) | 백준 | Gold 4 | [풀이](data_structure/BOJ_G4_%EC%A0%84%ED%99%94%EB%B2%88%ED%98%B8%EB%AA%A9%EB%A1%9D.md) | ✅ 1 | 2023-12-12 |
| [생태학](https://www.acmicpc.net/problem/4358) | 백준 | Silver 2 | [풀이](data_structure/BOJ_S2_%EC%83%9D%ED%83%9C%ED%95%99.md) | ✅ 1 | 2025-07-20 |
| [스택수열](https://www.acmicpc.net/problem/1874) | 백준 | Silver 2 | [풀이](data_structure/BOJ_S2_%EC%8A%A4%ED%83%9D%EC%88%98%EC%97%B4.md) | ✅ 1 | 2026-02-08 |
| [카드놓기](https://www.acmicpc.net/problem/18115) | 백준 | Silver 3 | [풀이](data_structure/BOJ_S3_%EC%B9%B4%EB%93%9C%EB%86%93%EA%B8%B0.md) | ✅ 2 | 2024-09-08 |
| [풍선터뜨리기](https://www.acmicpc.net/problem/2346) | 백준 | Silver 3 | [풀이](data_structure/BOJ_S3_%ED%92%8D%EC%84%A0%ED%84%B0%EB%9C%A8%EB%A6%AC%EA%B8%B0.md) | ❌ 1 → ✅ 1 | 2026-04-05 |
| [N번째큰수](https://www.acmicpc.net/problem/2075) | 백준 | Silver 3 | [풀이](data_structure/BOJ_S3_N%EB%B2%88%EC%A7%B8%ED%81%B0%EC%88%98.md) | ✅ 1 | 2026-04-25 |
| [나는야포켓몬마스터이다솜](https://www.acmicpc.net/problem/1620) | 백준 | Silver 4 | [풀이](data_structure/BOJ_S4_%EB%82%98%EB%8A%94%EC%95%BC%ED%8F%AC%EC%BC%93%EB%AA%AC%EB%A7%88%EC%8A%A4%ED%84%B0%EC%9D%B4%EB%8B%A4%EC%86%9C.md) | ✅ 1 | 2024-08-11 |
| [큐2](https://www.acmicpc.net/problem/18258) | 백준 | Silver 4 | [풀이](data_structure/BOJ_S4_%ED%81%902.md) | ✅ 1 | 2025-02-16 |
| [표편집](https://school.programmers.co.kr/learn/courses/30/lessons/81303) | 프로그래머스 | Lv. 3 | [풀이](data_structure/PG_LV3_%ED%91%9C%ED%8E%B8%EC%A7%91.md) | ✅ 2 | 2023-11-21 |
| [괄호회전하기](https://school.programmers.co.kr/learn/courses/30/lessons/76502) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EA%B4%84%ED%98%B8%ED%9A%8C%EC%A0%84%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-10-08 |
| [더맵게](https://school.programmers.co.kr/learn/courses/30/lessons/42626) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EB%8D%94%EB%A7%B5%EA%B2%8C.md) | ✅ 1 | 2024-03-12 |
| [뒤에있는큰수찾기](https://school.programmers.co.kr/learn/courses/30/lessons/154539) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EB%92%A4%EC%97%90%EC%9E%88%EB%8A%94%ED%81%B0%EC%88%98%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2023-04-02 |
| [디펜스게임](https://school.programmers.co.kr/learn/courses/30/lessons/142085) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EB%94%94%ED%8E%9C%EC%8A%A4%EA%B2%8C%EC%9E%84.md) | ✅ 1 | 2023-11-06 |
| [전화번호목록](https://school.programmers.co.kr/learn/courses/30/lessons/42577) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EC%A0%84%ED%99%94%EB%B2%88%ED%98%B8%EB%AA%A9%EB%A1%9D.md) | ✅ 1 | 2023-10-06 |
| [주식가격](https://school.programmers.co.kr/learn/courses/30/lessons/42584) | 프로그래머스 | Lv. 2 | [풀이](data_structure/PG_LV2_%EC%A3%BC%EC%8B%9D%EA%B0%80%EA%B2%A9.md) | ✅ 1 | 2023-10-13 |
| [달리기 경주](https://school.programmers.co.kr/learn/courses/30/lessons/178871) | 프로그래머스 | Lv. 1 | [풀이](data_structure/PG_LV1_%EB%8B%AC%EB%A6%AC%EA%B8%B0%20%EA%B2%BD%EC%A3%BC.md) | ✅ 1 | 2026-10-25 |
| [명예의 전당 (1)](https://school.programmers.co.kr/learn/courses/30/lessons/138477) | 프로그래머스 | Lv. 1 | [풀이](data_structure/PG_LV1_%EB%AA%85%EC%98%88%EC%9D%98%20%EC%A0%84%EB%8B%B9%20(1).md) | ✅ 1 | 2026-11-15 |
| 햄버거 만들기 | 프로그래머스 | Lv. 1 | [풀이](data_structure/PG_LV1_%ED%96%84%EB%B2%84%EA%B1%B0%20%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2026-09-12 |

</details>

<details>
<summary><b>트리</b> (8)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [두번째트리의지름](https://www.acmicpc.net/problem/19581) | 백준 | Gold 1 | [풀이](tree/BOJ_G1_%EB%91%90%EB%B2%88%EC%A7%B8%ED%8A%B8%EB%A6%AC%EC%9D%98%EC%A7%80%EB%A6%84.md) | ✅ 1 | 2023-08-03 |
| [ㄷㄷㄷㅈ](https://www.acmicpc.net/problem/19535) | 백준 | Gold 3 | [풀이](tree/BOJ_G3_%E3%84%B7%E3%84%B7%E3%84%B7%E3%85%88.md) | ✅ 1 | 2024-02-25 |
| [나무위의빗물](https://www.acmicpc.net/problem/17073) | 백준 | Gold 5 | [풀이](tree/BOJ_G5_%EB%82%98%EB%AC%B4%EC%9C%84%EC%9D%98%EB%B9%97%EB%AC%BC.md) | ✅ 1 | 2024-02-19 |
| [이진검색트리](https://www.acmicpc.net/problem/5639) | 백준 | Gold 5 | [풀이](tree/BOJ_G5_%EC%9D%B4%EC%A7%84%EA%B2%80%EC%83%89%ED%8A%B8%EB%A6%AC.md) | ✅ 1 | 2023-10-29 |
| [트리](https://www.acmicpc.net/problem/1068) | 백준 | Gold 5 | [풀이](tree/BOJ_G5_%ED%8A%B8%EB%A6%AC.md) | ✅ 1 | 2023-11-29 |
| [트리와쿼리](https://www.acmicpc.net/problem/15681) | 백준 | Gold 5 | [풀이](tree/BOJ_G5_%ED%8A%B8%EB%A6%AC%EC%99%80%EC%BF%BC%EB%A6%AC.md) | ✅ 1 | 2024-03-11 |
| [단절점과단절선](https://www.acmicpc.net/problem/14675) | 백준 | Silver 1 | [풀이](tree/BOJ_S1_%EB%8B%A8%EC%A0%88%EC%A0%90%EA%B3%BC%EB%8B%A8%EC%A0%88%EC%84%A0.md) | ✅ 1 | 2024-10-27 |
| [트리의부모찾기](https://www.acmicpc.net/problem/11725) | 백준 | Silver 2 | [풀이](tree/BOJ_S2_%ED%8A%B8%EB%A6%AC%EC%9D%98%EB%B6%80%EB%AA%A8%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2025-03-03 |

</details>

<details>
<summary><b>수학</b> (16)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [음식평론가](https://www.acmicpc.net/problem/1188) | 백준 | Gold 4 | [풀이](math/BOJ_G4_%EC%9D%8C%EC%8B%9D%ED%8F%89%EB%A1%A0%EA%B0%80.md) | ✅ 1 | 2023-09-27 |
| [장미](https://www.acmicpc.net/problem/3343) | 백준 | Gold 4 | [풀이](math/BOJ_G4_%EC%9E%A5%EB%AF%B8.md) | ✅ 1 | 2023-12-27 |
| [거의소수](https://www.acmicpc.net/problem/1456) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EA%B1%B0%EC%9D%98%EC%86%8C%EC%88%98.md) | ✅ 1 | 2024-05-14 |
| [머리톡톡](https://www.acmicpc.net/problem/1241) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EB%A8%B8%EB%A6%AC%ED%86%A1%ED%86%A1.md) | ✅ 1 | 2024-05-17 |
| [사과나무](https://www.acmicpc.net/problem/19539) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EC%82%AC%EA%B3%BC%EB%82%98%EB%AC%B4.md) | ✅ 1 | 2024-02-28 |
| [소수인팰린드롬](https://www.acmicpc.net/problem/1990) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EC%86%8C%EC%88%98%EC%9D%B8%ED%8C%B0%EB%A6%B0%EB%93%9C%EB%A1%AC.md) | ✅ 1 | 2023-11-26 |
| [수](https://www.acmicpc.net/problem/22943) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EC%88%98.md) | ✅ 1 | 2023-08-30 |
| [수나누기게임](https://www.acmicpc.net/problem/27172) | 백준 | Gold 5 | [풀이](math/BOJ_G5_%EC%88%98%EB%82%98%EB%88%84%EA%B8%B0%EA%B2%8C%EC%9E%84.md) | ✅ 1 | 2023-08-21 |
| [소수상근수](https://www.acmicpc.net/problem/9421) | 백준 | Silver 1 | [풀이](math/BOJ_S1_%EC%86%8C%EC%88%98%EC%83%81%EA%B7%BC%EC%88%98.md) | ✅ 1 | 2025-10-12 |
| [소-난다!](https://www.acmicpc.net/problem/19699) | 백준 | Silver 2 | [풀이](math/BOJ_S2_%EC%86%8C-%EB%82%9C%EB%8B%A4!.md) | ✅ 1 | 2024-09-15 |
| [폰호석만](https://www.acmicpc.net/problem/21275) | 백준 | Silver 2 | [풀이](math/BOJ_S2_%ED%8F%B0%ED%98%B8%EC%84%9D%EB%A7%8C.md) | ✅ 1 | 2024-10-06 |
| [패션왕신해빈](https://www.acmicpc.net/problem/9375) | 백준 | Silver 3 | [풀이](math/BOJ_S3_%ED%8C%A8%EC%85%98%EC%99%95%EC%8B%A0%ED%95%B4%EB%B9%88.md) | ✅ 1 | 2025-12-06 |
| [두원사이의정수쌍](https://school.programmers.co.kr/learn/courses/30/lessons/181187) | 프로그래머스 | Lv. 2 | [풀이](math/PG_LV2_%EB%91%90%EC%9B%90%EC%82%AC%EC%9D%B4%EC%9D%98%EC%A0%95%EC%88%98%EC%8C%8D.md) | ✅ 1 | 2023-06-09 |
| [숫자카드나누기](https://school.programmers.co.kr/learn/courses/30/lessons/135807) | 프로그래머스 | Lv. 2 | [풀이](math/PG_LV2_%EC%88%AB%EC%9E%90%EC%B9%B4%EB%93%9C%EB%82%98%EB%88%84%EA%B8%B0.md) | ✅ 1 | 2024-03-15 |
| [점찍기](https://school.programmers.co.kr/learn/courses/30/lessons/140107) | 프로그래머스 | Lv. 2 | [풀이](math/PG_LV2_%EC%A0%90%EC%B0%8D%EA%B8%B0.md) | ✅ 1 | 2023-10-04 |
| [기사단원의 무기](https://school.programmers.co.kr/learn/courses/30/lessons/136798) | 프로그래머스 | Lv. 1 | [풀이](math/PG_LV1_%EA%B8%B0%EC%82%AC%EB%8B%A8%EC%9B%90%EC%9D%98%20%EB%AC%B4%EA%B8%B0.md) | ✅ 1 | 2026-10-04 |

</details>

<details>
<summary><b>그리디</b> (29)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [당근훔쳐먹기](https://www.acmicpc.net/problem/18234) | 백준 | Gold 3 | [풀이](greedy/BOJ_G3_%EB%8B%B9%EA%B7%BC%ED%9B%94%EC%B3%90%EB%A8%B9%EA%B8%B0.md) | ✅ 1 | 2024-01-19 |
| [방번호](https://www.acmicpc.net/problem/1082) | 백준 | Gold 3 | [풀이](greedy/BOJ_G3_%EB%B0%A9%EB%B2%88%ED%98%B8.md) | ✅ 2 | 2024-01-10 |
| [순회강연](https://www.acmicpc.net/problem/2109) | 백준 | Gold 3 | [풀이](greedy/BOJ_G3_%EC%88%9C%ED%9A%8C%EA%B0%95%EC%97%B0.md) | ✅ 1 | 2023-08-10 |
| [짝수팰린드롬](https://www.acmicpc.net/problem/21925) | 백준 | Gold 3 | [풀이](greedy/BOJ_G3_%EC%A7%9D%EC%88%98%ED%8C%B0%EB%A6%B0%EB%93%9C%EB%A1%AC.md) | ✅ 1 | 2024-02-06 |
| [1744_수묶기](https://www.acmicpc.net/problem/1744) | 백준 | Gold 4 | [풀이](greedy/BOJ_G4_1744_%EC%88%98%EB%AC%B6%EA%B8%B0.md) | ✅ 1 | 2023-08-06 |
| [우체국](https://www.acmicpc.net/problem/2285) | 백준 | Gold 4 | [풀이](greedy/BOJ_G4_%EC%9A%B0%EC%B2%B4%EA%B5%AD.md) | ✅ 1 | 2025-03-30 |
| [두배더하기](https://www.acmicpc.net/problem/12931) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EB%91%90%EB%B0%B0%EB%8D%94%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-12-15 |
| [물병](https://www.acmicpc.net/problem/1052) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EB%AC%BC%EB%B3%91.md) | ✅ 1 | 2024-05-22 |
| [부분삼각수열](https://www.acmicpc.net/problem/1548) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EB%B6%80%EB%B6%84%EC%82%BC%EA%B0%81%EC%88%98%EC%97%B4.md) | ✅ 1 | 2023-09-26 |
| [시간관리하기](https://www.acmicpc.net/problem/6068) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EC%8B%9C%EA%B0%84%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-09-15 |
| [주사위](https://www.acmicpc.net/problem/1041) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EC%A3%BC%EC%82%AC%EC%9C%84.md) | ✅ 1 | 2024-05-19 |
| [최소회의실개수](https://www.acmicpc.net/problem/19598) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%EC%B5%9C%EC%86%8C%ED%9A%8C%EC%9D%98%EC%8B%A4%EA%B0%9C%EC%88%98.md) | ✅ 1 | 2024-05-03 |
| [풍선맞추기](https://www.acmicpc.net/problem/11509) | 백준 | Gold 5 | [풀이](greedy/BOJ_G5_%ED%92%8D%EC%84%A0%EB%A7%9E%EC%B6%94%EA%B8%B0.md) | ✅ 1 | 2023-12-11 |
| [롤케이크](https://www.acmicpc.net/problem/16206) | 백준 | Silver 1 | [풀이](greedy/BOJ_S1_%EB%A1%A4%EC%BC%80%EC%9D%B4%ED%81%AC.md) | ✅ 1 | 2024-08-04 |
| [나무자르기](https://www.acmicpc.net/problem/14247) | 백준 | Silver 2 | [풀이](greedy/BOJ_S2_%EB%82%98%EB%AC%B4%EC%9E%90%EB%A5%B4%EA%B8%B0.md) | ✅ 1 | 2025-08-03 |
| [게임을만든동준이](https://www.acmicpc.net/problem/2847) | 백준 | Silver 4 | [풀이](greedy/BOJ_S4_%EA%B2%8C%EC%9E%84%EC%9D%84%EB%A7%8C%EB%93%A0%EB%8F%99%EC%A4%80%EC%9D%B4.md) | ✅ 1 | 2025-02-02 |
| [110옮기기](https://school.programmers.co.kr/learn/courses/30/lessons/77886) | 프로그래머스 | Lv. 3 | [풀이](greedy/PG_LV3_110%EC%98%AE%EA%B8%B0%EA%B8%B0.md) | ✅ 1 | 2023-06-21 |
| [2개이하로다른비트](https://school.programmers.co.kr/learn/courses/30/lessons/77885) | 프로그래머스 | Lv. 3 | [풀이](greedy/PG_LV3_2%EA%B0%9C%EC%9D%B4%ED%95%98%EB%A1%9C%EB%8B%A4%EB%A5%B8%EB%B9%84%ED%8A%B8.md) | ❌ 4 → ✅ 1 | 2023-07-13 |
| [귤고르기](https://school.programmers.co.kr/learn/courses/30/lessons/138476) | 프로그래머스 | Lv. 3 | [풀이](greedy/PG_LV3_%EA%B7%A4%EA%B3%A0%EB%A5%B4%EA%B8%B0.md) | ✅ 1 | 2023-06-29 |
| [미로탈출명령어](https://school.programmers.co.kr/learn/courses/30/lessons/150365) | 프로그래머스 | Lv. 3 | [풀이](greedy/PG_LV3_%EB%AF%B8%EB%A1%9C%ED%83%88%EC%B6%9C%EB%AA%85%EB%A0%B9%EC%96%B4.md) | ✅ 1 | 2023-06-03 |
| [풍선터트리기](https://school.programmers.co.kr/learn/courses/30/lessons/68646) | 프로그래머스 | Lv. 3 | [풀이](greedy/PG_LV3_%ED%92%8D%EC%84%A0%ED%84%B0%ED%8A%B8%EB%A6%AC%EA%B8%B0.md) | ✅ 1 | 2024-06-09 |
| [광물캐기](https://school.programmers.co.kr/learn/courses/30/lessons/172927) | 프로그래머스 | Lv. 2 | [풀이](greedy/PG_LV2_%EA%B4%91%EB%AC%BC%EC%BA%90%EA%B8%B0.md) | ✅ 1 | 2023-03-25 |
| [마법의엘리베이터](https://school.programmers.co.kr/learn/courses/30/lessons/148653) | 프로그래머스 | Lv. 2 | [풀이](greedy/PG_LV2_%EB%A7%88%EB%B2%95%EC%9D%98%EC%97%98%EB%A6%AC%EB%B2%A0%EC%9D%B4%ED%84%B0.md) | ✅ 1 | 2023-06-20 |
| [요격시스템](https://school.programmers.co.kr/learn/courses/30/lessons/181188) | 프로그래머스 | Lv. 2 | [풀이](greedy/PG_LV2_%EC%9A%94%EA%B2%A9%EC%8B%9C%EC%8A%A4%ED%85%9C.md) | ✅ 1 | 2023-04-21 |
| [택배배달과수거하기](https://school.programmers.co.kr/learn/courses/30/lessons/150369) | 프로그래머스 | Lv. 2 | [풀이](greedy/PG_LV2_%ED%83%9D%EB%B0%B0%EB%B0%B0%EB%8B%AC%EA%B3%BC%EC%88%98%EA%B1%B0%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-04-22 |
| [호텔대실](https://school.programmers.co.kr/learn/courses/30/lessons/155651) | 프로그래머스 | Lv. 2 | [풀이](greedy/PG_LV2_%ED%98%B8%ED%85%94%EB%8C%80%EC%8B%A4.md) | ✅ 1 | 2023-03-18 |
| [과일 장수](https://school.programmers.co.kr/learn/courses/30/lessons/135808) | 프로그래머스 | Lv. 1 | [풀이](greedy/PG_LV1_%EA%B3%BC%EC%9D%BC%20%EC%9E%A5%EC%88%98.md) | ✅ 1 | 2026-08-09 |
| [신입사원교육](https://school.programmers.co.kr/learn/courses/15009/lessons/121688) | 프로그래머스 | PCCP | [풀이](greedy/PG_PCCP_%EC%8B%A0%EC%9E%85%EC%82%AC%EC%9B%90%EA%B5%90%EC%9C%A1.md) | ✅ 1 | 2023-09-08 |
| [운영체제](https://school.programmers.co.kr/learn/courses/15008/lessons/121686) | 프로그래머스 | PCCP | [풀이](greedy/PG_PCCP_%EC%9A%B4%EC%98%81%EC%B2%B4%EC%A0%9C.md) | ❌ 2 → ✅ 1 | 2023-09-07 |

</details>

<details>
<summary><b>DP</b> (44)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [받아쓰기](https://www.acmicpc.net/problem/20542) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EB%B0%9B%EC%95%84%EC%93%B0%EA%B8%B0.md) | ✅ 1 | 2024-03-15 |
| [비즈공예](https://www.acmicpc.net/problem/1301) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EB%B9%84%EC%A6%88%EA%B3%B5%EC%98%88.md) | ✅ 1 | 2024-03-04 |
| [사회망서비스](https://www.acmicpc.net/problem/2533) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EC%82%AC%ED%9A%8C%EB%A7%9D%EC%84%9C%EB%B9%84%EC%8A%A4.md) | ✅ 1 | 2024-04-03 |
| [수확](https://www.acmicpc.net/problem/1823) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EC%88%98%ED%99%95.md) | ✅ 1 | 2024-02-16 |
| [앱](https://www.acmicpc.net/problem/7579) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EC%95%B1.md) | ✅ 1 | 2023-08-22 |
| [욕심쟁이판다](https://www.acmicpc.net/problem/1937) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_%EC%9A%95%EC%8B%AC%EC%9F%81%EC%9D%B4%ED%8C%90%EB%8B%A4.md) | ✅ 1 | 2024-01-27 |
| [DanceDanceRevolution](https://www.acmicpc.net/problem/2342) | 백준 | Gold 3 | [풀이](dynamic_programming/BOJ_G3_DanceDanceRevolution.md) | ✅ 1 | 2023-08-18 |
| [곡예비행](https://www.acmicpc.net/problem/21923) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EA%B3%A1%EC%98%88%EB%B9%84%ED%96%89.md) | ✅ 1 | 2024-04-27 |
| [달려달려](https://www.acmicpc.net/problem/1757) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EB%8B%AC%EB%A0%A4%EB%8B%AC%EB%A0%A4.md) | ✅ 1 | 2024-01-16 |
| [리조트](https://www.acmicpc.net/problem/13302) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EB%A6%AC%EC%A1%B0%ED%8A%B8.md) | ✅ 2 | 2024-04-15 |
| [서울에서경산까지](https://www.acmicpc.net/problem/14863) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EC%84%9C%EC%9A%B8%EC%97%90%EC%84%9C%EA%B2%BD%EC%82%B0%EA%B9%8C%EC%A7%80.md) | ✅ 1 | 2024-03-17 |
| [우유도시](https://www.acmicpc.net/problem/14722) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EC%9A%B0%EC%9C%A0%EB%8F%84%EC%8B%9C.md) | ✅ 1 | 2024-02-13 |
| [점프](https://www.acmicpc.net/problem/2253) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EC%A0%90%ED%94%84.md) | ✅ 2 | 2023-12-21 |
| [최대정사각형](https://www.acmicpc.net/problem/4095) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%EC%B5%9C%EB%8C%80%EC%A0%95%EC%82%AC%EA%B0%81%ED%98%95.md) | ✅ 1 | 2023-10-27 |
| [팰린드롬](https://www.acmicpc.net/problem/10942) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_%ED%8C%B0%EB%A6%B0%EB%93%9C%EB%A1%AC.md) | ✅ 1 | 2023-07-25 |
| [LCS2](https://www.acmicpc.net/problem/9252) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_LCS2.md) | ✅ 1 | 2023-08-26 |
| [RGB거리2](https://www.acmicpc.net/problem/17404) | 백준 | Gold 4 | [풀이](dynamic_programming/BOJ_G4_RGB%EA%B1%B0%EB%A6%AC2.md) | ✅ 1 | 2023-08-19 |
| [1학년](https://www.acmicpc.net/problem/5557) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_1%ED%95%99%EB%85%84.md) | ✅ 1 | 2023-09-18 |
| [도로의개수](https://www.acmicpc.net/problem/1577) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EB%8F%84%EB%A1%9C%EC%9D%98%EA%B0%9C%EC%88%98.md) | ✅ 1 | 2024-05-24 |
| [동전](https://www.acmicpc.net/problem/9084) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EB%8F%99%EC%A0%84.md) | ✅ 1 | 2023-09-05 |
| [동전2](https://www.acmicpc.net/problem/2294) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EB%8F%99%EC%A0%842.md) | ✅ 1 | 2024-01-06 |
| [수강과목](https://www.acmicpc.net/problem/17845) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EC%88%98%EA%B0%95%EA%B3%BC%EB%AA%A9.md) | ✅ 1 | 2023-10-25 |
| [알약](https://www.acmicpc.net/problem/4811) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EC%95%8C%EC%95%BD.md) | ✅ 1 | 2024-05-04 |
| [조짜기](https://www.acmicpc.net/problem/2229) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EC%A1%B0%EC%A7%9C%EA%B8%B0.md) | ✅ 1 | 2024-03-27 |
| [진우의달여행(Large)](https://www.acmicpc.net/problem/17485) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%EC%A7%84%EC%9A%B0%EC%9D%98%EB%8B%AC%EC%97%AC%ED%96%89(Large).md) | ✅ 1 | 2024-05-12 |
| [퇴사2](https://www.acmicpc.net/problem/15486) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_%ED%87%B4%EC%82%AC2.md) | ✅ 1 | 2023-09-06 |
| [Coins](https://www.acmicpc.net/problem/3067) | 백준 | Gold 5 | [풀이](dynamic_programming/BOJ_G5_Coins.md) | ✅ 1 | 2023-10-14 |
| [1,2,3더하기9](https://www.acmicpc.net/problem/16195) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_1%2C2%2C3%EB%8D%94%ED%95%98%EA%B8%B09.md) | ✅ 1 | 2023-08-11 |
| [가장큰감소부분수열](https://www.acmicpc.net/problem/17216) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_%EA%B0%80%EC%9E%A5%ED%81%B0%EA%B0%90%EC%86%8C%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4.md) | ✅ 1 | 2023-08-28 |
| [쉬운계단수](https://www.acmicpc.net/problem/10844) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_%EC%89%AC%EC%9A%B4%EA%B3%84%EB%8B%A8%EC%88%98.md) | ✅ 1 | 2023-07-14 |
| [오르막수](https://www.acmicpc.net/problem/11057) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_%EC%98%A4%EB%A5%B4%EB%A7%89%EC%88%98.md) | ✅ 1 | 2025-04-27 |
| [징검다리건너기(large)](https://www.acmicpc.net/problem/22871) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_%EC%A7%95%EA%B2%80%EB%8B%A4%EB%A6%AC%EA%B1%B4%EB%84%88%EA%B8%B0(large).md) | ✅ 1 | 2024-12-29 |
| [카드구매하기2](https://www.acmicpc.net/problem/16194) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_%EC%B9%B4%EB%93%9C%EA%B5%AC%EB%A7%A4%ED%95%98%EA%B8%B02.md) | ✅ 1 | 2026-01-25 |
| [BOJ거리](https://www.acmicpc.net/problem/12026) | 백준 | Silver 1 | [풀이](dynamic_programming/BOJ_S1_BOJ%EA%B1%B0%EB%A6%AC.md) | ✅ 1 | 2025-11-23 |
| [격자상의경로](https://www.acmicpc.net/problem/10164) | 백준 | Silver 2 | [풀이](dynamic_programming/BOJ_S2_%EA%B2%A9%EC%9E%90%EC%83%81%EC%9D%98%EA%B2%BD%EB%A1%9C.md) | ✅ 1 | 2026-04-19 |
| [민균이의계략](https://www.acmicpc.net/problem/11568) | 백준 | Silver 2 | [풀이](dynamic_programming/BOJ_S2_%EB%AF%BC%EA%B7%A0%EC%9D%B4%EC%9D%98%EA%B3%84%EB%9E%B5.md) | ✅ 1 | 2023-07-29 |
| [수익](https://www.acmicpc.net/problem/4097) | 백준 | Silver 2 | [풀이](dynamic_programming/BOJ_S2_%EC%88%98%EC%9D%B5.md) | ✅ 1 | 2026-02-15 |
| [안녕](https://www.acmicpc.net/problem/1535) | 백준 | Silver 2 | [풀이](dynamic_programming/BOJ_S2_%EC%95%88%EB%85%95.md) | ✅ 1 | 2025-05-18 |
| [연속합](https://www.acmicpc.net/problem/1912) | 백준 | Silver 2 | [풀이](dynamic_programming/BOJ_S2_%EC%97%B0%EC%86%8D%ED%95%A9.md) | ✅ 1 | 2024-11-10 |
| [2xn타일링](https://www.acmicpc.net/problem/11726) | 백준 | Silver 3 | [풀이](dynamic_programming/BOJ_S3_2xn%ED%83%80%EC%9D%BC%EB%A7%81.md) | ✅ 1 | 2025-11-16 |
| [진우의달여행(Small)](https://www.acmicpc.net/problem/17484) | 백준 | Silver 3 | [풀이](dynamic_programming/BOJ_S3_%EC%A7%84%EC%9A%B0%EC%9D%98%EB%8B%AC%EC%97%AC%ED%96%89(Small).md) | ✅ 1 | 2024-09-22 |
| [FourSquares](https://www.acmicpc.net/problem/17626) | 백준 | Silver 3 | [풀이](dynamic_programming/BOJ_S3_FourSquares.md) | ✅ 1 | 2025-09-14 |
| [억억단을외우자](https://school.programmers.co.kr/learn/courses/30/lessons/138475) | 프로그래머스 | Lv. 3 | [풀이](dynamic_programming/PG_LV3_%EC%96%B5%EC%96%B5%EB%8B%A8%EC%9D%84%EC%99%B8%EC%9A%B0%EC%9E%90.md) | ✅ 1 | 2023-06-06 |
| [에어컨](https://school.programmers.co.kr/learn/courses/30/lessons/214289) | 프로그래머스 | Lv. 3 | [풀이](dynamic_programming/PG_LV3_%EC%97%90%EC%96%B4%EC%BB%A8.md) | ✅ 1 | 2023-07-27 |

</details>

<details>
<summary><b>투 포인터</b> (24)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [합이0인네정수](https://www.acmicpc.net/problem/7453) | 백준 | Gold 2 | [풀이](two_pointer/BOJ_G2_%ED%95%A9%EC%9D%B40%EC%9D%B8%EB%84%A4%EC%A0%95%EC%88%98.md) | ✅ 2 | 2023-08-07 |
| [같이눈사람만들래](https://www.acmicpc.net/problem/20366) | 백준 | Gold 3 | [풀이](two_pointer/BOJ_G3_%EA%B0%99%EC%9D%B4%EB%88%88%EC%82%AC%EB%9E%8C%EB%A7%8C%EB%93%A4%EB%9E%98.md) | ✅ 2 | 2023-11-14 |
| [세용액](https://www.acmicpc.net/problem/2473) | 백준 | Gold 3 | [풀이](two_pointer/BOJ_G3_%EC%84%B8%EC%9A%A9%EC%95%A1.md) | ✅ 1 | 2023-08-25 |
| [소수의연속합](https://www.acmicpc.net/problem/1644) | 백준 | Gold 3 | [풀이](two_pointer/BOJ_G3_%EC%86%8C%EC%88%98%EC%9D%98%EC%97%B0%EC%86%8D%ED%95%A9.md) | ✅ 2 | 2023-08-13 |
| [고냥이](https://www.acmicpc.net/problem/16472) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%EA%B3%A0%EB%83%A5%EC%9D%B4.md) | ✅ 1 | 2024-03-09 |
| [도둑](https://www.acmicpc.net/problem/13422) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%EB%8F%84%EB%91%91.md) | ✅ 1 | 2023-09-02 |
| [문자열생성](https://www.acmicpc.net/problem/6137) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%EB%AC%B8%EC%9E%90%EC%97%B4%EC%83%9D%EC%84%B1.md) | ✅ 1 | 2023-11-30 |
| [부분합](https://www.acmicpc.net/problem/1806) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%EB%B6%80%EB%B6%84%ED%95%A9.md) | ✅ 1 | 2023-08-17 |
| [팀빌딩](https://www.acmicpc.net/problem/22945) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%ED%8C%80%EB%B9%8C%EB%94%A9.md) | ✅ 1 | 2023-10-30 |
| [합이0](https://www.acmicpc.net/problem/3151) | 백준 | Gold 4 | [풀이](two_pointer/BOJ_G4_%ED%95%A9%EC%9D%B40.md) | ✅ 1 | 2023-12-26 |
| [가장긴짝수연속한부분수열(large)](https://www.acmicpc.net/problem/22862) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%EA%B0%80%EC%9E%A5%EA%B8%B4%EC%A7%9D%EC%88%98%EC%97%B0%EC%86%8D%ED%95%9C%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4(large).md) | ✅ 1 | 2023-12-29 |
| [두수의합](https://www.acmicpc.net/problem/9024) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%EB%91%90%EC%88%98%EC%9D%98%ED%95%A9.md) | ✅ 1 | 2023-12-09 |
| [수고르기](https://www.acmicpc.net/problem/2230) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%EC%88%98%EA%B3%A0%EB%A5%B4%EA%B8%B0.md) | ✅ 2 | 2024-04-12 |
| [용액](https://www.acmicpc.net/problem/2467) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%EC%9A%A9%EC%95%A1.md) | ✅ 1 | 2023-08-08 |
| [용액합성하기](https://www.acmicpc.net/problem/14921) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%EC%9A%A9%EC%95%A1%ED%95%A9%EC%84%B1%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-09-30 |
| [회문](https://www.acmicpc.net/problem/17609) | 백준 | Gold 5 | [풀이](two_pointer/BOJ_G5_%ED%9A%8C%EB%AC%B8.md) | ✅ 1 | 2024-01-22 |
| [회전초밥](https://www.acmicpc.net/problem/2531) | 백준 | Silver 1 | [풀이](two_pointer/BOJ_S1_%ED%9A%8C%EC%A0%84%EC%B4%88%EB%B0%A5.md) | ✅ 1 | 2024-07-20 |
| [가장긴짝수연속한부분수열(small)](https://www.acmicpc.net/problem/22857) | 백준 | Silver 2 | [풀이](two_pointer/BOJ_S2_%EA%B0%80%EC%9E%A5%EA%B8%B4%EC%A7%9D%EC%88%98%EC%97%B0%EC%86%8D%ED%95%9C%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4(small).md) | ✅ 2 | 2025-05-31 |
| [먹을것인가먹힐것인가](https://www.acmicpc.net/problem/7795) | 백준 | Silver 3 | [풀이](two_pointer/BOJ_S3_%EB%A8%B9%EC%9D%84%EA%B2%83%EC%9D%B8%EA%B0%80%EB%A8%B9%ED%9E%90%EA%B2%83%EC%9D%B8%EA%B0%80.md) | ✅ 1 | 2024-08-25 |
| [대칭차집합](https://www.acmicpc.net/problem/1269) | 백준 | Silver 4 | [풀이](two_pointer/BOJ_S4_%EB%8C%80%EC%B9%AD%EC%B0%A8%EC%A7%91%ED%95%A9.md) | ✅ 2 | 2023-07-06 |
| [가장긴팰린드롬](https://school.programmers.co.kr/learn/courses/30/lessons/12904) | 프로그래머스 | Lv. 3 | [풀이](two_pointer/PG_LV3_%EA%B0%80%EC%9E%A5%EA%B8%B4%ED%8C%B0%EB%A6%B0%EB%93%9C%EB%A1%AC.md) | ✅ 1 | 2024-06-06 |
| [두큐합같게만들기](https://school.programmers.co.kr/learn/courses/30/lessons/118667) | 프로그래머스 | Lv. 2 | [풀이](two_pointer/PG_LV2_%EB%91%90%ED%81%90%ED%95%A9%EA%B0%99%EA%B2%8C%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2023-06-30 |
| [연속된부분수열의합](https://school.programmers.co.kr/learn/courses/30/lessons/178870) | 프로그래머스 | Lv. 2 | [풀이](two_pointer/PG_LV2_%EC%97%B0%EC%86%8D%EB%90%9C%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4%EC%9D%98%ED%95%A9.md) | ✅ 1 | 2023-06-11 |
| [크기가 작은 부분 문자열](https://school.programmers.co.kr/learn/courses/30/lessons/147355) | 프로그래머스 | Lv. 1 | [풀이](two_pointer/PG_LV1_%ED%81%AC%EA%B8%B0%EA%B0%80%20%EC%9E%91%EC%9D%80%20%EB%B6%80%EB%B6%84%20%EB%AC%B8%EC%9E%90%EC%97%B4.md) | ✅ 1 | 2026-11-08 |

</details>

<details>
<summary><b>구현</b> (57)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [소용돌이예쁘게출력하기](https://www.acmicpc.net/problem/1022) | 백준 | Gold 3 | [풀이](implementation/BOJ_G3_%EC%86%8C%EC%9A%A9%EB%8F%8C%EC%9D%B4%EC%98%88%EC%81%98%EA%B2%8C%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2024-03-29 |
| [짠돌이호석](https://www.acmicpc.net/problem/21277) | 백준 | Gold 3 | [풀이](implementation/BOJ_G3_%EC%A7%A0%EB%8F%8C%EC%9D%B4%ED%98%B8%EC%84%9D.md) | ✅ 1 | 2024-01-07 |
| [독서실거리두기](https://www.acmicpc.net/problem/20665) | 백준 | Gold 4 | [풀이](implementation/BOJ_G4_%EB%8F%85%EC%84%9C%EC%8B%A4%EA%B1%B0%EB%A6%AC%EB%91%90%EA%B8%B0.md) | ✅ 1 | 2024-01-29 |
| [드래곤앤던전](https://www.acmicpc.net/problem/16434) | 백준 | Gold 4 | [풀이](implementation/BOJ_G4_%EB%93%9C%EB%9E%98%EA%B3%A4%EC%95%A4%EB%8D%98%EC%A0%84.md) | ✅ 1 | 2023-07-23 |
| [램프](https://www.acmicpc.net/problem/1034) | 백준 | Gold 4 | [풀이](implementation/BOJ_G4_%EB%9E%A8%ED%94%84.md) | ✅ 1 | 2024-01-15 |
| [테트로미노](https://www.acmicpc.net/problem/14500) | 백준 | Gold 4 | [풀이](implementation/BOJ_G4_%ED%85%8C%ED%8A%B8%EB%A1%9C%EB%AF%B8%EB%85%B8.md) | ✅ 1 | 2024-04-06 |
| [0만들기](https://www.acmicpc.net/problem/7490) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_0%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2026-01-04 |
| [리모컨](https://www.acmicpc.net/problem/1107) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%EB%A6%AC%EB%AA%A8%EC%BB%A8.md) | ✅ 2 | 2024-04-17 |
| [소트](https://www.acmicpc.net/problem/1083) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%EC%86%8C%ED%8A%B8.md) | ✅ 1 | 2024-03-20 |
| [제곱수찾기](https://www.acmicpc.net/problem/1025) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%EC%A0%9C%EA%B3%B1%EC%88%98%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2024-03-22 |
| [카드섞기](https://www.acmicpc.net/problem/21315) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%EC%B9%B4%EB%93%9C%EC%84%9E%EA%B8%B0.md) | ✅ 1 | 2024-02-21 |
| [톱니바퀴(2)](https://www.acmicpc.net/problem/15662) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%ED%86%B1%EB%8B%88%EB%B0%94%ED%80%B4(2).md) | ✅ 1 | 2024-05-07 |
| [틱택토](https://www.acmicpc.net/problem/7682) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%ED%8B%B1%ED%83%9D%ED%86%A0.md) | ✅ 1 | 2024-02-26 |
| [피자굽기](https://www.acmicpc.net/problem/1756) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_%ED%94%BC%EC%9E%90%EA%B5%BD%EA%B8%B0.md) | ✅ 1 | 2024-05-06 |
| [AC](https://www.acmicpc.net/problem/5430) | 백준 | Gold 5 | [풀이](implementation/BOJ_G5_AC.md) | ✅ 1 | 2024-05-05 |
| [단축키지정](https://www.acmicpc.net/problem/1283) | 백준 | Silver 1 | [풀이](implementation/BOJ_S1_%EB%8B%A8%EC%B6%95%ED%82%A4%EC%A7%80%EC%A0%95.md) | ✅ 1 | 2024-04-27 |
| [배열 돌리기](https://acmicpc.net/problem/17276) | 백준 | Silver 1 | [풀이](implementation/BOJ_S1_%EB%B0%B0%EC%97%B4%20%EB%8F%8C%EB%A6%AC%EA%B8%B0.md) | ✅ 1 | 2026-11-29 |
| [샤워실바닥깔기(Small)](https://www.acmicpc.net/problem/14600) | 백준 | Silver 1 | [풀이](implementation/BOJ_S1_%EC%83%A4%EC%9B%8C%EC%8B%A4%EB%B0%94%EB%8B%A5%EA%B9%94%EA%B8%B0(Small).md) | ✅ 1 | 2025-07-13 |
| [유성](https://www.acmicpc.net/problem/10703) | 백준 | Silver 1 | [풀이](implementation/BOJ_S1_%EC%9C%A0%EC%84%B1.md) | ✅ 1 | 2025-06-22 |
| [히오스프로게이머](https://www.acmicpc.net/problem/16564) | 백준 | Silver 1 | [풀이](implementation/BOJ_S1_%ED%9E%88%EC%98%A4%EC%8A%A4%ED%94%84%EB%A1%9C%EA%B2%8C%EC%9D%B4%EB%A8%B8.md) | ✅ 1 | 2025-08-17 |
| [늑대와올바른단어](https://www.acmicpc.net/problem/13022) | 백준 | Silver 2 | [풀이](implementation/BOJ_S2_%EB%8A%91%EB%8C%80%EC%99%80%EC%98%AC%EB%B0%94%EB%A5%B8%EB%8B%A8%EC%96%B4.md) | ✅ 1 | 2026-03-15 |
| [소가정보섬에올라온이유](https://www.acmicpc.net/problem/17128) | 백준 | Silver 2 | [풀이](implementation/BOJ_S2_%EC%86%8C%EA%B0%80%EC%A0%95%EB%B3%B4%EC%84%AC%EC%97%90%EC%98%AC%EB%9D%BC%EC%98%A8%EC%9D%B4%EC%9C%A0.md) | ✅ 1 | 2023-07-28 |
| [출석체크](https://www.acmicpc.net/problem/20438) | 백준 | Silver 2 | [풀이](implementation/BOJ_S2_%EC%B6%9C%EC%84%9D%EC%B2%B4%ED%81%AC.md) | ✅ 1 | 2025-07-06 |
| [그래픽스퀴즈](https://www.acmicpc.net/problem/2876) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4%ED%80%B4%EC%A6%88.md) | ✅ 1 | 2024-12-01 |
| [달팽이](https://www.acmicpc.net/problem/1913) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_%EB%8B%AC%ED%8C%BD%EC%9D%B4.md) | ✅ 1 | 2024-11-23 |
| [에리-카드](https://www.acmicpc.net/problem/15728) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_%EC%97%90%EB%A6%AC-%EC%B9%B4%EB%93%9C.md) | ❌ 1 → ✅ 1 | 2024-11-17 |
| [원상복구(small)](https://www.acmicpc.net/problem/22858) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_%EC%9B%90%EC%83%81%EB%B3%B5%EA%B5%AC(small).md) | ✅ 1 | 2026-03-22 |
| [JavavsC++](https://www.acmicpc.net/problem/3613) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_JavavsC%2B%2B.md) | ✅ 1 | 2025-08-24 |
| [NBA농구](https://www.acmicpc.net/problem/2852) | 백준 | Silver 3 | [풀이](implementation/BOJ_S3_NBA%EB%86%8D%EA%B5%AC.md) | ✅ 1 | 2025-08-09 |
| [동방프로젝트(Small)](https://www.acmicpc.net/problem/14594) | 백준 | Silver 4 | [풀이](implementation/BOJ_S4_%EB%8F%99%EB%B0%A9%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8(Small).md) | ✅ 1 | 2026-03-08 |
| [베스트앨범](https://school.programmers.co.kr/learn/courses/30/lessons/42579) | 프로그래머스 | Lv. 3 | [풀이](implementation/PG_LV3_%EB%B2%A0%EC%8A%A4%ED%8A%B8%EC%95%A8%EB%B2%94.md) | ✅ 1 | 2023-04-30 |
| [표현가능한이진트리](https://school.programmers.co.kr/learn/courses/30/lessons/150367) | 프로그래머스 | Lv. 3 | [풀이](implementation/PG_LV3_%ED%91%9C%ED%98%84%EA%B0%80%EB%8A%A5%ED%95%9C%EC%9D%B4%EC%A7%84%ED%8A%B8%EB%A6%AC.md) | ✅ 1 | 2023-05-05 |
| [과제진행하기](https://school.programmers.co.kr/learn/courses/30/lessons/176962) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EA%B3%BC%EC%A0%9C%EC%A7%84%ED%96%89%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-04-01 |
| [롤케이크자르기](https://school.programmers.co.kr/learn/courses/30/lessons/132265) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EB%A1%A4%EC%BC%80%EC%9D%B4%ED%81%AC%EC%9E%90%EB%A5%B4%EA%B8%B0.md) | ✅ 1 | 2023-11-13 |
| [시소짝꿍](https://school.programmers.co.kr/learn/courses/30/lessons/152996) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EC%8B%9C%EC%86%8C%EC%A7%9D%EA%BF%8D.md) | ✅ 1 | 2023-09-23 |
| [연속부분수열합의개수](https://school.programmers.co.kr/learn/courses/30/lessons/131701) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EC%97%B0%EC%86%8D%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4%ED%95%A9%EC%9D%98%EA%B0%9C%EC%88%98.md) | ✅ 1 | 2023-06-14 |
| [인사고과](https://school.programmers.co.kr/learn/courses/30/lessons/152995) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EC%9D%B8%EC%82%AC%EA%B3%A0%EA%B3%BC.md) | ✅ 1 | 2023-05-06 |
| [주차요금계산](https://school.programmers.co.kr/learn/courses/30/lessons/92341) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%EC%A3%BC%EC%B0%A8%EC%9A%94%EA%B8%88%EA%B3%84%EC%82%B0.md) | ✅ 1 | 2023-09-19 |
| [할인행사](https://school.programmers.co.kr/learn/courses/30/lessons/131127) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%ED%95%A0%EC%9D%B8%ED%96%89%EC%82%AC.md) | ✅ 1 | 2023-06-17 |
| [혼자놀기의달인](https://school.programmers.co.kr/learn/courses/30/lessons/131130) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_%ED%98%BC%EC%9E%90%EB%86%80%EA%B8%B0%EC%9D%98%EB%8B%AC%EC%9D%B8.md) | ✅ 1 | 2024-01-28 |
| [n^2배열자르기](https://school.programmers.co.kr/learn/courses/30/lessons/87390) | 프로그래머스 | Lv. 2 | [풀이](implementation/PG_LV2_n%5E2%EB%B0%B0%EC%97%B4%EC%9E%90%EB%A5%B4%EA%B8%B0.md) | ✅ 1 | 2023-07-03 |
| [가장 많이 받은 선물](https://school.programmers.co.kr/learn/courses/30/lessons/258712) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EA%B0%80%EC%9E%A5%20%EB%A7%8E%EC%9D%B4%20%EB%B0%9B%EC%9D%80%20%EC%84%A0%EB%AC%BC.md) | ✅ 1 | 2026-07-04 |
| [가장가까운같은글자](https://school.programmers.co.kr/learn/courses/30/lessons/142086) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EA%B0%80%EC%9E%A5%EA%B0%80%EA%B9%8C%EC%9A%B4%EA%B0%99%EC%9D%80%EA%B8%80%EC%9E%90.md) | ✅ 1 | 2026-06-20 |
| [개인정보 수집 유효기간](https://school.programmers.co.kr/learn/courses/30/lessons/150370) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%20%EC%88%98%EC%A7%91%20%EC%9C%A0%ED%9A%A8%EA%B8%B0%EA%B0%84.md) | ✅ 1 | 2026-07-19 |
| [노란불신호등](https://school.programmers.co.kr/learn/courses/30/lessons/468371?language=javascript) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EB%85%B8%EB%9E%80%EB%B6%88%EC%8B%A0%ED%98%B8%EB%93%B1.md) | ✅ 1 | 2026-05-23 |
| [대충 만든 자판](https://school.programmers.co.kr/learn/courses/30/lessons/160586) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EB%8C%80%EC%B6%A9%20%EB%A7%8C%EB%93%A0%20%EC%9E%90%ED%8C%90.md) | ✅ 1 | 2026-07-11 |
| [동영상 재생기](https://school.programmers.co.kr/learn/courses/30/lessons/340213) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EB%8F%99%EC%98%81%EC%83%81%20%EC%9E%AC%EC%83%9D%EA%B8%B0.md) | ✅ 1 | 2026-10-18 |
| [문자열 나누기](https://school.programmers.co.kr/learn/courses/30/lessons/140108) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EB%AC%B8%EC%9E%90%EC%97%B4%20%EB%82%98%EB%88%84%EA%B8%B0.md) | ✅ 1 | 2026-08-02 |
| [바탕화면정리](https://school.programmers.co.kr/learn/courses/30/lessons/161990) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EB%B0%94%ED%83%95%ED%99%94%EB%A9%B4%EC%A0%95%EB%A6%AC.md) | ✅ 1 | 2026-06-28 |
| [성격 유형 검사하기](https://school.programmers.co.kr/learn/courses/30/lessons/118666) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EC%84%B1%EA%B2%A9%20%EC%9C%A0%ED%98%95%20%EA%B2%80%EC%82%AC%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-08-30 |
| [옹알이 (2)](https://school.programmers.co.kr/learn/courses/30/lessons/133499) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EC%98%B9%EC%95%8C%EC%9D%B4%20(2).md) | ✅ 1 | 2026-09-20 |
| [중요한단어를스포방지](https://school.programmers.co.kr/learn/courses/30/lessons/468370?language=javascript) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EC%A4%91%EC%9A%94%ED%95%9C%EB%8B%A8%EC%96%B4%EB%A5%BC%EC%8A%A4%ED%8F%AC%EB%B0%A9%EC%A7%80.md) | ✅ 1 | 2026-05-31 |
| [콜라 문제](https://school.programmers.co.kr/learn/courses/30/lessons/132267) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%EC%BD%9C%EB%9D%BC%20%EB%AC%B8%EC%A0%9C.md) | ✅ 1 | 2026-08-23 |
| [택배 상자 꺼내기](https://school.programmers.co.kr/learn/courses/30/lessons/389478) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%ED%83%9D%EB%B0%B0%20%EC%83%81%EC%9E%90%20%EA%BA%BC%EB%82%B4%EA%B8%B0.md) | ✅ 1 | 2026-10-11 |
| [푸드 파이트 대회](https://school.programmers.co.kr/learn/courses/30/lessons/134240) | 프로그래머스 | Lv. 1 | [풀이](implementation/PG_LV1_%ED%91%B8%EB%93%9C%20%ED%8C%8C%EC%9D%B4%ED%8A%B8%20%EB%8C%80%ED%9A%8C.md) | ✅ 1 | 2026-11-01 |
| [유전법칙](https://school.programmers.co.kr/learn/courses/15008/lessons/121685) | 프로그래머스 | PCCP | [풀이](implementation/PG_PCCP_%EC%9C%A0%EC%A0%84%EB%B2%95%EC%B9%99.md) | ✅ 1 | 2023-09-07 |
| [카페확장](https://school.programmers.co.kr/learn/courses/15009/lessons/121689) | 프로그래머스 | PCCP | [풀이](implementation/PG_PCCP_%EC%B9%B4%ED%8E%98%ED%99%95%EC%9E%A5.md) | ✅ 1 | 2023-09-08 |

</details>

<details>
<summary><b>그래프 탐색</b> (21)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [산책(small)](https://www.acmicpc.net/problem/22868) | 백준 | Gold 3 | [풀이](graph_traversal/BOJ_G3_%EC%82%B0%EC%B1%85(small).md) | ✅ 1 | 2024-04-07 |
| [텀프로젝트](https://www.acmicpc.net/problem/9466) | 백준 | Gold 3 | [풀이](graph_traversal/BOJ_G3_%ED%85%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8.md) | ✅ 1 | 2023-08-16 |
| [가장가까운공통조상](https://www.acmicpc.net/problem/3584) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EA%B0%80%EC%9E%A5%EA%B0%80%EA%B9%8C%EC%9A%B4%EA%B3%B5%ED%86%B5%EC%A1%B0%EC%83%81.md) | ✅ 2 | 2023-10-15 |
| [샘터](https://www.acmicpc.net/problem/18513) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%83%98%ED%84%B0.md) | ✅ 1 | 2024-03-13 |
| [숨바꼭질4](https://www.acmicpc.net/problem/13913) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%88%A8%EB%B0%94%EA%BC%AD%EC%A7%884.md) | ✅ 1 | 2023-10-11 |
| [암벽등반](https://www.acmicpc.net/problem/2412) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%95%94%EB%B2%BD%EB%93%B1%EB%B0%98.md) | ✅ 1 | 2024-04-21 |
| [여행](https://www.acmicpc.net/problem/2157) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%97%AC%ED%96%89.md) | ✅ 1 | 2024-04-25 |
| [이모티콘](https://www.acmicpc.net/problem/14226) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%9D%B4%EB%AA%A8%ED%8B%B0%EC%BD%98.md) | ✅ 1 | 2023-12-18 |
| [이분그래프](https://www.acmicpc.net/problem/1707) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%9D%B4%EB%B6%84%EA%B7%B8%EB%9E%98%ED%94%84.md) | ✅ 1 | 2023-11-11 |
| [적의적](https://www.acmicpc.net/problem/12893) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%EC%A0%81%EC%9D%98%EC%A0%81.md) | ✅ 2 | 2023-12-28 |
| [퍼레이드](https://www.acmicpc.net/problem/16168) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_%ED%8D%BC%EB%A0%88%EC%9D%B4%EB%93%9C.md) | ✅ 1 | 2024-02-01 |
| [DSLR](https://www.acmicpc.net/problem/9019) | 백준 | Gold 4 | [풀이](graph_traversal/BOJ_G4_DSLR.md) | ✅ 1 | 2024-06-08 |
| [골목대장호석](https://www.acmicpc.net/problem/20168) | 백준 | Gold 5 | [풀이](graph_traversal/BOJ_G5_%EA%B3%A8%EB%AA%A9%EB%8C%80%EC%9E%A5%ED%98%B8%EC%84%9D.md) | ✅ 1 | 2025-09-28 |
| [노드사이의거리](https://www.acmicpc.net/problem/1240) | 백준 | Gold 5 | [풀이](graph_traversal/BOJ_G5_%EB%85%B8%EB%93%9C%EC%82%AC%EC%9D%B4%EC%9D%98%EA%B1%B0%EB%A6%AC.md) | ✅ 1 | 2023-09-25 |
| [나이트의이동](https://www.acmicpc.net/problem/7562) | 백준 | Silver 1 | [풀이](graph_traversal/BOJ_S1_%EB%82%98%EC%9D%B4%ED%8A%B8%EC%9D%98%EC%9D%B4%EB%8F%99.md) | ✅ 1 | 2024-09-01 |
| [돌다리](https://www.acmicpc.net/problem/12761) | 백준 | Silver 1 | [풀이](graph_traversal/BOJ_S1_%EB%8F%8C%EB%8B%A4%EB%A6%AC.md) | ✅ 1 | 2025-09-21 |
| [스타트링크](https://www.acmicpc.net/problem/5014) | 백준 | Silver 1 | [풀이](graph_traversal/BOJ_S1_%EC%8A%A4%ED%83%80%ED%8A%B8%EB%A7%81%ED%81%AC.md) | ✅ 1 | 2023-10-16 |
| [효율적인해킹](https://www.acmicpc.net/problem/1325) | 백준 | Silver 1 | [풀이](graph_traversal/BOJ_S1_%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8%ED%95%B4%ED%82%B9.md) | ✅ 2 | 2023-09-01 |
| [점프점프](https://www.acmicpc.net/problem/14248) | 백준 | Silver 2 | [풀이](graph_traversal/BOJ_S2_%EC%A0%90%ED%94%84%EC%A0%90%ED%94%84.md) | ✅ 1 | 2023-07-08 |
| [양과늑대](https://school.programmers.co.kr/learn/courses/30/lessons/92343) | 프로그래머스 | Lv. 3 | [풀이](graph_traversal/PG_LV3_%EC%96%91%EA%B3%BC%EB%8A%91%EB%8C%80.md) | ✅ 1 | 2023-06-27 |
| [숫자변환하기](https://school.programmers.co.kr/learn/courses/30/lessons/154538) | 프로그래머스 | Lv. 2 | [풀이](graph_traversal/PG_LV2_%EC%88%AB%EC%9E%90%EB%B3%80%ED%99%98%ED%95%98%EA%B8%B0.md) | ✅ 4 | 2023-03-19 |

</details>

<details>
<summary><b>완전탐색</b> (4)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [N으로만들기](https://www.acmicpc.net/problem/17255) | 백준 | Gold 4 | [풀이](brute_force/BOJ_G4_N%EC%9C%BC%EB%A1%9C%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2024-01-04 |
| [감소하는수](https://www.acmicpc.net/problem/1038) | 백준 | Gold 5 | [풀이](brute_force/BOJ_G5_%EA%B0%90%EC%86%8C%ED%95%98%EB%8A%94%EC%88%98.md) | ✅ 1 | 2023-10-19 |
| [줄어드는수](https://www.acmicpc.net/problem/1174) | 백준 | Gold 5 | [풀이](brute_force/BOJ_G5_%EC%A4%84%EC%96%B4%EB%93%9C%EB%8A%94%EC%88%98.md) | ✅ 1 | 2024-01-08 |
| [홀수홀릭호석](https://www.acmicpc.net/problem/20164) | 백준 | Gold 5 | [풀이](brute_force/BOJ_G5_%ED%99%80%EC%88%98%ED%99%80%EB%A6%AD%ED%98%B8%EC%84%9D.md) | ✅ 1 | 2024-04-29 |

</details>

<details>
<summary><b>시뮬레이션</b> (36)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [구슬탈출](https://www.acmicpc.net/problem/13459) | 백준 | Gold 1 | [풀이](simulation/BOJ_G1_%EA%B5%AC%EC%8A%AC%ED%83%88%EC%B6%9C.md) | ✅ 1 | 2023-07-01 |
| [로봇](https://www.acmicpc.net/problem/1726) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EB%A1%9C%EB%B4%87.md) | ✅ 1 | 2024-02-07 |
| [마법사상어와파이어스톰](https://www.acmicpc.net/problem/20058) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EB%A7%88%EB%B2%95%EC%82%AC%EC%83%81%EC%96%B4%EC%99%80%ED%8C%8C%EC%9D%B4%EC%96%B4%EC%8A%A4%ED%86%B0.md) | ✅ 2 | 2023-09-28 |
| [미친아두이노](https://www.acmicpc.net/problem/8972) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EB%AF%B8%EC%B9%9C%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8.md) | ✅ 1 | 2024-04-01 |
| [벽부수고이동하기2](https://www.acmicpc.net/problem/14442) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EB%B2%BD%EB%B6%80%EC%88%98%EA%B3%A0%EC%9D%B4%EB%8F%99%ED%95%98%EA%B8%B02.md) | ✅ 1 | 2023-09-12 |
| [성곽](https://www.acmicpc.net/problem/2234) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EC%84%B1%EA%B3%BD.md) | ✅ 1 | 2024-01-09 |
| [연구소3](https://www.acmicpc.net/problem/17142) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EC%97%B0%EA%B5%AC%EC%86%8C3.md) | ✅ 1 | 2023-12-07 |
| [치즈](https://www.acmicpc.net/problem/2638) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%EC%B9%98%EC%A6%88.md) | ✅ 1 | 2023-08-12 |
| [피리부는사나이](https://www.acmicpc.net/problem/16724) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_%ED%94%BC%EB%A6%AC%EB%B6%80%EB%8A%94%EC%82%AC%EB%82%98%EC%9D%B4.md) | ✅ 1 | 2023-08-24 |
| [Baaaaaaaaaduk2(Easy)](https://www.acmicpc.net/problem/16988) | 백준 | Gold 3 | [풀이](simulation/BOJ_G3_Baaaaaaaaaduk2(Easy).md) | ✅ 1 | 2023-08-31 |
| [미로탈출](https://www.acmicpc.net/problem/14923) | 백준 | Gold 4 | [풀이](simulation/BOJ_G4_%EB%AF%B8%EB%A1%9C%ED%83%88%EC%B6%9C.md) | ✅ 1 | 2024-02-17 |
| [불!](https://www.acmicpc.net/problem/4179) | 백준 | Gold 4 | [풀이](simulation/BOJ_G4_%EB%B6%88!.md) | ✅ 1 | 2023-11-02 |
| [연구소2](https://www.acmicpc.net/problem/17141) | 백준 | Gold 4 | [풀이](simulation/BOJ_G4_%EC%97%B0%EA%B5%AC%EC%86%8C2.md) | ✅ 1 | 2024-03-07 |
| [주사위굴리기](https://www.acmicpc.net/problem/14499) | 백준 | Gold 4 | [풀이](simulation/BOJ_G4_%EC%A3%BC%EC%82%AC%EC%9C%84%EA%B5%B4%EB%A6%AC%EA%B8%B0.md) | ✅ 1 | 2024-02-14 |
| [PuyoPuyo](https://www.acmicpc.net/problem/11559) | 백준 | Gold 4 | [풀이](simulation/BOJ_G4_PuyoPuyo.md) | ✅ 1 | 2024-03-19 |
| [나의인생에는수학과함께](https://www.acmicpc.net/problem/17265) | 백준 | Gold 5 | [풀이](simulation/BOJ_G5_%EB%82%98%EC%9D%98%EC%9D%B8%EC%83%9D%EC%97%90%EB%8A%94%EC%88%98%ED%95%99%EA%B3%BC%ED%95%A8%EA%BB%98.md) | ✅ 1 | 2023-09-04 |
| [보물섬](https://www.acmicpc.net/problem/2589) | 백준 | Gold 5 | [풀이](simulation/BOJ_G5_%EB%B3%B4%EB%AC%BC%EC%84%AC.md) | ✅ 1 | 2023-10-02 |
| [토마토](https://www.acmicpc.net/problem/7569) | 백준 | Gold 5 | [풀이](simulation/BOJ_G5_%ED%86%A0%EB%A7%88%ED%86%A0.md) | ✅ 1 | 2024-04-10 |
| [그림](https://www.acmicpc.net/problem/1926) | 백준 | Silver 1 | [풀이](simulation/BOJ_S1_%EA%B7%B8%EB%A6%BC.md) | ✅ 1 | 2025-06-08 |
| [전쟁-전투](https://www.acmicpc.net/problem/1303) | 백준 | Silver 1 | [풀이](simulation/BOJ_S1_%EC%A0%84%EC%9F%81-%EC%A0%84%ED%88%AC.md) | ✅ 1 | 2025-10-26 |
| [점프왕쩰리(Large)](https://www.acmicpc.net/problem/16174) | 백준 | Silver 1 | [풀이](simulation/BOJ_S1_%EC%A0%90%ED%94%84%EC%99%95%EC%A9%B0%EB%A6%AC(Large).md) | ✅ 1 | 2025-05-25 |
| [후보 추천하기](https://acmicpc.net/problem/1713) | 백준 | Silver 1 | [풀이](simulation/BOJ_S1_%ED%9B%84%EB%B3%B4%20%EC%B6%94%EC%B2%9C%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-12-20 |
| [영상처리](https://www.acmicpc.net/problem/21938) | 백준 | Silver 2 | [풀이](simulation/BOJ_S2_%EC%98%81%EC%83%81%EC%B2%98%EB%A6%AC.md) | ✅ 1 | 2025-12-28 |
| [포탑부수기](https://www.codetree.ai/training-field/frequent-problems/problems/destroy-the-turret/description?page=3&pageSize=20) | 코드트리 | Gold 1 | [풀이](simulation/CT_G1_%ED%8F%AC%ED%83%91%EB%B6%80%EC%88%98%EA%B8%B0.md) | ✅ 1 | 2023-04-16 |
| [루돌프의반란](https://www.codetree.ai/training-field/frequent-problems/problems/rudolph-rebellion?&utm_source=clipboard&utm_medium=text) | 코드트리 | Gold 2 | [풀이](simulation/CT_G2_%EB%A3%A8%EB%8F%8C%ED%94%84%EC%9D%98%EB%B0%98%EB%9E%80.md) | ✅ 1 | 2023-12-04 |
| [싸움땅](https://www.codetree.ai/training-field/frequent-problems/problems/battle-ground/description?page=3&pageSize=20) | 코드트리 | Gold 2 | [풀이](simulation/CT_G2_%EC%8B%B8%EC%9B%80%EB%95%85.md) | ✅ 1 | 2023-04-08 |
| [코드트리빵](https://www.codetree.ai/training-field/frequent-problems/problems/codetree-mon-bread/description?page=3&pageSize=20) | 코드트리 | Gold 2 | [풀이](simulation/CT_G2_%EC%BD%94%EB%93%9C%ED%8A%B8%EB%A6%AC%EB%B9%B5.md) | ✅ 1 | 2023-04-08 |
| [메이즈러너](https://www.codetree.ai/training-field/frequent-problems/problems/maze-runner?&utm_source=clipboard&utm_medium=text) | 코드트리 | Gold 3 | [풀이](simulation/CT_G3_%EB%A9%94%EC%9D%B4%EC%A6%88%EB%9F%AC%EB%84%88.md) | ✅ 1 | 2023-12-08 |
| [왕실의기사대결](https://www.codetree.ai/training-field/frequent-problems/problems/royal-knight-duel?&utm_source=clipboard&utm_medium=text) | 코드트리 | Gold 3 | [풀이](simulation/CT_G3_%EC%99%95%EC%8B%A4%EC%9D%98%EA%B8%B0%EC%82%AC%EB%8C%80%EA%B2%B0.md) | ✅ 1 | 2023-12-03 |
| [경주로건설](https://school.programmers.co.kr/learn/courses/30/lessons/67259) | 프로그래머스 | Lv. 3 | [풀이](simulation/PG_LV3_%EA%B2%BD%EC%A3%BC%EB%A1%9C%EA%B1%B4%EC%84%A4.md) | ✅ 1 | 2024-06-16 |
| [리코쳇로봇](https://school.programmers.co.kr/learn/courses/30/lessons/169199) | 프로그래머스 | Lv. 2 | [풀이](simulation/PG_LV2_%EB%A6%AC%EC%BD%94%EC%B3%87%EB%A1%9C%EB%B4%87.md) | ✅ 1 | 2023-03-19 |
| [무인도여행](https://school.programmers.co.kr/learn/courses/30/lessons/154540) | 프로그래머스 | Lv. 2 | [풀이](simulation/PG_LV2_%EB%AC%B4%EC%9D%B8%EB%8F%84%EC%97%AC%ED%96%89.md) | ✅ 1 | 2023-06-15 |
| [미로탈출](https://school.programmers.co.kr/learn/courses/30/lessons/159993) | 프로그래머스 | Lv. 2 | [풀이](simulation/PG_LV2_%EB%AF%B8%EB%A1%9C%ED%83%88%EC%B6%9C.md) | ✅ 1 | 2023-04-01 |
| [프렌즈4블록](https://school.programmers.co.kr/learn/courses/30/lessons/17679) | 프로그래머스 | Lv. 2 | [풀이](simulation/PG_LV2_%ED%94%84%EB%A0%8C%EC%A6%884%EB%B8%94%EB%A1%9D.md) | ✅ 1 | 2023-11-12 |
| 보물지도 | 프로그래머스 | PCCP | [풀이](simulation/PG_PCCP_%EB%B3%B4%EB%AC%BC%EC%A7%80%EB%8F%84.md) | ✅ 1 | 2023-09-08 |
| [실습용로봇](https://school.programmers.co.kr/learn/courses/15009/lessons/121687) | 프로그래머스 | PCCP | [풀이](simulation/PG_PCCP_%EC%8B%A4%EC%8A%B5%EC%9A%A9%EB%A1%9C%EB%B4%87.md) | ✅ 1 | 2023-09-08 |

</details>

<details>
<summary><b>이분탐색</b> (14)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [K번째수](https://www.acmicpc.net/problem/1300) | 백준 | Gold 2 | [풀이](binary_search/BOJ_G2_K%EB%B2%88%EC%A7%B8%EC%88%98.md) | ✅ 1 | 2023-08-09 |
| [제자리멀리뛰기](https://www.acmicpc.net/problem/6209) | 백준 | Gold 3 | [풀이](binary_search/BOJ_G3_%EC%A0%9C%EC%9E%90%EB%A6%AC%EB%A9%80%EB%A6%AC%EB%9B%B0%EA%B8%B0.md) | ✅ 1 | 2024-03-05 |
| [공유기설치](https://www.acmicpc.net/problem/2110) | 백준 | Gold 4 | [풀이](binary_search/BOJ_G4_%EA%B3%B5%EC%9C%A0%EA%B8%B0%EC%84%A4%EC%B9%98.md) | ✅ 1 | 2023-08-01 |
| [사냥꾼](https://www.acmicpc.net/problem/8983) | 백준 | Gold 4 | [풀이](binary_search/BOJ_G4_%EC%82%AC%EB%83%A5%EA%BE%BC.md) | ✅ 1 | 2024-03-25 |
| [휴게소세우기](https://www.acmicpc.net/problem/1477) | 백준 | Gold 4 | [풀이](binary_search/BOJ_G4_%ED%9C%B4%EA%B2%8C%EC%86%8C%EC%84%B8%EC%9A%B0%EA%B8%B0.md) | ✅ 1 | 2024-01-05 |
| [흩날리는시험지속에서내평점이느껴진거야](https://www.acmicpc.net/problem/17951) | 백준 | Gold 4 | [풀이](binary_search/BOJ_G4_%ED%9D%A9%EB%82%A0%EB%A6%AC%EB%8A%94%EC%8B%9C%ED%97%98%EC%A7%80%EC%86%8D%EC%97%90%EC%84%9C%EB%82%B4%ED%8F%89%EC%A0%90%EC%9D%B4%EB%8A%90%EA%BB%B4%EC%A7%84%EA%B1%B0%EC%95%BC.md) | ✅ 1 | 2023-12-06 |
| [색종이와가위](https://www.acmicpc.net/problem/20444) | 백준 | Gold 5 | [풀이](binary_search/BOJ_G5_%EC%83%89%EC%A2%85%EC%9D%B4%EC%99%80%EA%B0%80%EC%9C%84.md) | ✅ 1 | 2023-11-03 |
| [입국심사](https://www.acmicpc.net/problem/3079) | 백준 | Gold 5 | [풀이](binary_search/BOJ_G5_%EC%9E%85%EA%B5%AD%EC%8B%AC%EC%82%AC.md) | ✅ 1 | 2024-04-16 |
| [케이크자르기](https://www.acmicpc.net/problem/17179) | 백준 | Gold 5 | [풀이](binary_search/BOJ_G5_%EC%BC%80%EC%9D%B4%ED%81%AC%EC%9E%90%EB%A5%B4%EA%B8%B0.md) | ✅ 1 | 2023-10-12 |
| [뒤풀이](https://www.acmicpc.net/problem/14575) | 백준 | Silver 1 | [풀이](binary_search/BOJ_S1_%EB%92%A4%ED%92%80%EC%9D%B4.md) | ✅ 1 | 2025-05-04 |
| [용돈관리](https://www.acmicpc.net/problem/6236) | 백준 | Silver 1 | [풀이](binary_search/BOJ_S1_%EC%9A%A9%EB%8F%88%EA%B4%80%EB%A6%AC.md) | ✅ 1 | 2025-07-26 |
| [과자 나눠주기](https://acmicpc.net/problem/16401) | 백준 | Silver 2 | [풀이](binary_search/BOJ_S2_%EA%B3%BC%EC%9E%90%20%EB%82%98%EB%88%A0%EC%A3%BC%EA%B8%B0.md) | ✅ 1 | 2026-12-27 |
| [선분위의점](https://www.acmicpc.net/problem/11663) | 백준 | Silver 3 | [풀이](binary_search/BOJ_S3_%EC%84%A0%EB%B6%84%EC%9C%84%EC%9D%98%EC%A0%90.md) | ✅ 1 | 2025-11-30 |
| [이상한술집](https://www.acmicpc.net/problem/13702) | 백준 | Silver 3 | [풀이](binary_search/BOJ_S3_%EC%9D%B4%EC%83%81%ED%95%9C%EC%88%A0%EC%A7%91.md) | ✅ 1 | 2023-07-09 |

</details>

<details>
<summary><b>백트래킹</b> (30)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [가르침](https://www.acmicpc.net/problem/1062) | 백준 | Gold 4 | [풀이](backtracking/BOJ_G4_%EA%B0%80%EB%A5%B4%EC%B9%A8.md) | ✅ 1 | 2023-11-08 |
| [스도쿠](https://www.acmicpc.net/problem/2580) | 백준 | Gold 4 | [풀이](backtracking/BOJ_G4_%EC%8A%A4%EB%8F%84%EC%BF%A0.md) | ✅ 1 | 2024-02-05 |
| [월드컵](https://www.acmicpc.net/problem/6987) | 백준 | Gold 4 | [풀이](backtracking/BOJ_G4_%EC%9B%94%EB%93%9C%EC%BB%B5.md) | ✅ 1 | 2023-09-13 |
| [계란으로계란치기](https://www.acmicpc.net/problem/16987) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EA%B3%84%EB%9E%80%EC%9C%BC%EB%A1%9C%EA%B3%84%EB%9E%80%EC%B9%98%EA%B8%B0.md) | ✅ 1 | 2024-04-18 |
| [괄호제거](https://www.acmicpc.net/problem/2800) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EA%B4%84%ED%98%B8%EC%A0%9C%EA%B1%B0.md) | ✅ 1 | 2023-07-07 |
| [랭퍼든수열쟁이야!!](https://www.acmicpc.net/problem/15918) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EB%9E%AD%ED%8D%BC%EB%93%A0%EC%88%98%EC%97%B4%EC%9F%81%EC%9D%B4%EC%95%BC!!.md) | ✅ 1 | 2024-03-31 |
| [선발명단](https://www.acmicpc.net/problem/3980) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EC%84%A0%EB%B0%9C%EB%AA%85%EB%8B%A8.md) | ✅ 1 | 2023-08-27 |
| [순열장난](https://www.acmicpc.net/problem/10597) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EC%88%9C%EC%97%B4%EC%9E%A5%EB%82%9C.md) | ✅ 1 | 2024-03-01 |
| [암호만들기](https://www.acmicpc.net/problem/1759) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EC%95%94%ED%98%B8%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2023-10-03 |
| [애너그램](https://www.acmicpc.net/problem/6443) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EC%95%A0%EB%84%88%EA%B7%B8%EB%9E%A8.md) | ✅ 3 | 2023-09-24 |
| [캠프준비](https://www.acmicpc.net/problem/16938) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_%EC%BA%A0%ED%94%84%EC%A4%80%EB%B9%84.md) | ✅ 1 | 2023-11-01 |
| [ZOAC](https://www.acmicpc.net/problem/16719) | 백준 | Gold 5 | [풀이](backtracking/BOJ_G5_ZOAC.md) | ✅ 2 | 2024-03-21 |
| [1,2,3더하기2](https://www.acmicpc.net/problem/12101) | 백준 | Silver 1 | [풀이](backtracking/BOJ_S1_1%2C2%2C3%EB%8D%94%ED%95%98%EA%B8%B02.md) | ✅ 1 | 2025-04-20 |
| [개구리1](https://www.acmicpc.net/problem/15566) | 백준 | Silver 1 | [풀이](backtracking/BOJ_S1_%EA%B0%9C%EA%B5%AC%EB%A6%AC1.md) | ✅ 1 | 2024-07-28 |
| [친구팰린드롬](https://www.acmicpc.net/problem/15270) | 백준 | Silver 1 | [풀이](backtracking/BOJ_S1_%EC%B9%9C%EA%B5%AC%ED%8C%B0%EB%A6%B0%EB%93%9C%EB%A1%AC.md) | ✅ 1 | 2026-01-11 |
| [행운의문자열](https://www.acmicpc.net/problem/1342) | 백준 | Silver 1 | [풀이](backtracking/BOJ_S1_%ED%96%89%EC%9A%B4%EC%9D%98%EB%AC%B8%EC%9E%90%EC%97%B4.md) | ✅ 1 | 2023-08-29 |
| [비밀번호](https://www.acmicpc.net/problem/13908) | 백준 | Silver 2 | [풀이](backtracking/BOJ_S2_%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8.md) | ✅ 1 | 2023-07-30 |
| [연산자끼워넣기(2)](https://www.acmicpc.net/problem/15658) | 백준 | Silver 2 | [풀이](backtracking/BOJ_S2_%EC%97%B0%EC%82%B0%EC%9E%90%EB%81%BC%EC%9B%8C%EB%84%A3%EA%B8%B0(2).md) | ✅ 1 | 2025-10-18 |
| [차이를최대로](https://www.acmicpc.net/problem/10819) | 백준 | Silver 2 | [풀이](backtracking/BOJ_S2_%EC%B0%A8%EC%9D%B4%EB%A5%BC%EC%B5%9C%EB%8C%80%EB%A1%9C.md) | ✅ 1 | 2026-04-12 |
| [숫자야구](https://www.acmicpc.net/problem/2503) | 백준 | Silver 3 | [풀이](backtracking/BOJ_S3_%EC%88%AB%EC%9E%90%EC%95%BC%EA%B5%AC.md) | ✅ 1 | 2024-10-20 |
| [전공책](https://www.acmicpc.net/problem/16508) | 백준 | Silver 3 | [풀이](backtracking/BOJ_S3_%EC%A0%84%EA%B3%B5%EC%B1%85.md) | ✅ 1 | 2025-06-29 |
| [N과M(5)](https://www.acmicpc.net/problem/15654) | 백준 | Silver 3 | [풀이](backtracking/BOJ_S3_N%EA%B3%BCM(5).md) | ✅ 1 | 2023-07-04 |
| [N과M(8)](https://www.acmicpc.net/problem/15657) | 백준 | Silver 3 | [풀이](backtracking/BOJ_S3_N%EA%B3%BCM(8).md) | ✅ 1 | 2025-01-12 |
| [카드놓기](https://www.acmicpc.net/problem/5568) | 백준 | Silver 4 | [풀이](backtracking/BOJ_S4_%EC%B9%B4%EB%93%9C%EB%86%93%EA%B8%B0.md) | ✅ 1 | 2025-03-16 |
| [상담원인원](https://school.programmers.co.kr/learn/courses/30/lessons/214288) | 프로그래머스 | Lv. 3 | [풀이](backtracking/PG_LV3_%EC%83%81%EB%8B%B4%EC%9B%90%EC%9D%B8%EC%9B%90.md) | ✅ 1 | 2023-07-25 |
| [광물캐기](https://school.programmers.co.kr/learn/courses/30/lessons/172927) | 프로그래머스 | Lv. 2 | [풀이](backtracking/PG_LV2_%EA%B4%91%EB%AC%BC%EC%BA%90%EA%B8%B0.md) | ✅ 1 | 2023-03-25 |
| [이모티콘할인행사](https://school.programmers.co.kr/learn/courses/30/lessons/150368) | 프로그래머스 | Lv. 2 | [풀이](backtracking/PG_LV2_%EC%9D%B4%EB%AA%A8%ED%8B%B0%EC%BD%98%ED%95%A0%EC%9D%B8%ED%96%89%EC%82%AC.md) | ✅ 1 | 2023-04-21 |
| [삼총사](https://school.programmers.co.kr/learn/courses/30/lessons/131705) | 프로그래머스 | Lv. 1 | [풀이](backtracking/PG_LV1_%EC%82%BC%EC%B4%9D%EC%82%AC.md) | ✅ 1 | 2026-08-15 |
| [카드 뭉치](https://school.programmers.co.kr/learn/courses/30/lessons/159994) | 프로그래머스 | Lv. 1 | [풀이](backtracking/PG_LV1_%EC%B9%B4%EB%93%9C%20%EB%AD%89%EC%B9%98.md) | ✅ 1 | 2026-07-25 |
| [체육대회](https://school.programmers.co.kr/learn/courses/15008/lessons/121684) | 프로그래머스 | PCCP | [풀이](backtracking/PG_PCCP_%EC%B2%B4%EC%9C%A1%EB%8C%80%ED%9A%8C.md) | ✅ 1 | 2023-09-07 |

</details>

<details>
<summary><b>분할정복</b> (7)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [프렉탈평면](https://www.acmicpc.net/problem/1030) | 백준 | Gold 3 | [풀이](divide_and_conquer/BOJ_G3_%ED%94%84%EB%A0%89%ED%83%88%ED%8F%89%EB%A9%B4.md) | ✅ 2 | 2023-08-05 |
| [Moo게임](https://www.acmicpc.net/problem/5904) | 백준 | Gold 5 | [풀이](divide_and_conquer/BOJ_G5_Moo%EA%B2%8C%EC%9E%84.md) | ✅ 1 | 2024-01-25 |
| [색종이만들기](https://www.acmicpc.net/problem/2630) | 백준 | Silver 2 | [풀이](divide_and_conquer/BOJ_S2_%EC%83%89%EC%A2%85%EC%9D%B4%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2023-07-05 |
| [투에-모스문자열](https://www.acmicpc.net/problem/18222) | 백준 | Silver 2 | [풀이](divide_and_conquer/BOJ_S2_%ED%88%AC%EC%97%90-%EB%AA%A8%EC%8A%A4%EB%AC%B8%EC%9E%90%EC%97%B4.md) | ✅ 1 | 2025-06-15 |
| [222-풀링](https://www.acmicpc.net/problem/17829) | 백준 | Silver 3 | [풀이](divide_and_conquer/BOJ_S3_222-%ED%92%80%EB%A7%81.md) | ✅ 1 | 2025-12-14 |
| [칸토어집합](https://www.acmicpc.net/problem/4779) | 백준 | Silver 3 | [풀이](divide_and_conquer/BOJ_S3_%EC%B9%B8%ED%86%A0%EC%96%B4%EC%A7%91%ED%95%A9.md) | ✅ 1 | 2025-01-05 |
| [유사칸토어비트열](https://school.programmers.co.kr/learn/courses/30/lessons/148652) | 프로그래머스 | Lv. 2 | [풀이](divide_and_conquer/PG_LV2_%EC%9C%A0%EC%82%AC%EC%B9%B8%ED%86%A0%EC%96%B4%EB%B9%84%ED%8A%B8%EC%97%B4.md) | ✅ 1 | 2024-03-28 |

</details>

<details>
<summary><b>누적합</b> (16)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [나눌수있는부분수열](https://www.acmicpc.net/problem/3673) | 백준 | Gold 3 | [풀이](prefix_sum/BOJ_G3_%EB%82%98%EB%88%8C%EC%88%98%EC%9E%88%EB%8A%94%EB%B6%80%EB%B6%84%EC%88%98%EC%97%B4.md) | ✅ 1 | 2024-01-17 |
| [두배열의합](https://www.acmicpc.net/problem/2143) | 백준 | Gold 3 | [풀이](prefix_sum/BOJ_G3_%EB%91%90%EB%B0%B0%EC%97%B4%EC%9D%98%ED%95%A9.md) | ✅ 2 | 2024-04-08 |
| [프로그램](https://www.acmicpc.net/problem/2900) | 백준 | Gold 3 | [풀이](prefix_sum/BOJ_G3_%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8.md) | ✅ 1 | 2024-01-20 |
| [동작그만.밑장빼기냐](https://www.acmicpc.net/problem/20159) | 백준 | Gold 4 | [풀이](prefix_sum/BOJ_G4_%EB%8F%99%EC%9E%91%EA%B7%B8%EB%A7%8C.%EB%B0%91%EC%9E%A5%EB%B9%BC%EA%B8%B0%EB%83%90.md) | ✅ 1 | 2024-01-13 |
| [수들의합4](https://www.acmicpc.net/problem/2015) | 백준 | Gold 4 | [풀이](prefix_sum/BOJ_G4_%EC%88%98%EB%93%A4%EC%9D%98%ED%95%A94.md) | ✅ 1 | 2023-12-17 |
| [젊은날의생이여](https://www.acmicpc.net/problem/18866) | 백준 | Gold 4 | [풀이](prefix_sum/BOJ_G4_%EC%A0%8A%EC%9D%80%EB%82%A0%EC%9D%98%EC%83%9D%EC%9D%B4%EC%97%AC.md) | ✅ 1 | 2024-02-29 |
| [직사각형탈출](https://www.acmicpc.net/problem/16973) | 백준 | Gold 4 | [풀이](prefix_sum/BOJ_G4_%EC%A7%81%EC%82%AC%EA%B0%81%ED%98%95%ED%83%88%EC%B6%9C.md) | ✅ 1 | 2023-12-01 |
| [개똥벌레](https://www.acmicpc.net/problem/3020) | 백준 | Gold 5 | [풀이](prefix_sum/BOJ_G5_%EA%B0%9C%EB%98%A5%EB%B2%8C%EB%A0%88.md) | ✅ 1 | 2023-10-18 |
| [기차여행](https://www.acmicpc.net/problem/10713) | 백준 | Gold 5 | [풀이](prefix_sum/BOJ_G5_%EA%B8%B0%EC%B0%A8%EC%97%AC%ED%96%89.md) | ✅ 1 | 2023-11-15 |
| [사과나무](https://www.acmicpc.net/problem/20002) | 백준 | Gold 5 | [풀이](prefix_sum/BOJ_G5_%EC%82%AC%EA%B3%BC%EB%82%98%EB%AC%B4.md) | ✅ 1 | 2024-02-23 |
| [태상이의훈련소생활](https://www.acmicpc.net/problem/19951) | 백준 | Gold 5 | [풀이](prefix_sum/BOJ_G5_%ED%83%9C%EC%83%81%EC%9D%B4%EC%9D%98%ED%9B%88%EB%A0%A8%EC%86%8C%EC%83%9D%ED%99%9C.md) | ✅ 1 | 2024-01-14 |
| [행성탐사](https://www.acmicpc.net/problem/5549) | 백준 | Gold 5 | [풀이](prefix_sum/BOJ_G5_%ED%96%89%EC%84%B1%ED%83%90%EC%82%AC.md) | ✅ 1 | 2023-10-07 |
| [어두운건무서워](https://www.acmicpc.net/problem/16507) | 백준 | Silver 1 | [풀이](prefix_sum/BOJ_S1_%EC%96%B4%EB%91%90%EC%9A%B4%EA%B1%B4%EB%AC%B4%EC%84%9C%EC%9B%8C.md) | ✅ 1 | 2026-01-18 |
| [인간-컴퓨터상호작용](https://www.acmicpc.net/problem/16139) | 백준 | Silver 1 | [풀이](prefix_sum/BOJ_S1_%EC%9D%B8%EA%B0%84-%EC%BB%B4%ED%93%A8%ED%84%B0%EC%83%81%ED%98%B8%EC%9E%91%EC%9A%A9.md) | ✅ 1 | 2026-03-29 |
| [주지수](https://www.acmicpc.net/problem/15724) | 백준 | Silver 1 | [풀이](prefix_sum/BOJ_S1_%EC%A3%BC%EC%A7%80%EC%88%98.md) | ✅ 1 | 2024-09-29 |
| [파괴되지않은건물](https://school.programmers.co.kr/learn/courses/30/lessons/92344) | 프로그래머스 | Lv. 3 | [풀이](prefix_sum/PG_LV3_%ED%8C%8C%EA%B4%B4%EB%90%98%EC%A7%80%EC%95%8A%EC%9D%80%EA%B1%B4%EB%AC%BC.md) | ✅ 1 | 2023-11-22 |

</details>

<details>
<summary><b>문자열</b> (6)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [문자열게임2](https://www.acmicpc.net/problem/20437) | 백준 | Gold 5 | [풀이](string/BOJ_G5_%EB%AC%B8%EC%9E%90%EC%97%B4%EA%B2%8C%EC%9E%842.md) | ✅ 1 | 2023-09-29 |
| [문자열잘라내기](https://www.acmicpc.net/problem/2866) | 백준 | Gold 5 | [풀이](string/BOJ_G5_%EB%AC%B8%EC%9E%90%EC%97%B4%EC%9E%98%EB%9D%BC%EB%82%B4%EA%B8%B0.md) | ✅ 1 | 2024-02-24 |
| [IPv6](https://www.acmicpc.net/problem/3107) | 백준 | Gold 5 | [풀이](string/BOJ_G5_IPv6.md) | ✅ 1 | 2023-11-27 |
| [크로스워드퍼즐쳐다보기](https://www.acmicpc.net/problem/3005) | 백준 | Silver 2 | [풀이](string/BOJ_S2_%ED%81%AC%EB%A1%9C%EC%8A%A4%EC%9B%8C%EB%93%9C%ED%8D%BC%EC%A6%90%EC%B3%90%EB%8B%A4%EB%B3%B4%EA%B8%B0.md) | ✅ 1 | 2023-07-10 |
| [둘만의암호](https://school.programmers.co.kr/learn/courses/30/lessons/155652) | 프로그래머스 | Lv. 1 | [풀이](string/PG_LV1_%EB%91%98%EB%A7%8C%EC%9D%98%EC%95%94%ED%98%B8.md) | ✅ 1 | 2026-05-03 |
| [외톨이알파벳](https://school.programmers.co.kr/learn/courses/15008/lessons/121683) | 프로그래머스 | PCCP | [풀이](string/PG_PCCP_%EC%99%B8%ED%86%A8%EC%9D%B4%EC%95%8C%ED%8C%8C%EB%B2%B3.md) | ✅ 1 | 2023-09-07 |

</details>

<details>
<summary><b>최단거리</b> (24)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [도로검문](https://www.acmicpc.net/problem/2307) | 백준 | Gold 1 | [풀이](shortest_path/BOJ_G1_%EB%8F%84%EB%A1%9C%EA%B2%80%EB%AC%B8.md) | ✅ 1 | 2023-08-02 |
| [백양로브레이크](https://www.acmicpc.net/problem/11562) | 백준 | Gold 3 | [풀이](shortest_path/BOJ_G3_%EB%B0%B1%EC%96%91%EB%A1%9C%EB%B8%8C%EB%A0%88%EC%9D%B4%ED%81%AC.md) | ✅ 2 | 2024-04-02 |
| [역사](https://www.acmicpc.net/problem/1613) | 백준 | Gold 3 | [풀이](shortest_path/BOJ_G3_%EC%97%AD%EC%82%AC.md) | ✅ 1 | 2024-01-30 |
| [가운데에서만나기](https://www.acmicpc.net/problem/21940) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%EA%B0%80%EC%9A%B4%EB%8D%B0%EC%97%90%EC%84%9C%EB%A7%8C%EB%82%98%EA%B8%B0.md) | ✅ 1 | 2023-10-23 |
| [떡돌리기](https://www.acmicpc.net/problem/20007) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%EB%96%A1%EB%8F%8C%EB%A6%AC%EA%B8%B0.md) | ✅ 1 | 2024-04-11 |
| [명제증명](https://www.acmicpc.net/problem/2224) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%EB%AA%85%EC%A0%9C%EC%A6%9D%EB%AA%85.md) | ✅ 1 | 2023-07-31 |
| [민준이와마산그리고건우](https://www.acmicpc.net/problem/18223) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%EB%AF%BC%EC%A4%80%EC%9D%B4%EC%99%80%EB%A7%88%EC%82%B0%EA%B7%B8%EB%A6%AC%EA%B3%A0%EA%B1%B4%EC%9A%B0.md) | ✅ 2 | 2024-01-23 |
| [운동](https://www.acmicpc.net/problem/1956) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%EC%9A%B4%EB%8F%99.md) | ✅ 1 | 2023-11-19 |
| [키순서](https://www.acmicpc.net/problem/2458) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%ED%82%A4%EC%88%9C%EC%84%9C.md) | ✅ 1 | 2024-02-20 |
| [타임머신](https://www.acmicpc.net/problem/11657) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%ED%83%80%EC%9E%84%EB%A8%B8%EC%8B%A0.md) | ✅ 1 | 2024-04-30 |
| [트리의기둥과가지](https://www.acmicpc.net/problem/20924) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%ED%8A%B8%EB%A6%AC%EC%9D%98%EA%B8%B0%EB%91%A5%EA%B3%BC%EA%B0%80%EC%A7%80.md) | ✅ 1 | 2024-01-11 |
| [해킹](https://www.acmicpc.net/problem/10282) | 백준 | Gold 4 | [풀이](shortest_path/BOJ_G4_%ED%95%B4%ED%82%B9.md) | ✅ 1 | 2024-05-16 |
| [간선이어가기2](https://www.acmicpc.net/problem/14284) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%EA%B0%84%EC%84%A0%EC%9D%B4%EC%96%B4%EA%B0%80%EA%B8%B02.md) | ✅ 1 | 2023-12-30 |
| [끝나지않는파티](https://www.acmicpc.net/problem/11265) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%EB%81%9D%EB%82%98%EC%A7%80%EC%95%8A%EB%8A%94%ED%8C%8C%ED%8B%B0.md) | ✅ 1 | 2023-09-17 |
| [백도어](https://www.acmicpc.net/problem/17396) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%EB%B0%B1%EB%8F%84%EC%96%B4.md) | ✅ 1 | 2023-10-10 |
| 택배배송 | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%ED%83%9D%EB%B0%B0%EB%B0%B0%EC%86%A1.md) | ✅ 1 | 2024-08-18 |
| [텔레포트3](https://www.acmicpc.net/problem/12908) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%ED%85%94%EB%A0%88%ED%8F%AC%ED%8A%B83.md) | ✅ 1 | 2023-09-20 |
| [호석이두마리치킨](https://www.acmicpc.net/problem/21278) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%ED%98%B8%EC%84%9D%EC%9D%B4%EB%91%90%EB%A7%88%EB%A6%AC%EC%B9%98%ED%82%A8.md) | ✅ 1 | 2024-05-23 |
| [회장뽑기](https://www.acmicpc.net/problem/2660) | 백준 | Gold 5 | [풀이](shortest_path/BOJ_G5_%ED%9A%8C%EC%9E%A5%EB%BD%91%EA%B8%B0.md) | ✅ 1 | 2024-04-23 |
| [지름길](https://www.acmicpc.net/problem/1446) | 백준 | Silver 1 | [풀이](shortest_path/BOJ_S1_%EC%A7%80%EB%A6%84%EA%B8%B8.md) | ✅ 1 | 2023-07-02 |
| [등산코스정하기](https://school.programmers.co.kr/learn/courses/30/lessons/118669) | 프로그래머스 | Lv. 3 | [풀이](shortest_path/PG_LV3_%EB%93%B1%EC%82%B0%EC%BD%94%EC%8A%A4%EC%A0%95%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2023-06-05 |
| [부대복귀](https://school.programmers.co.kr/learn/courses/30/lessons/132266) | 프로그래머스 | Lv. 3 | [풀이](shortest_path/PG_LV3_%EB%B6%80%EB%8C%80%EB%B3%B5%EA%B7%80.md) | ✅ 1 | 2023-06-04 |
| [코딩테스트공부](https://school.programmers.co.kr/learn/courses/30/lessons/118668) | 프로그래머스 | Lv. 3 | [풀이](shortest_path/PG_LV3_%EC%BD%94%EB%94%A9%ED%85%8C%EC%8A%A4%ED%8A%B8%EA%B3%B5%EB%B6%80.md) | ✅ 1 | 2023-06-19 |
| [합승택시요금](https://school.programmers.co.kr/learn/courses/30/lessons/72413) | 프로그래머스 | Lv. 3 | [풀이](shortest_path/PG_LV3_%ED%95%A9%EC%8A%B9%ED%83%9D%EC%8B%9C%EC%9A%94%EA%B8%88.md) | ✅ 1 | 2023-06-28 |

</details>

<details>
<summary><b>위상정렬</b> (2)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [음악프로그램](https://www.acmicpc.net/problem/2623) | 백준 | Gold 3 | [풀이](topological_sorting/BOJ_G3_%EC%9D%8C%EC%95%85%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8.md) | ✅ 1 | 2023-08-14 |
| [ACMCraft](https://www.acmicpc.net/problem/1005) | 백준 | Gold 3 | [풀이](topological_sorting/BOJ_G3_ACMCraft.md) | ❌ 1 → ✅ 1 | 2023-08-20 |

</details>

<details>
<summary><b>분리집합</b> (5)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [로봇조립](https://www.acmicpc.net/problem/18116) | 백준 | Gold 4 | [풀이](disjoint_set/BOJ_G4_%EB%A1%9C%EB%B4%87%EC%A1%B0%EB%A6%BD.md) | ✅ 1 | 2023-12-31 |
| [민서의응급수술](https://www.acmicpc.net/problem/20955) | 백준 | Gold 4 | [풀이](disjoint_set/BOJ_G4_%EB%AF%BC%EC%84%9C%EC%9D%98%EC%9D%91%EA%B8%89%EC%88%98%EC%88%A0.md) | ✅ 1 | 2024-01-26 |
| [친구비](https://www.acmicpc.net/problem/16562) | 백준 | Gold 4 | [풀이](disjoint_set/BOJ_G4_%EC%B9%9C%EA%B5%AC%EB%B9%84.md) | ✅ 1 | 2023-11-20 |
| [여러분의다리가되어드리겠습니다!](https://www.acmicpc.net/problem/17352) | 백준 | Gold 5 | [풀이](disjoint_set/BOJ_G5_%EC%97%AC%EB%9F%AC%EB%B6%84%EC%9D%98%EB%8B%A4%EB%A6%AC%EA%B0%80%EB%90%98%EC%96%B4%EB%93%9C%EB%A6%AC%EA%B2%A0%EC%8A%B5%EB%8B%88%EB%8B%A4!.md) | ✅ 1 | 2024-03-06 |
| [표병합](https://school.programmers.co.kr/learn/courses/30/lessons/150366) | 프로그래머스 | Lv. 3 | [풀이](disjoint_set/PG_LV3_%ED%91%9C%EB%B3%91%ED%95%A9.md) | ✅ 1 | 2023-09-14 |

</details>

<details>
<summary><b>최소 스패닝 트리</b> (4)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [나만안되는연애](https://www.acmicpc.net/problem/14621) | 백준 | Gold 3 | [풀이](minimum_spanning_tree/BOJ_G3_%EB%82%98%EB%A7%8C%EC%95%88%EB%90%98%EB%8A%94%EC%97%B0%EC%95%A0.md) | ✅ 1 | 2024-03-03 |
| [별자리만들기](https://www.acmicpc.net/problem/4386) | 백준 | Gold 3 | [풀이](minimum_spanning_tree/BOJ_G3_%EB%B3%84%EC%9E%90%EB%A6%AC%EB%A7%8C%EB%93%A4%EA%B8%B0.md) | ✅ 1 | 2023-08-23 |
| [우주신과의교감](https://www.acmicpc.net/problem/1774) | 백준 | Gold 3 | [풀이](minimum_spanning_tree/BOJ_G3_%EC%9A%B0%EC%A3%BC%EC%8B%A0%EA%B3%BC%EC%9D%98%EA%B5%90%EA%B0%90.md) | ✅ 1 | 2024-02-11 |
| [MST게임](https://www.acmicpc.net/problem/16202) | 백준 | Gold 3 | [풀이](minimum_spanning_tree/BOJ_G3_MST%EA%B2%8C%EC%9E%84.md) | ✅ 1 | 2024-04-28 |

</details>

<details>
<summary><b>트라이</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [휴대폰자판](https://www.acmicpc.net/problem/5670) | 백준 | Platinum 4 | [풀이](trie/BOJ_P4_%ED%9C%B4%EB%8C%80%ED%8F%B0%EC%9E%90%ED%8C%90.md) | ✅ 2 | 2023-08-04 |

</details>

## 🗃️ SQL

### 📊 요약

총 **7** 문제를 풀었습니다.

| 사이트 | 문제 수 | 난이도 분포 |
| --- | --- | --- |
| [프로그래머스](https://school.programmers.co.kr) | 7 | Lv. 2 4 · Lv. 1 3 |

### 🗂️ 유형별 문제 수

> 유형은 각 풀이 파일의 `유형:` 줄을 따릅니다.

| # | 유형 | 이럴 때 여기 | 문제 수 |
| --- | --- | --- | --- |
| 00 | SELECT | 조건(WHERE)과 정렬(ORDER BY)로 원하는 행·열을 골라냄 | 1 |
| 01 | SUM, MAX, MIN | 집계 함수로 합계·최댓값·최솟값·개수를 구함 | 2 |
| 02 | GROUP BY | 그룹별로 묶어 집계하고 HAVING으로 거름 | 1 |
| 03 | IS NULL | NULL 판별과 대체(IFNULL, COALESCE)가 핵심 | 1 |
| 04 | JOIN | 여러 테이블을 키로 연결함 (서브쿼리로 연결하는 것 포함) | 1 |
| 05 | String, Date | 문자열 가공이나 날짜 계산·포맷이 핵심 | 1 |

### 🕒 최근 푼 문제

| 문제 | 사이트 | 난이도 | 유형 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- | --- |
| [이름에 el이 들어가는 동물 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/59047) | 프로그래머스 | Lv. 2 | String, Date | [풀이](sql/PG_LV2_%EC%9D%B4%EB%A6%84%EC%97%90%20el%EC%9D%B4%20%EB%93%A4%EC%96%B4%EA%B0%80%EB%8A%94%20%EB%8F%99%EB%AC%BC%20%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |
| [조건에 맞는 도서와 저자 리스트 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/144854) | 프로그래머스 | Lv. 2 | JOIN | [풀이](sql/PG_LV2_%EC%A1%B0%EA%B1%B4%EC%97%90%20%EB%A7%9E%EB%8A%94%20%EB%8F%84%EC%84%9C%EC%99%80%20%EC%A0%80%EC%9E%90%20%EB%A6%AC%EC%8A%A4%ED%8A%B8%20%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |
| [중복 제거하기](https://school.programmers.co.kr/learn/courses/30/lessons/59408) | 프로그래머스 | Lv. 2 | SUM, MAX, MIN | [풀이](sql/PG_LV2_%EC%A4%91%EB%B3%B5%20%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |
| [가장 비싼 상품 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/131697) | 프로그래머스 | Lv. 1 | SUM, MAX, MIN | [풀이](sql/PG_LV1_%EA%B0%80%EC%9E%A5%20%EB%B9%84%EC%8B%BC%20%EC%83%81%ED%92%88%20%EA%B5%AC%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |
| [동명 동물 수 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/59041) | 프로그래머스 | Lv. 2 | GROUP BY | [풀이](sql/PG_LV2_%EB%8F%99%EB%AA%85%20%EB%8F%99%EB%AC%BC%20%EC%88%98%20%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |
| [이름이 없는 동물의 아이디](https://school.programmers.co.kr/learn/courses/30/lessons/59039) | 프로그래머스 | Lv. 1 | IS NULL | [풀이](sql/PG_LV1_%EC%9D%B4%EB%A6%84%EC%9D%B4%20%EC%97%86%EB%8A%94%20%EB%8F%99%EB%AC%BC%EC%9D%98%20%EC%95%84%EC%9D%B4%EB%94%94.md) | ✅ 1 | 2026-11-20 |
| [흉부외과 또는 일반외과 의사 목록 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/132203) | 프로그래머스 | Lv. 1 | SELECT | [풀이](sql/PG_LV1_%ED%9D%89%EB%B6%80%EC%99%B8%EA%B3%BC%20%EB%98%90%EB%8A%94%20%EC%9D%BC%EB%B0%98%EC%99%B8%EA%B3%BC%20%EC%9D%98%EC%82%AC%20%EB%AA%A9%EB%A1%9D%20%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |

### 📚 전체 문제

<details>
<summary><b>SELECT</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [흉부외과 또는 일반외과 의사 목록 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/132203) | 프로그래머스 | Lv. 1 | [풀이](sql/PG_LV1_%ED%9D%89%EB%B6%80%EC%99%B8%EA%B3%BC%20%EB%98%90%EB%8A%94%20%EC%9D%BC%EB%B0%98%EC%99%B8%EA%B3%BC%20%EC%9D%98%EC%82%AC%20%EB%AA%A9%EB%A1%9D%20%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |

</details>

<details>
<summary><b>SUM, MAX, MIN</b> (2)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [중복 제거하기](https://school.programmers.co.kr/learn/courses/30/lessons/59408) | 프로그래머스 | Lv. 2 | [풀이](sql/PG_LV2_%EC%A4%91%EB%B3%B5%20%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |
| [가장 비싼 상품 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/131697) | 프로그래머스 | Lv. 1 | [풀이](sql/PG_LV1_%EA%B0%80%EC%9E%A5%20%EB%B9%84%EC%8B%BC%20%EC%83%81%ED%92%88%20%EA%B5%AC%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |

</details>

<details>
<summary><b>GROUP BY</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [동명 동물 수 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/59041) | 프로그래머스 | Lv. 2 | [풀이](sql/PG_LV2_%EB%8F%99%EB%AA%85%20%EB%8F%99%EB%AC%BC%20%EC%88%98%20%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2026-11-20 |

</details>

<details>
<summary><b>IS NULL</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [이름이 없는 동물의 아이디](https://school.programmers.co.kr/learn/courses/30/lessons/59039) | 프로그래머스 | Lv. 1 | [풀이](sql/PG_LV1_%EC%9D%B4%EB%A6%84%EC%9D%B4%20%EC%97%86%EB%8A%94%20%EB%8F%99%EB%AC%BC%EC%9D%98%20%EC%95%84%EC%9D%B4%EB%94%94.md) | ✅ 1 | 2026-11-20 |

</details>

<details>
<summary><b>JOIN</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [조건에 맞는 도서와 저자 리스트 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/144854) | 프로그래머스 | Lv. 2 | [풀이](sql/PG_LV2_%EC%A1%B0%EA%B1%B4%EC%97%90%20%EB%A7%9E%EB%8A%94%20%EB%8F%84%EC%84%9C%EC%99%80%20%EC%A0%80%EC%9E%90%20%EB%A6%AC%EC%8A%A4%ED%8A%B8%20%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |

</details>

<details>
<summary><b>String, Date</b> (1)</summary>

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [이름에 el이 들어가는 동물 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/59047) | 프로그래머스 | Lv. 2 | [풀이](sql/PG_LV2_%EC%9D%B4%EB%A6%84%EC%97%90%20el%EC%9D%B4%20%EB%93%A4%EC%96%B4%EA%B0%80%EB%8A%94%20%EB%8F%99%EB%AC%BC%20%EC%B0%BE%EA%B8%B0.md) | ✅ 1 | 2026-11-21 |

</details>

## ⏸️ 보류 중

| 문제 | 사이트 | 난이도 | 풀이 | 기록 | 날짜 |
| --- | --- | --- | --- | --- | --- |
| [사라지는발판](https://school.programmers.co.kr/learn/courses/30/lessons/92345) | 프로그래머스 | Lv. 3 | [풀이](z_HOLD/PG_LV3_%EC%82%AC%EB%9D%BC%EC%A7%80%EB%8A%94%EB%B0%9C%ED%8C%90.md) | - | 2023-11-24 |

## 🧩 직접 구현해 본 것

- [PriorityQueue](data_structure/EX_PriorityQueue.md) (자료구조)
- [Queue](data_structure/EX_Queue.md) (자료구조)

<!-- AUTO-GENERATED:END -->
