https://acmicpc.net/problem/17276

# 핵심 아이디어

- 움직이는 칸은 가운데에서 8방향 선 위에 있는 칸뿐이라, 거리 `r`마다 8칸을 방향 인덱스 `k`(시계 방향 순서의 `px`, `py`)로 나타낸다.
- 45°가 방향 한 칸이므로 `shift = degree / 45`를 8로 나눈 나머지만큼 `k`를 밀면 회전이 되고, 음수 각도는 `+ 8`로 보정한다.
- 원본 `map`에서 읽어 복사본 `newMap`에 쓰기 때문에, 옮기는 중에 값이 덮어써질 걱정이 없다.

![img](../0_image/BOJ_S1_배열%20돌리기_1.svg)

# Pass 1 - JavaScript

```javascript
let input = require("fs").readFileSync("input.txt").toString().split("\n");
// let input = require("fs").readFileSync("/dev/stdin").toString().trim().split('\n');
let [t] = input[0].split(" ").map(Number);
//<------------input
let answer = 0;

// 시계 방향 순서: 좌상 → 상 → 우상 → 우 → 우하 → 하 → 좌하 → 좌
const px = [-1, -1, -1, 0, 1, 1, 1, 0];
const py = [-1, 0, 1, 1, 1, 0, -1, -1];

let index = 1;
const out = [];

for (let tc = 0; tc < t; tc++) {
  const [n, degree] = input[index++].split(" ").map(Number);
  const map = input
    .slice(index, index + n)
    .map((v) => v.trim().split(" ").map(Number));
  index += n;

  const newMap = map.map((row) => [...row]); // 안 움직이는 칸 유지
  const mid = Math.floor(n / 2);
  const shift = (((degree / 45) % 8) + 8) % 8; // 음수 각도 처리

  for (let r = 1; r <= mid; r++) {
    for (let k = 0; k < 8; k++) {
      // 원래 칸 (k번째 방향으로 r칸 떨어진 곳)
      const x = mid + r * px[k];
      const y = mid + r * py[k];

      // 옮겨 갈 칸 (시계 방향으로 shift칸 넘어간 방향)
      const nk = (k + shift) % 8;
      const nx = mid + r * px[nk];
      const ny = mid + r * py[nk];

      newMap[nx][ny] = map[x][y];
    }
  }
  out.push(newMap.map((row) => row.join(" ")).join("\n"));
}

answer = out.join("\n");

console.log(answer);
```

# 막혔던 점 / 배운 점

- 처음에는 8방향 번호를 아무 순서로 매겨도 된다고 생각해서, 왼쪽 위부터 읽는 순서로 붙였다.
  ```
  1 2 3
  4 x 5
  6 7 8
  ```
- 이렇게 하면 번호 순서가 회전 순서와 달라서, `(k + shift) % 8`로 다음 방향을 구할 때 엉뚱한 칸으로 옮겨졌다.
- `px`, `py`는 **시계 방향으로 이어지는 순서**(좌상 → 상 → 우상 → 우 → 우하 → 하 → 좌하 → 좌)로 적어야 한다. 그래야 인덱스를 `shift`만큼 더하는 것만으로 45°씩 회전한다.
