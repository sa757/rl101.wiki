### Bandits Problem - 브런치 글을 읽습니다. (10분)
- https://brunch.co.kr/@chris-song/62

## 챕터2: 다중 선택 문제(Bandit problem) 를 읽고 다음의 질문에 대한 답변을 Slack에 적습니다 (~56p, 약 40분)

### 다중 선택 문제(bandits problem)이란 무엇인가요?
- 특정 시간마다 k개의 서로 다른 옵션이나 행동중 하나를 반복적으로 선택해야 할때, 그 결과로 나오는 정상확률분포를 따르는 보상의 총합을 최대화하는 문제를 의미함.

### 신뢰 상한 행동 선택(Upper Confidence Bound, UCB) 알고리즘의 공식 암기해서 적어주세요 (식 2.10)
- At = argmax~a[Qt(a)+c*sqrt(lnt/Nt(a))]

### 맥락적 다중 선택과 강화학습의 차이점에 대해서 설명해주세요. (p50 참조)
- 맥락적 다중선택문제는 각 행동이 바로 그 순간의 보상에만 영향을 준다는 점에서 강화학습과 차이가 있다. 강화학습은 그 순간의 보상에 더해서 다음상황에 영향을 미치는 것까지 고려한다.

### (선택) Thompson Sampling 브런치 글을 읽습니다. (20분)
- https://brunch.co.kr/@chris-song/66
