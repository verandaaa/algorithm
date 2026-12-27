https://acmicpc.net/problem/16401

# 핵심 아이디어

- 답인 과자 길이를 직접 구하지 않고, 길이를 `mid`로 정한 뒤 `n`명에게 하나씩 줄 수 있는지만 확인하는 파라메트릭 서치다. 과자 하나에서 길이 `mid`짜리는 `Math.floor(arr[i] / mid)`개 나온다.
- 길이가 길어질수록 만들 수 있는 개수(`count`)는 줄기만 하므로, 부족하면 더 짧은 쪽, 충분하면 `answer`에 적어 두고 더 긴 쪽만 보면 된다.
- 길이 1로도 `n`개가 안 나오면 `answer`가 한 번도 바뀌지 않아 0이 그대로 출력된다.

![img](../0_image/BOJ_S2_과자%20나눠주기_1.svg)

# Pass 1 - JavaScript

```javascript
let input = require("fs").readFileSync("input.txt").toString().split("\n");
// let input = require("fs").readFileSync("/dev/stdin").toString().trim().split('\n');
let [n, m] = input[0].split(" ").map(Number);
let arr = input[1].split(" ").map(Number);
//<------------input
let answer = 0;

// 과자 길이의 후보 범위: 가장 긴 과자보다 길게는 줄 수 없다
let min = 1;
let max = Math.max(...arr);

while (min <= max) {
  let mid = Math.floor((min + max) / 2);
  // 길이를 mid로 정했을 때 만들 수 있는 조각 수를 센다
  let count = 0;
  for (let i = 0; i < m; i++) {
    count += Math.floor(arr[i] / mid);
  }
  // 모자라면 길이를 줄이고, 충분하면 답으로 적어 둔 뒤 더 긴 길이를 찾아본다
  if (count < n) {
    max = mid - 1;
  } else {
    min = mid + 1;
    answer = mid;
  }
}

console.log(answer);
```

# 막혔던 점 / 배운 점

- `while (min <= max)`에서 `=`를 빼면 틀린다. `min === max`일 때 아직 확인하지 않은 후보가 하나 남아 있는데, 그 값을 검사하지 않고 끝나기 때문이다.
- 예: `n = 4`, `arr = [3, 7, 8]`이면 mid=4(부족) → mid=2(가능, `answer = 2`) 다음에 `min = max = 3`이 된다. 여기서 멈추면 2가 출력되지만, 3도 1+2+2=5개로 가능해서 정답은 3이다.
