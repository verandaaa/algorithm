https://acmicpc.net/problem/1713

# 핵심 아이디어

- 추천을 순서대로 하나씩 처리하며 사진틀의 상태를 따라간다. 사진틀은 `학생 번호 → { index, count }` Map으로 두어, 이미 걸린 학생인지 바로 확인하고 `count`만 올린다.
- 사진틀이 꽉 찼으면 추천 수(`count`)가 적은 순, 같으면 먼저 걸린(`index`가 작은) 순으로 정렬해 맨 앞 학생을 뺀다.
- 빠진 학생은 Map에서 통째로 지우므로, 다시 추천받으면 `count`가 1부터 새로 시작한다.

![img](../0_image/BOJ_S1_후보%20추천하기_1.svg)

# Pass 1 - JavaScript

```javascript
let input = require("fs").readFileSync("input.txt").toString().split("\n");
// let input = require("fs").readFileSync("/dev/stdin").toString().trim().split('\n');
let [n] = input[0].split(" ").map(Number);
let [m] = input[1].split(" ").map(Number);
let arr = input[2].split(" ").map(Number);
//<------------input
let answer = 0;

// 사진틀: 학생 번호 → { 걸린 시점(index), 추천 수(count) }
let map = new Map();

for (let i = 0; i < m; i++) {
  let x = arr[i];

  // 이미 걸려 있으면 자리는 그대로 두고 추천 수만 올린다
  if (map.has(x)) {
    map.get(x).count++;
    continue;
  } //
  // 빈자리가 없으면 추천 수가 가장 적은 학생을, 같으면 가장 오래된 학생을 뺀다
  if (map.size === n) {
    let list = Array.from(map, ([key, value]) => ({ key, value }));
    list.sort(
      (a, b) => a.value.count - b.value.count || a.value.index - b.value.index
    );
    map.delete(list[0].key);
  }
  // 새로 걸리는 학생은 추천 수를 1부터 센다
  map.set(x, { index: i, count: 1 });
}

// 남은 학생 번호를 오름차순으로 출력한다
let keys = Array.from(map, ([key, value]) => key);
answer = keys.sort((a, b) => a - b).join(" ");

console.log(answer);
```

# 막혔던 점 / 배운 점

- toSorted 를 사용하려고 했더니 런타임 에러가 발생했다.
- 채점 서버의 Node가 20 미만이면 에러가 나니 sort로 바꾸어야 한다.
