!!Out of date!!
Will update at some point in the future.

# Introduction 

The Atlasbuggy library is a python-based robotics software framework which attempts to combat the complexity and steep learning curve of other robotics frameworks such as ROS (Robotics Operating System). It works similarly to ROS in that it functions on a subscription and datastream based system, meaning we can have separate systems function and communicate with each other simultaneously. 

This wiki will go through the functionality implemented within the library and will serve as documentation for the library. The method of installation can be found in the README at the root directory of the repository. This page serves as a general introduction to how the library works together at a high level. 

## Overview 

Atlasbuggy has six general interwoven components:

* **Datastreams**: ThreadedStream, AsyncStream 
* **Specific Datastreams**: SerialStream, PygameStream, CameraStream
* **Subscriptions**: Update, Feed
* **Plotters**: LivePlotter, StaticPlotter, RobotPlotCollection, RobotPlot
* **Images**: VideoRecorder, VideoPlayer, Pipeline, CameraViewer, BaseViewer
* **Extras**: CommandLine, Website

### Datastreams

Atlasbuggy executes commands and stores commands and data in datastreams simultaneously. This allows us to share data with other parts of the application without possibly compromising the security of the program. The library uses ThreadedStreams and AsyncStreams to do this. ThreadedStreams use threads to function simultaneously while AsyncStreams use asyncio, which was recently incorporated into Python 3.5, to provide similar functionality. There are advantages and disadvantages to using threads and asyncio. You can read more about the differences online, and I highly recommend doing so. 

### Specific Datastreams

Subclassing either ThreadedStreams or AsyncStreams, we can make specific streams. Atlasbuggy has some built in datastreams in the library for convenience. These include SerialStreams, PygameStreams, and CameraStreams.

### Subscriptions

In the consumer-producer model, the producer creates data while the consumer utilizes this data to do something else. Subscriptions are a way of discretely specifying the consumer(s) and producer(s). Currently, there are two primary types of subscriptions within atlasbuggy: Feeds and Updates. A Feed subscription shares a queue of data, meaning that as long as there is enough space in the queue, the consumer will get all the data the producer wishes to post in that queue. An Update subscription shares just the most recent data that the publisher posts. 

### Plotters

The plotter portion of the atlasbuggy library allows you to easily visualize your data using matplotlib, a popular Python plotting library. 

### Images

The images category of the atlasbuggy library allows for easy integration of camera images and feeds with the rest of the program. Atlasbuggy also provides viewers for visualizing the base camera data or even processed image data. Pipeline can be extended to run images received from the camera through processing for whatever purpose. This could be helpful in implementing computer vision algorithms within your software. 

### Extras

The atlasbuggy library also provides some extra functionality, including a CommandLine and Website. CommandLine allows you to add a Command Line Interface (CLI) to your program while the Website allows you to interface with your software through a web server. 