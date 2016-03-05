# Benchmarking

## Environment
* Instance: Amazon EC2 t2.medium(vCPU: 2, CPU Credits / hour: 24, MEM: 4)
* OS: Ubuntu 14.04 LTS
* Test Tool: Apache Bench

## Conditions
* requests: 10000
* concurrency: 100
* Respond own index HTML

## Result

| Server       | Time (sec)| Time with Keep Alive (sec)| remarks |
| --------------- |:---------------:| ---------------:|---------------:|
| Slimane 0.1.0 | 1.387 ||Swift 3.0-dev, Cluster Mode|
| SlimaneHTTP 0.1.0 | 0.892  ||Swift 3.0-dev, Single thread|
| Nginx 1.4.6 | 0.396 || worker connection 2|
| Express 4.13.1  | 5.955 || Node.js 5.5.7, pm2 cluster -i max|
| Revel 0.12.0  | 2.781 || go1.6|
| Swifton  | 4.380 || Swift 3.0-dev, --workers 2 |
| Vapor  | 6.380 || Swift 3.0-dev, --workers 2 |
| Kitura  | 6.380 || Swift 3.0-dev, --workers 2 |

* All of the Server in swift are build with `--configuration=swift`

