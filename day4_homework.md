## 챕터4: 동적 프로그래밍(Dynamic Programming) 을 읽고 다음의 질문에 대한 답변을 Slack에 적습니다 (~110p, 약 1시간)

### Policy Evaluation에서 v(s) 업데이트 식 암기해서 적어주세요: (식 4.4, Bellman Expectation Equation과 동일)
- 정책평가 v(s) = E_pi[G_t|S_t=s] = sum_a pi(a|s) sum_s',a p(s',r|s,a)[r+gammav_pi(s')]

### Policy Improvement에서 pi(a|s) 업데이트 식 암기해서 적어주세요: (식 4.9)
- 정책향상 pi'(s) = argmax_a q_pi(s,a) = argmax_a sum_s',a p(s',r|s,a)[r+gammav_pi(s')]

### Value Iteration v(s) 업데이트 식 암기해서 적어주세요: (식: 4.10, Bellman Optimality Equation 과 동일)
- 가치반복 v_k+1(s) = max_a E[R_t+1 + gammav_k(S_t+1)|S_t=s, A_t=a] = max_a sum_s',r p(s',r|s,a)[r+gammav_k(s')]

### 일반화된 정책 반복(Generalized Policy Iteration, GPI)란 무엇인가요?
- 정책의 평가와 향상의 반복 주기나 세부사항과 관계없이 서로 상호작용하게하는 일반적인 밥업을 의미한다. 여기서 "정책"은 항상 가치함수의 측면에서 향상되고 있으며 "가치함수"는 항상 그 정책에 대한 가치함수로 귀결된다. 이 반복이 안정화되면 가치함수/정책모두 최적화 된 것이다.  
