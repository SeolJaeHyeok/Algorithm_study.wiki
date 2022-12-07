### 1. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)
- 푼 사람: 
- 소요시간: 분
- 아이디어: 
- 풀이
  - 어쩌고저쩌고

### 2. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)
- 푼 사람: 
- 소요시간: 분
- 아이디어: 
- 풀이
  - 어쩌고저쩌고

### 3. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)
- 푼 사람: 
- 소요시간: 분
- 아이디어: 
- 풀이
  - 어쩌고저쩌고

### 4. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)
- 푼 사람: 
- 소요시간: 분
- 아이디어: 
- 풀이
  - 어쩌고저쩌고

### 5.[성격 유형 검사하기](https://school.programmers.co.kr/learn/courses/30/lessons/118666)
- 푼 사람: 김호진
- 소요시간: 30분
- 아이디어: 
- 풀이
```js
// 시작 (18시 50분) => 끝 (19시 20분)
const personalityType = {
  R: 0,
  T: 0,
  C: 0,
  F: 0,
  J: 0,
  M: 0,
  A: 0,
  N: 0,
};

const scores = {
  1: 3,
  2: 2,
  3: 1,
  4: 0,
  5: 1,
  6: 2,
  7: 3,
};

// 값을 비교하는 함수 ( 아스키 코드로 값을 비교한다 )
function compareFunc(type1, type2) {
  if (personalityType[type1] > personalityType[type2]) {
    return type1;
  }
  if (personalityType[type1] < personalityType[type2]) {
    return type2;
  }
  // 문자를 비교할때 타입1이 더 크면 뒤에 있는거고 작으면 앞에 있는거다.
  return type1 > type2 ? type2 : type1;
}

// chices => 1,2,3 / 앞에꺼 , 5,6,7 / 뒤에꺼 , 4 => 중간
function solution(surveys, choices) {
  let result = "";

  surveys.forEach((el, idx) => {
    // 4보다 큰것을 선택하면 뒤에꺼가 점수를 얻는다.
    // 그래서 el의 1번째 인덱스(뒤에꺼)에 접근해서 값을 증가시킨다.
    if (choices[idx] > 4) {
      personalityType[el[1]] += scores[String(choices[idx])];
      return;
    }
    // 4보다 작으면 앞에꺼 el의 0번쨰 인데스에 접근
    personalityType[el[0]] += scores[String(choices[idx])];
  });

  // 값을 만들었으니까 객체를 순회하면 첫번째랑 두번째를 비교해서 하나의 결과물을 만든다.
  result += compareFunc("R", "T");
  result += compareFunc("C", "F");
  result += compareFunc("J", "M");
  result += compareFunc("A", "N");

  return result;
}

console.log(solution(["AN", "CF", "MJ", "RT", "NA"], [5, 3, 2, 7, 5]));

```

### 6. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)
- 푼 사람: 
- 소요시간: 분
- 아이디어: 
- 풀이
  - 어쩌고저쩌고