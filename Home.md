Paxos演算法是用來在分布是資料庫當中要達到一致性的方式，在Paxos其中我們會有三種角色，發起者(Proposer)、接受者(Acceptor)、學習者(Learner)
每個在Paxos的節點可以扮演多個角色，這次是發起者的角色，下次可以變成學習者
* 階段一 準備：
1. Proposer向超過半數的Acceptor提出prepare消息(發出編號)
2. 如果prepare符合協議的內容，Accepter就回覆promise消息或拒絕

* 階段二 投票階段：
1. 如果階段一有超過半數的Acceptor回覆promise，就向Acceptoe發送accept的消息
2. Acceptor若接受accept救回傳accept給Proposer

* 階段三 公告階段：
1. 若此議程或投票訊息在prepare及accept都成功，就將訊息發布讓其他Leaner學習

