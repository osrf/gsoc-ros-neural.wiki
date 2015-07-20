## What do I have completed this week?
 * This week  I was focusing in two aspects: prepare the models for simulation and  how to move the arm. To do that I changed my current work trying to create a ur10 from their model rather than I forked ur10 packaged and modified many aspects like xacro file to support an gripper
 * I generated urdf file with support a gripper and base box, through xacro tags file to build all model.
 * I added a controller for gripper with yaml file
 * I was reading and working in how to move joins, I was trying moving the arm through a Cartesian pose trajectory using inverse kinematics and the joint trajectory action. I think this method fit to our problem because we could have an object to achieve it with desired pose then we begin the movement to desired pose where an object is it, raising attention or meditantion value a trajectory with waypoints.
 * I also moved the arm using The Joint Trajectory Action this is  more easily.

## What am I going to achieve for next week?
 * I am going to move the gripper 
 * I will thing about how to make movements to desired pose with just two things: Atention and Meditation.
 * I will integrate with mindwave package. 
 * Trying to use other way to move the arm like Moving the arm using the Joint Trajectory Action.

## Is there any blocking issue? 
* No, but I could not research about clustering methods over EEG signals, I will need more time o do it, I will read these next weeks to know about techiques and methods. 
* I think about other great idea but it is related to the first idea over clustering and classified data over EEG signals. Think about if the user concentrate over a point into a cartesian plane and the algoritm find this point. if we could get all near points of the desired point, we could move an arm with cartesian pose using inverse kinematics to convert those Cartesian pose to arm joint angles. 

