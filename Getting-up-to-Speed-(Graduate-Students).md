# Welcome

***

Welcome to Team WPI-CMU. The DARPA Robotics Challenge is an exciting opportunity to test your robotics skills and engineering endeavors. We welcome committed hardworking students to share their experience with us. In this article, I have tried to capture the basic knowledge that is needed for committed students to quickly start contributing to Team WPI-CMU. The suggestions and tutorials are intended to make the learning curve faster but if you find yourself familiar with the topics, I would advise reviewing it before skipping it.

# Algorithm Development:

***

Team WPI-CMU uses a Boston Dynamics Inc. Atlas robot.  Our team does very little hardware development; we leave the exciting problems associated with that to the Boston Dynamics folks. On the other hand, we have the arduous task of giving intelligence to this hardware through our algorithms.

## Basics:
We use <b>Ubuntu 12.04</b>, hence basic familiarity with Ubuntu will definitely come in handy. C++ is the preferred programming language but Matlab, Python, C, and any other interesting language can be used if you have an easy way to integrate with the ROS ecosystem.

## Core:
The development of the core capabilities of the robot have been divided into four fronts at WPI - Perception, Manipulation, Mobility, Interfaces. Based on your interest, you will find yourself familiar with one of the packages listed here.

* [ROS](http://www.ros.org/) - It is highly recommended that you complete the basic and the intermediate tutorials here for ROS Hydro (http://wiki.ros.org/ROS/Tutorials). The following tutorial is a must:
  * [Publisher & Subscriber](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29)
  * [Service & Client](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29)
  * [Rosbag](http://wiki.ros.org/ROS/Tutorials/Recording%20and%20playing%20back%20data)
  * [TF](http://wiki.ros.org/tf/Tutorials)

* [OpenCV](http://opencv.org/) - A core package for perception development. Going through the tutorials presented [here](http://docs.opencv.org/doc/tutorials/tutorials.html) will get you started. I highly recommend going through the following material if you are interested in using it:
  * OpenCV [Mat](http://docs.opencv.org/doc/tutorials/core/mat_the_basic_image_container/mat_the_basic_image_container.html#matthebasicimagecontainer) constructor.  
  * [Scanning](http://docs.opencv.org/doc/tutorials/core/how_to_scan_images/how_to_scan_images.html#howtoscanimagesopencv) image
  * [Basic Mask Operations](http://docs.opencv.org/doc/tutorials/core/mat-mask-operations/mat-mask-operations.html#maskoperationsfilter)

* [PCL](http://pointclouds.org/documentation/tutorials/walkthrough.php#walkthrough) - if OpenCV is the tool for 2D image processing PCL is the tool for 3D sensor(eg: Kinect, Lidar) processing. If you wish to use it please make sure you have gone through the following tutorials:
  * PCL [data structure](http://pointclouds.org/documentation/tutorials/basic_structures.php#basic-structures)
  * [KdTree](http://pointclouds.org/documentation/tutorials/kdtree_search.php#kdtree-search)

* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) - Matrix library, that makes use of SSE optimization. Please go through the [documentation](http://eigen.tuxfamily.org/dox/modules.html). Please give attention to the [alignment](http://eigen.tuxfamily.org/dox/group__DenseMatrixManipulation__Alignement.html) requirements that are listed in it.

* [Qt](http://qt-project.org/) - GUI frontend

* [DRCSim](http://wiki.gazebosim.org/wiki/DRC) - Simulator for the Darpa Robotics Challenge
  * [Atlas in Gazebo](http://wiki.gazebosim.org/wiki/Tutorials/drcsim/2.7/visualizing_logging_data)
  * [Joint Control](http://wiki.gazebosim.org/wiki/Tutorials/drcsim/2.7/sending_joint_controller_commands_over_ros)

## Bonus:
Some of these are topics you are going to get familiar with when you work in the group. It is advantageous if you are familiar with what these tools are and basic use of them.

* [CMake](http://www.cmake.org/)
* Git
* Matlab
* CUDA
* Boost
* SNOPT
* Moveit

# Knowledge Background

***

So far, I have tried to list and discuss the tools that one might need to implement the algorithms that we need. In here, I try to list the knowledge space that conceives the algorithms. This will give a very good idea into how we think, and help you decide in how you can share your knowledge. It is hard to summaries the approach at WPI as it is varied and welcome to new ideas.

## Key concepts
* Operational Space Control
* Visual SLAM
* Optimization 
* Reactive Planning
* Octomap
* Concurrent Programming
* Distributed Systems
* Degraded Communication Network (eg Delay Tolerant Network)
* Interface design (eg GUI)

## Reading Material

If you find yourself excited about this opportunity, and find yourself having all the tools that you might need, it is time to go through some of the algorithms that we have implemented. You dont have to be familiar with all. This is just to get you started.
* [Optimization Based Full Body Control for the Atlas Robot](http://www.cs.cmu.edu/~sfeng/sfew_hum14.pdf)
* [3D Walking Based on Online Optimization](http://www.cs.cmu.edu/~sfeng/sf_humanoids13.pdf)
* [Darpa Robotics Challenge Rules](http://www.theroboticschallenge.org/files/20140624DRC_Finals_Rules_Release_1_DISTAR_3.pdf)
* [Tight Coupling between Manipulation and Perception using SLAM](http://users.wpi.edu/~bpwiselybabu/iros_workshop_bpwiselybabu.pdf)
* Complete Approach Paper - Please visit the lab

##Additional Reading Background

# Test Task

***

A computer with the simulator with the tools required will be available at the lab. As a simple test, we would like you to set up Atlas in DRCsim. Use the 'roslaunch drcsim_gazebo drc_practice_task_6.launch'.

Use scripts/cpp code to 

1. turn the robot through walking (teleop) 
2. walk towards the drill (teleop)
3. point at the drill (using a pre-scripted set of joint commands) 
