[BILLS](https://algospot.com/judge/problem/read/BILLS)

문제

After being retired from ACM-ICPC, Mr. R decided to quit studying computer science to become a farmer. This year, he harvested N cabbages, and the price of one cabbage is K won. R wants to sell all of these cabbages to the Farm Co-Op, but the Farm Co-Op has a rather complicated purchasing policy:

R can split the cabbages into any number of bunches, and sell them separately.
Every time R cells a bunch of cabbages, he has two ways to collect his earnings:
He can get a check: however, checks can be issued only for amounts multiple of 10,000 won, and the remaining money will be thrown away.
He can get the money wired to his bank account: however, the bank will take 10% as transaction fee and round down the remaining money to the nearest won.
So, how much money can Mr.R can get at most by selling all of the cabbages?

입력

The first line of the input file will contain the number of test cases, C. Each line consists of two integers, N and K.

C≤1,000

1≤N≤100,000,000

1≤K≤100,000,000

K×N≤231−1


출력

For each test case, print the maximum amount of money Mr.R can get.


예제 입력


4

10000 1

9999 1

4 9800

4 2700


예제 출력

10000

8999

35280

10000



***

[풀이1: 완전탐색으로 가능한가?]

우선 완전탐색으로 풀어본다.

배추 N 개중에 몇개를 수표로 구입하고, 몇개를 현금으로 구입하는 것이 이익인가? 에 대해, 배추 1개~N개까지 for loop 를 돌면서
최대 이익을 계산해본다. 최대 이익은 N * K 에서 (1)수표 구매시 손실금액 과 (2)현금 구매시 손실금액을 빼주어야 한다.

현금으로 i 개를 구입한다고 하면, 수표로는 (N - i) 개를 구입하게 됨
(1) 수표 구매시 손실금액 : ((N - i) * K) % 10000 원
(2) 현금 구매시 손실금액 : (i * K) * 0.1 원

for loop 를 돌면서 (1) + (2) 가 최소인 값을 구하면 됨.

***
[풀이2]

[풀이1] 의 문제는 N 이 최대 100,000,000 이기 때문에 시간안에 풀기가 어려움. (1) 수표 구매시 손실금액을 다시 생각해보자.
수표 구매시 손실금액은 무조건 0원 ~ 9999원 사이의 값이다. 즉 (1) 은 아무리 많아봐야 10000개 이상 나오지 못함.

그러면 (1) 수표 구매시 손실금액이 k 원인데, 현금 구매시 손실금액이 다른 경우가 발생할 수 있음
만약에 수표 구매시 손실금액이 k 원일때, 현금 구매시 손실금액이 i 개인 경우과, j 개인 경우가 있다고 치자. (i < j) 라고 하자.

이러한 경우 (1)의 금액은 동일한데, (2)의 금액은 서로 다르다. 손실금액이 최소인 경우는 무조건 i 가 최소이다.
즉 중복이 발생하더라도 (2) 현금 구매시 최소로 손실이 발생하는 i 개만 저장하면 되고, 다른 중복은 버려야 한다.

이것을 저장하기 위하여 arr[10000] 배열에 arr[k] = i 와 같이 정의하고,
k : 수표로 (N - i)개 구매시 손실금액인 k 원
i : 현금으로 i 개 구매시 최소로 손실이 발생하는 최소값 i 개

라고 하면 된다. 그리고 중요한 것은 k 값이 중복이 되는 순간에 해당 계산을 종료하면 된다. 왜냐하면 
배추가 2500원일경우 수표로 0개부터 구입시 손실금액은 0, 2500, 5000, 7500, 그리고 다시 0, 2500, ... 반복된다.
배추 가격이 소수라도 해도 (9017원) 손실금액은 0, 9017, 8034, 7051, 6068, ..., 0170,... 이렇게 최대 10000 안에서 반복될 수밖에 없다.
만약에 9017 값이 또다시 나온다면 그 다음 값은 분명히 8034 가 된다.
이에 중복이 나오면 거기서 break 로 빠져나오면 된다.
모듈러 계산에서 서로 다른 값이 최대 10000 번 이상 나올 수 없다는 것을 파악하는 것이 핵심이다!!!
