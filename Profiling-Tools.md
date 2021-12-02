<H1> Performance Profiling Tools <H1>

## Ray Dashboard

The [Ray Dashboard](https://docs.ray.io/en/latest/ray-dashboard.html) lets the user see various metrics and information about the cluster as it uses the Ray API. For this project we used this tool to see per-actor resource usage. We were able to watch CPU usage and memory usage as the program ran in real-time. This was very helpful because it answered questions that we had assumptions for. 

| Pros  |  Cons |   
|---|---|
| Real-time  |  No saved data for previous runs |   
| Easy to integrate |  Poor visuals |   
| Actor level metrics |   | 

### What we discovered with this tool:
- Examining CPU usage per Actor, we found that only one worker in each node was computing Chunk and Shuffle operations.
- Looking at RAM, we found preliminary suspicion of a memory issue.

#### Steps to integrate with application
FILL HERE 

## Chrome Tracing
A tool that’s built into Chrome that can collect a huge variety of detailed performance data. We used this tool to have a timestamped visualization of all the activities in each node. We integrated the tool in the application and collected timestamps into a json file that we provided as input to the chrome tracing web UI. 

......


## Prometheus


## OpenTelemetry and Jaeger