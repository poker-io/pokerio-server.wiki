| Requirement | Number | Description
--------------|--------|------------
| Games running at the same time| 1000 (each with up to 8 players) | The server has to be able to handle at least 1000 games, each having up to 8 players, being played at once. Additionally, all games have to be fluid enough, per "Response time" requirement
| Availability | 99.9% | This takes into account the availability of our hosting service (Oracle Cloud) which is 99.95%
|Test coverage| 50% | Production code should be test-covered at least in 50%
| Security | | Protection against DDoS and SQL Injection attacks. The server should handle incorrect data in queries
Response time | 4s | The server should respond smoothly to requests. Assuming the user's internet connection is least 20/10Mbps download/upload with ping <100ms, the server should respond to each request within 4 seconds

