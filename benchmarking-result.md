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
| SlimaneHTTP 0.1.0 | 0.892  ||Swift 3.0-dev, Options: Single thread|
| Nginx 1.4.6 | 0.396 ||Options: worker connection 2|
| Express 4.13.1  | 5.229 || Node.js 5.5.7, Options: pm2 cluster -i max|
| Revel 0.12.0  | 2.781 || go1.6|
| Swifton  | 4.380 || Swift 3.0-dev, Options: --workers 2 |
