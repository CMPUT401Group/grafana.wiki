Metrics - a list of statistics being fed into our system that might indicate poor performance of client's web-app such as 

*request execution time
*request in que
*browser exception
*browser page load time
*client processing time
*exception rate
*failed requests
*process cpu
*processor time
*service response time...

Alert - requested feature by our client, given past metrics, we should be able to find patterns and warn our clients about potential system failures 20 mins before it happens.



Grafana - a web app we use to present our alerts onto graphs, from the metrics given by our clients as requested. Hosted in the cloud.



Graphite api - feeds grafana the metric data we will need.

STATS/R - a server we will be using to calculate patterns in the given metric data to predict future failures

