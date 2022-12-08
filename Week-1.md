### 1. [문제이름](https://school.programmers.co.kr/learn/courses/30/lessons/문제번호)

-   푼 사람:
-   소요시간: 분
-   아이디어:
-   풀이
    -   어쩌고저쩌고

### 2. [기사 단원의 무기](https://school.programmers.co.kr/learn/courses/30/lessons/136798)

-   푼 사람: 신도희
-   소요시간: 40분
-   아이디어:
-   풀이

```js
function solution(number, limit, power) {
    // 답의 초깃값
    var answer = 0;
    // number는 기사 단원의 번호
    // 번호가 1번부터 number까지임
    for (let i = 1; i < number + 1; i++) {
        // 해당 번호의 기사 단원의 원래 힘을 구함
        let originPower = 0;
        // 2가 1을 제외한 가장 작은 약수이므로
        // 2로 나눈 값까지만 for문을 돌림
        for (let j = 1; j <= i / 2; j++) {
            if (i % j === 0) originPower += 1;
        }
        // 위의 코드에서 자기 자신의 값은 빠져있으므로
        // originPower에 1을 더한 값이 단원의 진짜 힘임
        // 단원의 진짜 힘이 limit 보다 크면 power를 answer에 더해줌
        // 단원의 진짜 힘이 limit 보다 작거나 같으면 진짜 힘을 anwer에 더해줌
        answer += originPower + 1 > limit ? power : originPower + 1;
    }
    return answer;
}
```

### 3. [사과장수](https://school.programmers.co.kr/learn/courses/30/lessons/135808)

-   푼 사람: 이예슬
-   소요시간: 15분
-   아이디어:
-   풀이

```js
function solution(k, m, score) {
    // 최대이익을 얻기 위해 내림차순으로 정렬한다.
    score.sort((a, b) => b - a);
    let answer = 0;
    //사과의 최저 점수에 해당하는 배열의 인덱스를 설정한다.
    //한 상자에 들어가는 사과 중 마지막에 해당 하는 사과의 점수
    let idx = m - 1;

    // 사과 상자의 수만큼 반복을 한다. 사과 상자는 꽉 차 있어야 하므로 Math.floor 사용
    for (let i = 0; i < Math.floor(score.length / m); i++) {
        // 사과의 최저 점수 * 갯수만큼 더해주기
        answer += score[idx] * m;
        idx += m;
    }

    return answer;
}
```

### 4. [푸드파이트 대회](https://school.programmers.co.kr/learn/courses/30/lessons/134240)

-   푼 사람: 설재혁
-   소요시간: 15분
-   아이디어: 단순 구현
-   풀이
```javascript
    function solution(food) {  
    let str = ''; // 정답 문자열
    const foods = food.slice(1); // 음식 개수 배열
    
    // 0을 기준으로 front와 behind의 음식의 수가 대칭을 이루기 때문에 front만 구하면 된다.
    // 음식의 수를 2로 나눈 몫만큼 정답 문자열(front 부분)에 추가해 나간다.
    foods.forEach((_, i) => str += String(i + 1).repeat(Math.floor(foods[i] / 2)))
    
    // 0을 기준으로 behind는 front 문자열을 뒤집은 것과 같으므로 아래와 같이 출력해 준다.
    return str + '0' + str.split('').reverse().join('');
}
``` 

### 5.[성격 유형 검사하기](https://school.programmers.co.kr/learn/courses/30/lessons/118666)

-   푼 사람: 김호진
-   소요시간: 30분
-   아이디어:
-   풀이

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

### 6. [신고 결과 받기](https://school.programmers.co.kr/learn/courses/30/lessons/92334)

-   푼 사람: 이예슬
-   소요시간: 40분
-   아이디어:
-   풀이

```js
// Set, Map을 사용한 풀이
function solution(id_list, report, k) {
    let answer = [];

    // 신고자들의 중복을 방지하기 위해 Set을 사용한다.
    // '사용자 신고자'로 되어 있는 string을 분리하여 [사용자, 신고자]로 만들어준다.
    let reports = [...new Set(report)].map((el) => el.split(" "));

    // 신고 당한 사용자 id의 Map
    let reportId = new Map();

    // 신고 횟수 카운트
    for ([, report] of reports) {
        //이미 map에 있으면 1을 더해주고 없으면 1
        reportId.set(report, reportId.get(report) + 1 || 1);
    }

    // 메일 발송 id Map
    let mailId = new Map();

    // 메일 발송 개수 카운트
    for ([user, report] of reports) {
        //신고 받은 횟수가 k보다 크거나 같을 경우 메일을 보낸다.
        if (reportId.get(report) >= k) {
            mailId.set(user, mailId.get(user) + 1 || 1);
        }
    }

    // 메일을 받지 않는 경우 0으로 해준다.
    answer = id_list.map((id) => mailId.get(id) || 0);

    return answer;
}
```
