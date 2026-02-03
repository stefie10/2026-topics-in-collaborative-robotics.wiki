# Robotics - General
1. [[Course: Underactuated Robotics](https://underactuated.csail.mit.edu/)](https://underactuated.csail.mit.edu/)
> TLDR: MIT Course, focused mainly on classical control. Great video lectures on YouTube.
2. [[Humanities Last Machine](https://www.humanityslastmachine.com/)](https://www.humanityslastmachine.com/)
> TLDR: Simple overview of robotics hardware, components, and supply chain

# Robotics - Papers

## VLAs
1. [[PI* 0.6$](https://www.pi.website/download/pistar06.pdf)](https://www.pi.website/download/pistar06.pdf)
2. [[GR00T N1](https://arxiv.org/abs/2503.14734)](https://arxiv.org/abs/2503.14734)
3. [[OpenVLA](https://arxiv.org/abs/2406.09246)](https://arxiv.org/abs/2406.09246)
> TLDR: SOTA/Popular VLA (Vision-Language-Action Models)

## Sim2Real
1. [[MuJuCo](https://github.com/google-deepmind/mujoco)](https://github.com/google-deepmind/mujoco)
2. [[IsaacLab](https://github.com/isaac-sim/IsaacLab)](https://github.com/isaac-sim/IsaacLab)
3. [[ManiSkill](https://www.maniskill.ai/)](https://www.maniskill.ai/)
> TLDR: Popular physics simulators for training robotics policies with a digital twin of your robot. All include out of the box examples to mess around with.

## 3D Vision/Perception
1. [[A Practical Introduction to Advanced 3D Robot Perception](https://cs.brown.edu/courses/csci2952o/schedule.html)](https://cs.brown.edu/courses/csci2952o/schedule.html)
> TLDR: Paper reading list from [[Srinath Sridhar](http://srinathsridhar.com/)](http://srinathsridhar.com/) (Brown IVL) course on 3D vision. Focus on modern neural approaches.

## The Data Pyramid

### On Hardware
1. [[Open-X-Embodiment](https://robotics-transformer-x.github.io/)](https://robotics-transformer-x.github.io/)
2. [[DROID](https://arxiv.org/abs/2403.12945)](https://arxiv.org/abs/2403.12945)
3. [[AgiBot World](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Alpha)](https://huggingface.co/datasets/agibot-world/AgiBotWorld-Alpha)
> TLDR: Efforts to collect a big robotics dataset IRL to train generalist policies.

### Handheld Devices
1. [[UMI](https://umi-gripper.github.io/)](https://umi-gripper.github.io/)
2. [[Manus Glove](https://www.manus-meta.com/)](https://www.manus-meta.com/)
> TLDR: Human data collection devices. Allow easily transferrable demonstrations from human to robot.

### Egocentric Human Hand Data
1. [[PI Human-to-Robot Skill Transfer](https://www.pi.website/research/human_to_robot)](https://www.pi.website/research/human_to_robot)
> TLDR: Recent result showing that transfer from human videos to robotic tasks emerges in robotic foundation models as we scale up the amount of robot training data
2. [[EgoMimic](https://egomimic.github.io/)](https://egomimic.github.io/)
3. [[EgoDex](https://arxiv.org/abs/2505.11709)](https://arxiv.org/abs/2505.11709)
> TLDR: More results showing early results learning from human video
4. [[Ego100k](https://huggingface.co/datasets/builddotai/Egocentric-100K)](https://huggingface.co/datasets/builddotai/Egocentric-100K)
> TLDR: Startup that has gathered 100k hours of egocentric video of people working in factories.

# Neural Net Theory Papers
1. [[Universal Approximation Theorem](https://en.wikipedia.org/wiki/Universal_approximation_theorem)](https://en.wikipedia.org/wiki/Universal_approximation_theorem)
> TLDR: Neural networks with a certain structure can, in principle, approximate any continuous function to any desired degree of accuracy.
2. [[VGG (More layers = better)](https://arxiv.org/abs/1409.1556)](https://arxiv.org/abs/1409.1556)
> TLDR: Main contribution is a thorough evaluation of networks of increasing depth using an architecture with very small (3x3) convolution filters, which shows that a significant improvement on the prior-art configurations can be achieved by pushing the depth to 16-19 weight layers.
3. [[Double Descent](https://arxiv.org/pdf/1812.11118)](https://arxiv.org/pdf/1812.11118)
> TLDR: More data + bigger model override assumptions about bias-variance tradeoff and overfitting. This "double descent" curve subsumes the textbook U-shaped bias-variance trade-off curve by showing how increasing model capacity beyond the point of interpolation results in improved performance.
4. [[Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987)](https://arxiv.org/abs/2405.07987)
> TLDR: When you have a bunch of multimodal data, it seems like they start to converge to a similar underlying model of reality.