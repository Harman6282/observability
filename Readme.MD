# what is observability and why
observability means  to observe the internal state of the system. like `app`, `infra` and `network`

example:
1. what is the disk utilization of the kubernetes cluster
2. what is the CPU utilization of the cluster
3. what is the memory utilization 
4. out of 1000 req how much are successful

it also answers for the "why" and "how to fix" of the state 

# Three pillars of observability
## 1. Metrics (What)

metrics is responsible for understanding, what is the state of the system 
- metrics gives you the historical data of events
## 2. Logging (Why) 

Logging is responsible for understanding, why is your system is your system is in this particular state
-- types of logs
	`info`
	`debug`
	`error`
	`trace`
## 3. Traces (How)
Traces can help to understand, How to fix the particular state
- traces will give you extensive information to troubleshoot and debug issues

### example of these three in use 
let's say in a system 100 http request are failed in last 1 hour -> `Metrics` tells that
then you have to know that why it fails, so you pick  one request from the metrics and look for that in the `Logging`, then **Logging** tells that the request come from where it comes and on which service it hits and what is the response, what is the error -> **Logging does that**
`Traces` is the full view of the request/response cycle that how much time does the request take to reach to the server, where it goes, how much time does it take for each process and all. 