| Requirement | Number | Description
--------------|--------|------------
| Games running on the same time| 1000 (each with up to 8 players) | The server has to be able to handle at least 1000 games, each having up to 8 players, being played at once. Additionally, each games has to fluid enough, per "Response time" row.
| Availability | 99,9% | This takes into account availability of hosting service (Oracle Cloud) which is 99,95%
|Test coverage| 50% | Production code should be test-covered at least in 50%
| Security | | Protection agaisnt DDoS and SQL Injcetion attacks. The server should handle wrong data in queries
Response time | 4s | The server should respond smoothly to requestes. Assuming user's internat connection to be at least 20/10Mbps download/upload with ping <100ms, the server should respond to each request within 4 seconds