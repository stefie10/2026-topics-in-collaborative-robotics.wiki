Theses are some fast-and-loose project ideas to consider - feel free to add your own or sign your name if you are interested in forming a group!

* Make the S101 do human face tracking/respond to speech/back channels.  Something like this: https://aclanthology.org/W09-3933.pdf focusing on the looking behavior.  Midterm:  make the robot follow human faces and use a model to look from one to the other.  Final: Use Microphone array to integrate speech and language information.  

* Revive our AIBO robots. Implement ROS2 interface, try to do sim2real RL.  (Hongyang Du)

* Try to make the S101 do touch target as quickly as possible (think of a cat pouncing on a lure).   Midterm:  slow touch target any which way.  Final:  Fast touch target.  Measure tradeoff between speed and accuracy. 

* Make Spot or another mobile robot yield space like a horse.  Midterm exam:  Demonstrate/evaluate person tracking on Spot with off the shelf tools.  Final exam:  Make Spot walk out of the way if a person approaches with a rule-based framework.  Consider whether to do in simulation or real first. 

* Implement equivariant diffusion on S101.  Midterm - demonstrate regular diffusion from LeRobot.  Final - demonstrate equidiff, reproduce results from the paper. 

* Make multiple SO101 create a shadow art projection. Midterm - 3d robot pose to 2d shadow projection. Final - demonstrate language instruction -> shape -> robot pose -> shadow. (Ivy)

* Adapt the Hierarchical Reasoning Model architecture (https://arxiv.org/pdf/2506.21734) for real-world sequential object manipulation and/or navigation via latent space reasoning (Aidan Flaherty)

* Control the arm with language/emotion. Use an off-the-shelf speech recognition like Whisper (https://openai.com/index/whisper/) so that you can command your robot to do different skills, which can be learned via diffusion policy or ACT. You can also hard-code some skills. For example,  your robot can understand "I want one M&M" and "give me a bag of Skittles" and it will grasp the right one from the corresponding box. Following the same logic, you can ask the robot to read your face and give you different things depending on your mood! (Mingxi)

* How do different ways of control affect robot learning? There are several ways to control your robot arm, such as absolute end-effector control, relative end-effector control, and joint control. A robot policy can learn to output different control signals, and they may have different effects on the policy performance. Collect some robot trajectories and train your robot with different control modes. Find out which one is more "generalizable", more "robust", or "easier to learn". (Mingxi)

* How does data augmentation affect robot learning? To improve the robustness of learning-based robot policies, people usually do data augmentation, such as image rotation, color randomization, random cropping, etc. How do these techniques affect the final outcome of the learned policy? (Mingxi)

* A robot arm that follows your arm! You can use human recognition models (like MediaPipe) to extract human motions and write a script so that your arm moves with you. The challenging part is that the robot arm and the human arm have different kinematic structures. You need to figure out how to fill the gap! (Mingxi)

* A welcoming robot for the robotics lab! Can you train a robot to greet people entering the robotics lab? You will need to build a pipeline that allows the robot to recognize and track people and speak through a speaker! (Mingxi)

* How can a robot dance beside a human dancer? Its structure is different from the human body, but could it move in a reasonable/aesthetic way? How could we quantify that? (Jason, inspired by the SPOT dance shown in the course introduction)

* If a robot could dance to a human dancer, could it learn something useful from human videos? E.g. learn to arrange items following a human demo (Jason)

* If a robot could learn useful moves from humans, could it learn in a similar way to a smarter robot next to it? (Robot teaching robot by demonstration) (Jason)

* Jigsaw Puzzle Helper: A collaborative robot to assist humans with assembly. Midterm: Detect piece orientation (face-up v.s. face-down) and flip face-down pieces. Final: Categorize pieces based on color, texture, and shape (ins and outs), etc. (Yuxin)