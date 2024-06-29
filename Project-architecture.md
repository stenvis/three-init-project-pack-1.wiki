- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph Base Server
        direction RL
        Node.js --> Custom storage for Share
    end
    subgraph DB Server
        direction BT
        i2 -->f2
    end
  end
```
