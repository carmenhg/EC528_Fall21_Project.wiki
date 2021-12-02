<H1> Current prototype's application flow before our changes with a focus on data redistribution part of the pipeline <H1>

The prototype is running on Mass Open Cloud (MOC) in a cluster of 10 nodes, one head node and 9 worker nodes. Node characteristics:
* Each node has 8 cores or workers. 
* Each node has 32 GB of RAM

The prototype is a distributed application built in Python with Ray API. The prototype downloads a series of URLs containing remotely sensed images of a certain surface area for the specified timeframe. As of now this time frame is fixed and the images are being downloaded with WGET library. The image below shows the activity flow of how the nodes in the cluster receive their share of URLs for processing. 

<img src ="Images/Download_pull.png" style="height: 450px; width:570px;"/>

The list of URLs is also fixed and the data set is divided into all 10 nodes as evenly as possible. Usually not all 10 nodes receive the same amount of URLs for prcessing. 

## Image processing 
Once each node stores their share of URLs, the data processing part begins. This part includes two major actions on this data:
1. Chunk: Partition images into chunks. 
2. Shuffle: Shuffle chunks into correct worker inside the node.  

The chunking part of the code also includes building the correct final image that we want to process. A detailed section on this can be found in the page title `Image Alignment`.

The following image shows a close up on chunk and shuffle activities in a node with its workers.

<img src ="Images/Chunk_Shuffle_One_Worker.png" style="height: 500px; width:500px;"/>

Here we can see that the previous version of the application had one lead worker in each node performing the chunking and shuffling of the data. However, each worker would save its corresponding partition to memory after the main worker had sent the data to them. The partition is in the form of a numpy array and it is used as the input to the Machine Learning model that is computed after the data processing is finished. 