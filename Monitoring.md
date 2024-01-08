## Metrics

As part of our monitoring effort there are certain key metrics which can serve as an early system for potential issues and also shed some light into the day to day performance of the cluster as a whole some of these metrics have been tracked using Azure Insights and pinned to the our dashboard in the Azure portal and are listed below: <br>
- ### Average Node CPU Usage
<pr> Tracks the CPU usage of the cluster's nodes. Monitoring CPU usage helps ensure efficient resource allocation and detect potential performance issues not only this but it can also serve as a vital point of reference when potential security threats arise.
![NodeCPU](https://github.com/aaboyle878/Web-App-DevOps-Project/assets/65974028/cf5234e1-4de3-478e-8474-d4051cd503a6)
As can be seen in the graph above the only metric displayed is the Node CPU usage and can be represented by a solid line when there is data being received on the metric or a dashed line which indicates there is either missing data for the time period (e.g. a deployment on-going) or that there was issues retrieving the data for the specified time in the event there are large periods where data is missing this could be a potential indicator of issues within the cluster <br>
 - ### Average Pod Count 
<pr> This chart displays the average number of pods running within the cluster. It can be useful when trying to measure the cluster's capacity and workload distribution.
![PodCount](https://github.com/aaboyle878/Web-App-DevOps-Project/assets/65974028/475e2f9c-725f-4144-8f06-cb04a0799885)
This chart similarly to Node CPU tracks a single metric and does such to make it clean and readable, it will display the average number of healthy running pods within the cluster and will showcase the most activity during scaling and deployment events where the average may increase or decrease in line with the activity taking place. During deployments this chart can also be one of the first in which we may see a drop if there have been issues during the deployment e.g. pods with error status 
 - ### Used Disk Percentage
<pr> Monitoring disk usage is critical to prevent storage-related issues and so this chart allows us to monitor the active disk usage and view key point of increased activity and so from this data we can plan to scale accordingly, additionally this can also be a key metric when viewing cluster security as random spikes can indicate malicious activity 
![UsedDisk](https://github.com/aaboyle878/Web-App-DevOps-Project/assets/65974028/b0e46168-3388-47eb-84a5-106f72b6e369)
We track two metrics within this chart one for the max disk usage for which we have an alert set up to notify when the disk usage has breached a specified threshold and additionally the average disk usage comparing these metrics against each other can prove to be useful in events where the alert has been triggered and can prove useful when making plans for the future off the cluster
 - ### Bytes Read and Written per Second
<pr> Monitoring data I/O can prove vital when identifying potential performance bottlenecks. The purpose of this chart is to visual data transfer rates.
![I/O](https://github.com/aaboyle878/Web-App-DevOps-Project/assets/65974028/b256059c-823f-4fd8-ad40-c51f11101c6c)
As stated this chart showcases the average transfer rates in and out of the cluster as as can be seen in the image above shows spikes on the incoming traffic when a connection is established and an action applied either to the cluster or within the applications, these spikes can be key performance indicator for the cluster when it comes to lagging processing times as it allows us to view when the bottleneck might have begun and form there we can use this data along side some of our other configured charts for root cause analysis not only this but when there are large amounts of unexpected incoming activity this could be a an indication of security issues.


## Logs

## Alarms