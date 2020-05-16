## 챕터7: n-단계 부트스트랩을 읽고 다음 질문에 대한 답변을 Slack에 스레드로 적습니다. (~190p, 약 40분)
### n 단계 이득의 공식을 암기해서 적어주세요. (식 7.1)
- G_t:t+n = R_t+1 + gamma R_t+2 + ... + gammma^n-1 R_t+n + gammma^n R_t+n-1(S_t+n)

### n 단계 TD 업데이트 공식을 암기해서 적어주세요. (식 7.2)
- V_t+n(S_t) = V_t+n-1(S_t) + alpha[G_t:t+n - V_t+n-1(S_t)], 0<=t<T

### n 단계 SARSA 업데이트 공식을 암기해서 적어주세요. (식 7.5)
- Q_t+n(S_t, A_t) = Q_t+n-1(S_t, A_t) + alpha[G_t:t+n - Q_t+n-1(S_t, A_t)], 0<=t<T
