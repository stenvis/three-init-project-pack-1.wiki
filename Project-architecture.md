- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph id1[Base Server]
        D[Node.js]
    end
    subgraph id2[DB Server]
        direction TB
        Adonis --> MySQL
    end
  end

s1[Client side] --> id1
s1[Client side] ---> id2
```
