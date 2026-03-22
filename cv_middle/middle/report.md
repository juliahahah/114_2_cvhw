SUGARL—Sensorimotor Understanding Guided Active Reinforcement Learning for Partially Observable Environments

1. Title & Abstract: The Core Innovation

In the progression of embodied Artificial Intelligence, the transition from static perception to "active vision" represents a fundamental paradigm shift. Traditional Reinforcement Learning (RL) architectures typically assume an omniscient or optimally fixed observation space. However, real-world deployment necessitates agents that can autonomously navigate environmental occlusions and limited fields-of-view by treating perception as a deliberate action. By moving away from passive sensory intake, we empower agents to mimic biological systems—specifically the human coordination of ocular saccades with manual manipulation—to actively resolve environmental uncertainty.

Title: Active Vision Reinforcement Learning under Limited Visual Observability
Authors: Jinghuan Shang and Michael S. Ryoo
Affiliation: Department of Computer Science, Stony Brook University

Executive Summary

This report presents SUGARL (Sensorimotor Understanding Guided Active Reinforcement Learning), a framework tailored for the ActiveVision-RL problem. In this paradigm, an agent must simultaneously optimize a "motor policy" for task execution and a "sensory policy" for viewpoint control. The core innovation of SUGARL is the intrinsic sensorimotor reward, which incentivizes the sensory policy to select observations that maximize the agent's ability to infer its own motor actions through inverse dynamics. By training these policies jointly via shared visual encoders, SUGARL facilitates emergent biological strategies like fixation and smooth pursuit. Our results demonstrate that SUGARL not only addresses the bottleneck of partial observability but also outperforms full-observation baselines in several complex benchmarks, establishing a new frontier for robust, embodied AI in dynamic, non-stationary environments.


--------------------------------------------------------------------------------


2. Introduction: The Case for Active Perception

The strategic integration of "perception as an action" is essential for solving high-dimensional, real-world tasks where predefined viewpoints are fundamentally insufficient. Standard robotic frameworks—such as table-top manipulators with fixed overhead cameras—suffer from a lack of adaptability when faced with dynamic occlusions or variable lighting. Human biological systems mitigate these constraints through a tightly coupled sensorimotor loop where sensory organs (eyes) prioritize information acquisition to support motor functions (hands).

Contextual Analysis

Standard RL often stabilizes image encoder training by fixing the camera, but this convenience sacrifices the agent's ability to operate in "open-world" scenarios. Biological agents disentangle sensory and motor actions yet learn to coordinate them during a critical sensorimotor developmental stage. Without this capability, artificial agents are limited to the specific visual manifold provided during training, failing when the task requires looking "around" an object or tracking a moving target.

The Research Gap: Perceptual Aliasing

A primary obstacle in partially observable environments is Perceptual Aliasing, where distinct environmental states produce identical visual observations. This creates a bottleneck in the coordination between sensory and motor policies; a transition to a new viewpoint might either resolve an ambiguity or introduce irrelevant noise. Current methodologies struggle to optimize this trade-off, often leading to sub-optimal motor execution due to impoverished or misleading visual data.

Objective Statement

SUGARL aims to jointly learn sensory and motor policies through a human-inspired sensorimotor architecture. By deploying an intrinsic reward that penalizes non-informative observations, SUGARL enables agents to prioritize "task-centric" information, effectively learning "where to look" to optimize "what to do."


--------------------------------------------------------------------------------


3. Methodology: Architecture of the SUGARL Framework

To facilitate the coordination of perception and movement, SUGARL separates motor and sensory policies while maintaining a shared visual representation. This architectural separation is technically necessary to allow for independent action selection while ensuring both heads benefit from the same high-level feature extraction.

The ActiveVision-RL MDP

We extend the standard Markov Decision Process to include a partial observation space and dual action spaces, defined as (S, O, A_s, A_o, r, P, \gamma).

