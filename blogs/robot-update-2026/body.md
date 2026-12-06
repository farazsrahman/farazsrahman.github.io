____

# Update on Robot Learning (November 2026)

![[scene.mp4]]

A lot had changed since my internship at Dyna in 2025. I've spent some time exploring broadly since then, but flew back to SF in October 2026 to catch up with robotics friends and see where I should re-enter the field. 
<!-- Getting robot learning to work has taken its first firm steps outside the world of research.  -->
This blog started as disparate notes on some projects I was hacking, but I thought I'd put them together to help me materialize what I should work on.

This post is loosely organized, but here is a rough outline: 

[TOC]

### LLMs Are The First Promptable Robot Models
^1eceb1

I landed in SF to find a layer of angst surrounding GPT-6 Astra's performance on robot manipulation. 
<!-- This order-of-magnitude improvement in performance has most reminiscent of the early days in coding agents.  -->
Seeing ChatGPT [physically paint the Golden Gate bridge](https://x.com/cdngdev/status/2097339677128982873) yielded a similar feeling to watching Claude generate trust-worthy python code for the first time. The wall between the LLMs and physical world has been torn down (and it seems quite violently too). 

A lot of blogs / papers have already discussed the meaning of this result in depth, so I'll highlight two that I think provide a good overview: [End of Robot Learning and The Last Research Agenda](https://vedder.io/misc/end_of_robot_learning.html), [GPT‑6 Astra on robotic manipulation](https://openai.robocurve.org/gpt-6-astra/).

In short, OpenAI is training ChatGPT on verifiable 3D reasoning tasks (e.g. GPT-6's release [video](https://openai.com/index/gpt-6-astra/) featured 3D design in Blender) that have strong transfer to robotic manipulation, and are directly training on robotics tasks now. As is the established pattern with coding and math, we should only expect frontier models to *destroy* any task in front of them with verifiable reward.  

<!-- Let's take a moment to dwell on this...

The only reasonable assumption I can make is that robotic control will have a similar trajectory to coding agents, and over the next year I'd expect:

- API offerings that are better and cheaper than the best VLAs today
- The first positive ROI deployments of robots
- Language prompting will *replace* tele-op to teach models new behaviors -->

Though, beyond sheer performance on benhcmark tasks, I think the *least appreciated* capability of Astra is it's *prompt-ability*.


**Prompt-ability**

Startups are better off iterating on what tasks their robot does to help their business rather than iterating on policies to improve performance on a particular task. Previous VLAs so far have had poor "promptability", and we haven't seen any robot companies that can be truly "hands-off" with the model. In particular, Physical Intelligence's [API Beta](https://www.pi.website/blog/api-beta) still required deployment companies to collect their own data for fine-tuning to adapt to new tasks. I don't see a world where the startup ecosystem thrives on fine-tuning shops. 
![[pi-api-ft.svg]]
Caption: Workflow diagram for the Pi API Beta program from their official announcement blog.

In my book, GPT-6 Astra's most impressive property is that a user can meaningfully shape it's *behavior* via language alone. I built a task in ManiSkill to test out Astra's ability to follow indstructions. Astra is given a pre-specified design and asked to stack the blocks on the table to achieve it. The first attempt was succesfuly but some blocks were placed incorrectly making it impossible to fix the structure. The fix was as *simple* as prompt-engineering Astra to inspect placements and fix mistakes!

![[astra-prompt-comparison.mp4]]
Caption: Astra demonstrates improvement in performance for a block stacking task when asking it to fix its own mistakes.

A second item to note is that promptability is going to *accelerate robot reinforcement learning*. In 2025, there was a lot of buzz about RL on action-chunked policies. These methods added exploratory noise to the action-commands of a robot to emulate the Gaussian policies used for classic deep-RL control results. In reality, an $\epsilon$ nudge to your policy's low-level outputs isn't going to save it from misplacing a block. In the example, above what was necessary was *a semantic change* in the plan that Astra use to grasp blocks entirely. Building the bridge between language and semantic control of our robot will allow LLM RL approaches to perform much faster autonomous improvement to policies. 


### WAMs Miss the Point
^f822e0

*This section is going to be similar spirit to the section [[Updating My Robot Learning Priors in October 2026#^1eceb1|above]], it may be easier to build capable robots on top of general intelligence than build general intelligence out of capable robots.*

<!-- Scaled up world models like the [Genie series](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) have inspired  -->
A handful of startups have adapted their "VLA" pre-training recipes into "WAM" pre-training which spit out video in addition to action chunks. It shouldn't be surprising ingesting that more data via video-prediction improves model performance, but I think this approach  *misses the forest for the trees*. The value of world models provide were the opportunity to build robotics on top of a broad foundation of *general intelligence* not the other way around. 

<!-- [Insert diagram: Bottom-up vs. Top-down intelligence] -->

For perspective, consider if we took all the code from the GPT-4 pre-training corpus and then trained an LLM on the coding data *only*. We would probably have a world-class code completion model. If we included documentation and in-line comments as additional natural language signal, perhaps this completion model would build rudimentary prompt-ability. 
<!-- Maybe the model would even be strong enough for some to raise their eyebrows and begin to question the future of software engineering.  -->
However, this model would *never* be capable of human-interaction or long-horizon reasoning, the two features that allowed LLMs to move from useful code generation to a truly independent agent. I think it's correct to keep a similar mental model for robots.

We should expect VLAs trained on egocentric video, sub-task prediction, etc. to outperform those without it, but the greatest levels of generalization, prompt-ability, and down-stream sample efficiency will come from building the broadest basin of *general intelligence* **first**. It seems like more robotics labs are realizing this as well. 

![[FAR-1-omni-model.png|300]]

<!-- In particular, I think [Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) from DeepMind is a good example of what form-factor this *general physical intelligence* might take. The model allows language and keyboard actions for interaction while providing photo-realistic rendering and maintaining state when an object moves out of camera. In many senses, it is an *omni-model* that provides all the requisite primitives that one should expect from a physically intelligent being. -->

<!-- [Insert clip from Genie 4] -->

**What's new**

Building a strong "world model" was largely constrained (no surprise) by access to data. Even for action-free video prediction, the internet (YouTube), though rich in content, is filled with videos (e.g. talking heads) that don't provide meaningful information about the world around them. 

Coding agents paired with photo-realistic simulation may now be both cheaper and higher-signal. I can literally prompt Claude Code to make the Jenga task from [[Updating My Robot Learning Priors in October 2026#^1eceb1|above]] look photo-realistic without changing out of the Maniskill sim!

![[photoreal_jenga_lit.png|300]]

More than this, when you generate environments in a sim you get supervisory labels for free. 


![[photoreal_jenga_w_label.png|300]]


Agent-driven scene generation will undoubtedly become the cheapest source of 3D data for world/omni-model training. Code-as-policy scripts can provide expert action trajectories for any novel / interesting task a human (more likely agent) can think of. 

*The novelty pump may literally be to ask GPT-6.5 for more pre-training data.*

In fact, we can already do this with toy versions of the problem! 
<!-- The [Kinetix](https://kinetix-env.github.io/) 2D physics engine is a good setting to try this on because:
1) It is 2D, so I don't need giga-compute to make descent models
2) It uses a symbolic design framework that makes it easy to design very diverse environments
3) It has continuous physics and contact dynamics which are important problems for physical intelligence to understand. -->
I've been trying to train a state-based dynamics model for the [Kinetix 2D Physics Engine](https://kinetix-env.github.io/) to understand how hard it is to get a neural network to learn physics. Pre-training this dynamics (world) model is hard, but one of the most valuable levers has been asking Claude Code to generate diverse environments *and* policies to build a pre-training corpus. 

![[kinetix_three_panel.gif|800]]

Extending this to 3D and photo-realistic sims should not be hard to imagine, and is a direct lever that allows compute in and performance out. 

### Full-stack Robotics Is No Longer Hard

*I finally got around to buying an SO-101 arm last weekend...*

Between strong coding agents for debugging and code-as-policy for demonstrations, getting a policy up and running is so easy now its unsettling. The situation is best explained by describing truly how *little* effort it takes to build a full-stack system.

I wanted to get the SO-101 to be able to locate and pickup a plug placed arbitrarily in its reachable space. This took three steps
1) Asking Claude to make a digital-twin calibration procedure for my SO-101 and providing safety constraints so the arm would not e.g. slam itself into the table.
2) Asking Claude to design scripted privileged experts of the task in simulation for for real2sim behavior cloning.
3) Asking Claude to build a real-time control stack factoring to allow for smooth inference of the policy

A day of iteration between three steps let me put together a policy with 90% success rate (see video above). I did oversee and guide Claude through all the work that it did, but that shouldn't beat around the fact that 1) this would have taken at least a few weeks to build out just last year 2) agents will probably get better at this task - frontier labs are already on the hunt for "robotics dev" RL envs to get agents better at debugging robots. 

Here is a quick look at the async-inference architecture and visualizer I had Claude build out

![[so101-async-grasps.mp4]]

I'm going to leave further details to a dedicated dev log. 

### Dexterous Manipulation and Hardware
^2163ca

The area of robot learning that I've been least familiar with is dexterous manipulation (which I define as anything to do with robotic hands). Most tools are desiged for humans, so dexterous manipulation could be a huge enabler for general purpose automation. However, dexterous control has not undergone the same step-function changes in performance as bi-manual systems over the last few years. 

What makes learning to control hands hard? I think the biggest challenges can be placed in one of these two buckets:

- (Problem A) High Degree-of-Freedom systems are harder to learn due to the curse-of-dimensionality
- (Problem B) Hand hardware is imprecise and hard to model leading to large sim2real gaps


Problem A has to do with sample efficiency: higher-DoF hands provide larger configuration spaces for RL to explore. Problem B can be transformed into sample efficiency problem via domain-randomization. Most state-of-the-art dexterous manipulation results in the 2020-2024 era were downstream building sim2real pipelines and using lots of GPUs to overcome these sample inefficencies. 

My hunch is that the core methodological principle enabling bi-manual manipulation - recording high-fidelity trajectories from real-world demonstration - has not as worked as well for dexterous manipulation because dexterous tele-op infrastructure is more expensive, harder to manufacture, and less precise.

On the other hand, there have been a handful of works approaching the core problems A and B more directly via thoughtful *hardware-design*.


<!-- the result of translating success in deep RL from [games](https://deepmind.google/research/alphago/) and physical [sims](https://arxiv.org/abs/1509.02971) to the real world. The most consequential work built [strong sim2real systems](https://arxiv.org/abs/1910.07113), and [others](https://arxiv.org/pdf/2211.11744) showed how to simplify them for increased generalizability. Along the way, many projects [improved techniques](https://eureka-research.github.io/dr-eureka/).

Fundamentally these methods use GPU-hours to overcome the sample inefficiency of learning to control a high-DoF system (Problem A) and power domain random to overcome sim2real including hardware imprecision (Problem B).  -->

<!-- **Dexterous Manipulation in the Context of Large Scale Robot Learning**

A handful of research projects have taken the methodological principles from bi-manual manipulation and applied them to hands. Though these directions were certainly worth trying, they have not had the same impact on hands as they have had for arms. Dexterous hand tele-operation is both *more expensive* and *less precise* than what ALOHA and UMI can provide for bi-manual manipulation making it hard to justify scaling.

Again these systems will probably find some use, but they evidently have not been the same performance unlock for hands as they were for bi-manual arms. 

Rather, I think that the most exciting progress is coming from *thoughtful hardware design*. 
-->

**Robot Hardware-Robot Learning Co-design** ^ae3d35

Hand hardware has historically been built with either of the two following objectives in mind:

- (1) maximizing anthropomorphism (e.g. tendon-driven Shadow hand, Sharpa Wave)
- (2) minimizing cost (e.g. Allegro Hand, LEAP Hand). 

These designs were valuable in the early days when it was not clear what made a hand great aside from likeness to a human (1) or accessibility (2). A lot of progress have been made on these research platforms, but now that it's known what algorithms work to control them, I've seen some companies / labs work towards designing hardware with *learnability* in mind. 

Origami Robotics is a great example of such a company, and I found their [blog](https://www.origami-robotics.com/blog/dexterity-deadlocks) particularly insightful. They discuss how high-ratio gearboxes within actuators lead to many sources of proprioceptive error preventing accurate sensing in sim2real deployment. 

<!-- Bi-manual arms (e.g. I2RT YAMs) and locomotion platforms (e.g. the Unitree Go2) side-step high-ratio gearboxes by using larger motors that enable high-torque outputs even without a complicated transmission. Origami's   -->

One common source of error they discuss is *backlash* (play in the actuator's rotor that comes from gaps between gear teeth). I put together a small model on of backlash on the Shadow hand cube reorientation task in Isaac Lab to understand this better.

![[stiction-demo.mp4]]
In this video you can see the model of backlash results in the sensory perception "lagging" behind what the true finger pose achieved. Most hardware that previous SOTA were run on suffered from this problem. 

![[backlask-repose.mp4]]
This is a cube repose policy trained without any simulated backlash and rolled out with ~2 degrees of backlash. You can see that the orange silhouette is always slightly mis-aligned with the true grey hand. This rollout only achieves 4 reposes in 6 seconds compared to the 6 a policy with perfect sensing would achieve. I wrote up a full notebook with technical details on this experiment [here](https://colab.research.google.com/drive/1RS-1_Ap3tP6df5Czpl9AV6dv8kgXqOK5?usp=sharing).

![[backlash-effect-plot.png|500]]

If we seep back lash width we see a smooth decrease in performance (measured by environment return) including a smooth increase in the fraction of episodes where the cube was entirely dropped. 

Aside from Origami Robotics, Boston Dynamics also released a [blog](https://bostondynamics.com/blog/robot-hands-for-modern-ai-and-real-work/) on their new hand hardware design which is motivated by many of the same principles. They are using direct-drive motors like Origami, but have also reduced the system to only use 13 degrees of freedom by removing a finger and being thoughtful about where they place joints. A 13-DoF action-space has far fewer configurations than that of 22-DoF platforms like the Sharpa Wave, and I'd anticipate that a lot of sim2real transfer problems become easier for them. 

![[bd-hand.jpg|500]]

There is also quite a bit of exploratory bridging the gap between learning and hardware from the other direction as well. [Beyond Binary](https://arxiv.org/abs/2605.28812) design analytic representations to reduce dimensionality of dense tactile sensing to ease learning without sacrificing information. [Current as Touch](https://arxiv.org/abs/2607.03529) and [Neural Actuator](https://arxiv.org/abs/2607.11734) show that the telemetry from actuators alone may be used to create "ghost" force and tactile sensors on the robot.

I think the gap between hardware and learning algorithms will be the most important bottleneck to getting dexterous hardware to work. This is a mechanical design problem, so it (unfortunately) not going to move at the speed of coding agents. However, there are a lot of strong teams committing resources to solve this problem, so I don't think we should be surprised if hands also start working within the next year. 


### My Takeaways
^d50134

In general, I think general-purpose robotics as a research question is solved in a weak sense. Let me formalize this to be specific:

**Q1: Do the methods necessary to develop *some* general robotic intelligence exist today?**

I think the answer this question is quite firmly, yes. If GPT-6 Astra isn't already a sufficient example, I think that whatever OpenAI releases next will be. There is still a ways to go in making general intelligence economical, available and productive, and I think figuring this all out is the core challenge that robot startups face. 

The strong version of this question replaces "*some*" with "*any*" is still open-ended. Enabling policies to meaningfully capture tactile information, creating models that achieve generality *without language* (like monkeys), and highly-agile systems will probably benefit from exploratory academic work. 

However, for those of us who are *application driven*, focus is ready shift onto the next question:

**Q2: How do we finance, integrate and scale existing methods to instantiate a general robotic intelligence?**

The vast majority of progress in 2025 was downstream of working towards this answer question. The scope of work here has expanded beyond robot learning into building infrastructure, software, operations pipelines, and financing to get systems to work. There are still many unanswered questions and each robotics company will have a unique set of incentives and constraints. 

However, this stage is only the end of a beginning. Assuming we have strong implementations in 2-3 years, attention will need to shift again:

**Q3: How do we leverage general-purpose robots to generate value in the world? (Insert your definition of value)**

For Q2, I mentioned that robot learning is beginning to rely on great hardware, software, and computing to drive progress. Each of these component technologies had their moment in the past and are now contributing the moment of robotics right now. Soon enough, robotics will be but another humble component in the technology stacks that powering tomorrow. Autonomous labs and energy infrastructure are the two applications I am most excited by, but agriculture, home-building, and every other important aspect of human life will be touched as well. 

Empowering a community to leverage these tools to help others will be an important challenge in the future. How do we create meaningful lives when mental and physical work are automated? How do we avoid a WALL-E endgame?


**Q4 (Bonus): What does this mean for me (Faraz)?** 

Math and programming introduced me to optimization, deep learning, control and then robot learning. The world is very different than it was 4 years ago (in 2022). In particular, math and programming (as we knew it) have been automated. 

I think many CS students my age have taken time to reflect on why they chose to do what they do, and I am no different. 

Beyond the low-level enjoyment of writing code and proving theorems, there were two higher-level principles that (in retrospect) motivated most of my work throughout undergrad. The first (P1) is a general curiosity about the modern system of innovation, from scientific foundations to revolutionary products. The second (P2) is a deep appreciation for human communities including but not limited to the ones I am a part of myself. Working on robot learning will not involve low-level math or programming the way it used to a few years ago, but the transition from Q1 to Q2 and eventually Q3 are still quite aligned my higher-level motivations.

The modern-robot learning stack is *dense*. Software systems, hardware systems, compute management, AI training, data operations and procurement, product development, partnerships and fundraising are all moving components in the intricate system that is a robot learning startup. Understanding how to move each of these jigsaw pieces into place is an incredibly interesting challenge that bridges innovation at three levels: research, engineering, and product. 

In the future, the applications of robotics are going to power many more cycles of innovation and technology for me to continue to work on and learn about. More importantly, they are going to impact how we get food, put roofs over our heads, how we clean and treat the environment, whether we go to space and more (and likely all within our lifetimes). Many people will be impacted by these changes and its important for someone to be thinking ramifications down the line, and I don't think there is really any place aside from the frontline to see where things are going.

In many ways, these feelings rejuvenated my excitement for the field and makes me quite grateful that I had the opportunity to make contributions early on. I'll have to keep this blog posted on what is next :)
