### MDP 개념 설명 영상 시청 (약 35분)
- https://www.youtube.com/watch?v=slNB5SdDNFI

## 챕터3: 유한 마르코프 결정 과정(Markov Decision Process) 을 읽고 다음의 질문에 대한 답변을 Slack에 적습니다 (~87p, 약 1시간)

### Bellman Expectation Equation 암기: v(s) (식 3.14)
- v(s) = E_pi[G_t|S_t=s] -> sigma_a pi(a|s) * sigma_s',r p(s',r|s,a)[r+gammaE_pi[G_t+1|S_t+1=s']]

### Bellman Optimality Equation 암기: v*(s) (식 3.19)
- v*(s) = max_a~A(s) q_pi,(s,a) -> max_a sigma_s',r p(s',r|s,a)[r+gammav_*(s')]

### Bellman Optimality Equation 암기: q*(s, a) (식 3.20)
- q*(s, a) = E[R_t+1 + gammamax_a' q_*(S_t+1, a')|S_t=s, A_t=a] 
           -> sigma_s',r p(s',r|s, a)[r+gammamax_a'q_*(s', a')]