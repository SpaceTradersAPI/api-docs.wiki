# Ratelimits
Spacetraders has a ratelimit that limits IP Adresses and Agents.

If an Agent is running from multiple IPs to circumvent the ratelimit it wont increase the amount of requests that go through.  
The same goes for multiple agents from one IP, then they have to share the same IP ratelimit.


## Pools
The ratelimit is split into two pools. A smaller one that refills after one second, and a bigger one that refills after 10 seconds.
vars | static | burst | 
--- | --- | --- | 
 duration | 1 | 10 | 
 points | 2 | 10 |
 priority | x |  |

## Priority
The static pool gets prioritized if it has points to consume.

## Refill
*Duration* seconds **after the first consume of that pool**, the pool will be refilled to *points*
