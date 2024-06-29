
Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph _TOP_
    direction TB
    subgraph B1
        direction RL
        i1 -->f1
    end
    subgraph B2
        direction BT
        i2 -->f2
    end
  end
```
