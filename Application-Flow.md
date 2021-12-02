# Current prototype's application flow with a focus on data redistribution part of the pipeline

The prototype is running on Mass Open Cloud (MOC) in a cluster of 10 nodes, one head node and 9 worker nodes. Node characteristics:
* Each node has 8 cores or workers. 
* Each node has 32 GB of RAM

The prototype downloads a series of URLs containing remotely sensed images of a certain surface area for the specified timeframe. As of now this time frame is fixed and the images are being downloaded with WGET library. The image below shows the activity flow of how the nodes in the cluster receive their share of URLs for processing. 

<img src ="Images/Download_pull.png" style="height: 500px; width:570px;"/>

The list of URLs is also fixed and the data set is divided into all 10 nodes as evenly as possible. Usually not all 10 nodes receive the same amount of URLs for prcessing. 