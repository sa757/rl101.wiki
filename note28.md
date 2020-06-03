- 가치기반 강화학습 기법 : q-learning, deep q learning, sarsa
- 정책기반 강화학습 기법 : reinforce
- 정책 비평가 강화학습 : A3C(가치함수(평가할 때 씀), 정책함수(의사결정 내릴때 씀) 모두 업데이트)

- 가위바위보게임에서 value -based는 1/3, 1/3, 1/3로 수렴이 안되나(argmax이기 때문) policy-base는 가능하다.
- reinforce, Q-AC, Advantage AC, TD AC, TDlambda AC, Natual AC 공식 알고 있을 것.
### 정리
- 강화학습과 다른 지도/비지도 학습의 가장 큰 차이는 탐험과 활용의 존재임 + 보상이 있음
- policy는 환경에 따른 행동의 분포
- value function은 현 상태의 가치+미래가치(디스카운트) 총합.
- 모델은 환경의 변화를 모사한것
- 모델베이스 러닝 기법 : dynatrace, 몬테카를로 트리 서치(알파고)
- NEXT)데이비드 실버 강화학습 강의 듣기.RL Course by David Silver(https://www.youtube.com/watch?v=2pWv7GOvuf0&list=PLqYmG7hTraZDM-OYHWgPebj2MfCFzFObQ
)