Component	Definition	Strategic Function
State Space (S)	The full environmental state	Hidden from the agent; represents the ground truth.
Observation Space (O)	Partial visual data (e.g., image crops)	The non-stationary basis for all policy decisions.
Motor Action Space (A_s)	State-changing actions	Drives physical transitions: $p(s'
Sensory Action Space (A_o)	Observation-changing actions	Drives viewpoint transitions: $p(o

Joint Learning Mechanism

SUGARL utilizes DrQv2 as the backbone for continuous control tasks (DMC and Robosuite), while DQN and SAC are adapted for discrete and standard vision tasks.

1. Branching Heads: A shared convolutional visual encoder processes input, branching into separate policy and value heads for A_s and A_o.
2. Joint Loss Integration: For DQN, the agent optimizes a combined Q-value: Q = Q_s + Q_o.
3. Reward Integration: Both policies are trained using a unified reward r_t = r_{env} + \beta r_{sugarl}, where \beta is a balance parameter derived from average environmental returns.

Sensorimotor Reward Module

The Sensorimotor Reward Module (u_{\xi}) evaluates the quality of observations through Inverse Dynamics Prediction. Crucially, this module is trained online using the same experience data as policy learning, requiring no pre-training or external data.

* Mechanism: The module predicts the motor action a_s based on the transition (o_t, o_{t+1}).
* Loss Functions: We utilize Cross-Entropy loss for discrete action spaces and L2 loss for continuous action spaces.
* Bounding Logic: The reward r_{sugarl} is the negative error of the prediction. We employ penalties rather than positive rewards to bound the maximum return to the original episode potential, preventing the sensory policy from "farming" rewards by repeatedly selecting easily-predicted but task-irrelevant views.

Persistence-of-Vision Memory (PVM)

PVM spatio-temporally combines recent partial observations to expand the effective observable area.

* Stitching: This method utilizes spatial tessellation to align 2D observations.
* LSTM: Uses a recurrent network to maintain temporal representations across the sequence.
* 3D Transformation + LSTM: This is the superior variant for 3D environments. By utilizing camera intrinsic and extrinsic parameters, it performs spatial alignment and temporal merging simultaneously, providing a coherent spatio-temporal manifold for the policy heads.


--------------------------------------------------------------------------------


4. Experimental Results: Performance Across Benchmarks

Robosuite Evaluation

In 3D manipulation tasks, SUGARL was benchmarked against state-of-the-art (SOTA) baselines, including DrQ with object detection (DETR) and End-to-End Attention.

Approach	Wipe	Door	NutAssemblySquare	Lift	Stack
SUGARL-DrQ (3D Trans+LSTM)	74.1	291.0	65.2	87.5	32.4
SUGARL-DrQ (LSTM PVM)	58.5	266.9	108.6	88.8	31.5
SUGARL-DrQ w/o Joint Learning	43.6	175.4	58.0	107.2	12.0
Single Policy (Baseline)	12.4	22.8	8.42	10.7	0.53
DrQ w/ DETR	15.2	43.1	54.8	15.4	7.5
DrQ w/ End-to-End Attention	14.2	141.4	28.5	33.0	13.6
Front View (Hand-coded)	49.4	240.6	39.6	69.0	13.8

2D Benchmark Insights

On the Atari-100k benchmark, SUGARL demonstrated resilience under extreme foveal constraints. Notably, at 50x50 resolution, SUGARL outperformed full-observation baselines in 13 out of 26 games. By actively selecting foveal views and filtering extraneous peripheral noise, the agent achieved superior focus on task-centric information compared to agents seeing the entire, cluttered screen.

Ablation Synthesis

The impact of SUGARL components on the Interquartile Mean (IQM) is ranked as follows:

1. Reward Balancing (\beta): Essential for preventing policy bias.
2. Negative Reward Bounding: Critical for coordinating sensory/motor goals without reward exploitation.
3. Persistence-of-Vision Memory (PVM): Significantly expands the agent's temporal field-of-view.
4. Joint Learning: Necessary for ensuring sensory actions aid motor success.


--------------------------------------------------------------------------------


5. Discussion & Qualitative Analysis: The "Soul" of the Policy

Fixation vs. Smooth Pursuit

Learned behaviors in SUGARL-DQN mirror biological strategies:

* Fixation: In Battle_zone, the sensory policy "fixates" on the center-crosshair and enemy spawn zones to ensure high-precision firing.
* Smooth Pursuit: In Boxing and Freeway, the policy "tracks" the agent and immediate obstacles, maintaining a dynamic awareness of movement.

The Max-Entropy Pitfall

A key finding is that standard SAC auto-tuning (\alpha) is detrimental to sensory policies. High entropy forces the agent to keep moving the camera to maximize action diversity, which prevents the "fixation" behavior required for task stability. We recommend a fixed, lower-entropy coefficient for sensory policies to ensure consistency over exploration.

Operational Limitations

* Latency: Real-world hardware may have high costs for adjusting physical sensors.
* Physical Dependencies: Current models assume independent sensory movement. In many robots, cameras are "eye-in-hand" (physically tied to the manipulator), requiring future research into weighting or voting mechanisms to resolve policy conflicts between task-reach and task-view.


--------------------------------------------------------------------------------


6. Conclusion & Future Outlook

SUGARL establishes a robust framework for agents to master active perception in partially observable environments, representing a major contribution to the field of Embodied AI.

Final Contributions

1. The SUGARL Framework: A scalable architecture for joint sensory and motor policy optimization.
2. Intrinsic Sensorimotor Reward: An online, self-supervised penalty system based on inverse dynamics.
3. The Active-Gym Wrapper: A standardized toolset for the research community to transform standard RL environments into ActiveVision-RL benchmarks.

Strategic Future Work

The next evolution of this research will focus on integrating physically dependent sensor movements and exploring novelty-seeking incentives to improve prediction accuracy for dynamic environmental objects beyond the agent itself.

Final Statement: By effectively bridging the gap between perception and action, SUGARL provides the foundational architecture for agents capable of navigating the complex, occluded, and open-ended environments of the real world.
