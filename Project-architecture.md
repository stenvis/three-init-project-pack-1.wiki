- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph1 Base Server
        D[Node.js]
        end
    subgraph2 DB Server
        direction TB
        Adonis --> MySQL
    end
  end

%% Link *to* subgraph1: subgraph1 direction is maintained
    outside --> subgraph1
```
