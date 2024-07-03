**Cloud servers are used on AWS EC2**

 - Basic scheme of relations:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph id1[Base Server]
        D[Node.js]
    end
    subgraph id2[DB Server]
        direction TB
        AdonisJS --> MySQL
    end
  end

subgraph id3[Client side]
   s1[Three.js + JS] --> id1
   s1[Three.js + JS] -.-> id2
end
```
