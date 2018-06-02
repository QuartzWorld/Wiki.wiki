# Quartz Consensus

author: yoonsung choi( ys.choi@me.com )



## Abstract

Quartz는 기본적으로 Lightning Network의 개념을 기반으로 Blockchain에서 발생하는 다양한 문제들을 해결합니다. Lightning Network의 Peer가 제공하는 자금이 충분하지 않고, 모든 사용자가 자금의 변경이력을 조회할 수 없어, 이체 하고자 하는 금액을 분할해서 보내야 하는 문제, 그에 따라 서명 값이 네트워크 내에 축적되어, 검증을 위해 많은 서명을 확인해야하는 문제. 또한 새로운 Proof of Stake를 제안하여 Blockchain의 장기적인 확장성 문제를 해결합니다. Validator가 되려면 많은 코인을 네트워크에 묶어두어, Lightning Network의 유동성 Pool로 사용됩니다. Validator는 합의된 시간을 해싱하여, Block Hash로 사용합니다. Validator의 자금을 유동성 Pool로 이용한 자금의 이체나, State의 변경은 Validator에 의해서 Block에 포함됩니다. Epoch Time이 지나면 Block은 되돌아 갈 수 없는 상태가 됩니다. Block Time은 일종의 난이도 조절과 같이, Validator의 수에 따라 Block Time이 조절되어 지속적으로 발전하는 확장성을 가집니다.



## Table of Contents

1. Introduce
2. Quartz
   1. Consensus
   2. Validator
   3. Block
   4. Sharding
3. Essential
   1. GHOST Protocol
   2. Lightning Network
4. Conclusion
5. Update



## 1. Introduce

기존의 Blockchain에는 모든 것이 기록된 다음에, 다른 Peer에게 전송되여, Network의 동기화를 이룩합니다. 그러나 Block을 생성하기 위한 Consensus는 특정 Peer를 대표자로 만들어, Peer to Peer Network를 순간적으로 중앙 집중화된 네트워크로 만들게 됩니다.

그러한 이유로 GHOST Protocol을 통해서 같은 Round에 생성된 Block들 중, 버려지는 Block에 포함된 Transaction들도 Block에 포함하도록 합니다. 다만 Proof of Work 기반의 Blockchain인 경우에 난이도가 높은 경우, 해당 시간 내에 Block이 두 개 이상 생성되기 어렵고, 수수료가 높은 순서대로 Transaction을 처리할 경우, 담고 있는 내용이 거의 비슷한 Block이 될 것입니다. 이는 Blockchain의 처리량을 늘리기 위한 방안임에도 불구하고, 실질적으로 커다란 Transaction 처리량을 보장할 수 없습니다.

최근 제안된 Proof of Stake의 문제는 네트워크를 안정화 시키기 위해서 많은 코인을 담보금으로 필요로 한다는 점, 그리고 네트워크의 안정적인 작동을 위해서 Staking된 자금을 Slashing 한다는 점에서 문제라고 볼 수 있습니다.

Peer to Peer Network는 완벽하게 작동할 수 없습니다. Node는 고장, 해킹, 잘못된 Client구현으로 인해 잘못 작동될 수 있습니다. 이러한 경우가 발생하지 않도록 지속적인 관리를 할 수 있도록 하는 것이, 현재의 Cryptoeconomics라고 불리는 것입니다. 문제가 발생하면 자금이 삭감되고, 자금이 삭감되지 않도록 행동하는 것은 유동적인 방법으로 보일 수 있으나, 경제적인 요인으로 인한 수동적 형태라고 볼 수 있습니다. 이러한 형태는 엔트로피를 지속적으로 증가시키는 방법이며, 유동적인 경제 모델을 통해 엔트로피를 유지할 수 있도록 설계 되어야 합니다.

Quartz는 다음과 같은 특성을 지닙니다.

- Proof of Stake: Quartz의 Proof of Stake는 Transaction을 처리함과 동시에, 수수료를 분배 받을 수 있는 구조만을 가지고 있습니다. 각 사용자는 자신이 가지고 있는 Coin을 Network에 Bonding. 전체 Bonding된 Coin의 비율만큼 투표권의 무게가 결정됩니다. 해당 투표권으로 시간 기반의 Block에 투표하고, 수수료를 취할 수 있습니다. 다만 이 투표는, 자신을 통하는 Transaction을 공개하는 경우에만 가능하기 때문에, 투표권을 가진 Validator는 네트워크 리소스를 이용하여 최대한 많은 Node를 운영하게 될 것입니다.
- Time based: 존재하는 많은 Consensus Algorithm은 일종의 대표자를 선출하여 Block을 생성하는 방법에 대해서 많은 고민을 하며, 그러한 고민들의 산물입니다. Quartz는 이러한 대표자를 선출하는 방법을 사용하지 않고, 이미 존재하고 있고 다시 되돌아 올 수 없는 요소인 시간을 이용하여 Block을 생성하고, 모든 Node들은 해당 시간 slice만큼 주기적으로 Block을 생성하게 됩니다.
- Economic: Proof of Stake 또는 Byzantine Fault Tolerance기반의 Consensus Algorithm은 네트워크가 안전해지기 위해서 많은 자금이 선량한 Node에게 있어야 하며, 이러한 Node가 Validator로 참여하는 것을 기본 전제로 하고 있습니다. Quartz는 자신을 통하는 Transaction을 최대한 공개하여야 할 의무가 있습니다. 모든 Node는 시간을 기반으로 Block을 생성하며, 해당 Block에 Transaction을 Commit하게 됩니다. Commit하는 경우, 수수료를 얻을 수 있지만 그렇지 않으면 수수료를 얻을 수 없습니다.
- Parallel Transaction & Sharding: 모든 Validator는 각각의 Gas Limit을 가지며, Transaction을 Commit만 하면 되므로, 병렬적으로 Transaction을 처리할 수 있습니다. 각 Account 또는 Smart Contract에 대한 상태는 좀 더 작은 Mini Block으로 처리됩니다. Mini Block이 Block에 커밋되어도, 사용자들은 Mini Block만 추적할 수 있습니다.
- 2nd Layer Scaling Solution: 기본적으로 모든 Transaction은 수수료를 가지며, Validator를 통하지 않고, 직접적으로 자금을 주고 받을 수 있습니다. 하지만, 이는 기초적으로 Lightning Network의 작동과 동일하며, Quartz에 배포된 Smart Contract 또는 다양한 중계인을 통해서 타인에게 이체할 때, Validator를 통하는 경우에만 Blockchain에 기록됩니다. Quartz 모든 작동은 Ethereum과 완벽하게 호환되며, Quartz의 Blockchain은 주기적으로 Ethereum의 Smart Contract를 통해 검증받게 됩니다. 이때, Quartz의 모든 Node는 기존의 Block을 버리고 Ethereum에 기록된 Block만 가지게 됩니다. 별도의 Coin이나 Token은 존재하지 않으며, Ether와 1:1로 교환되는 Quartz만 해당 네트워크의 주 Coin으로 사용됩니다.