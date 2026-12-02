---
permalink: /
title: "Welcome to my homepage!"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Ph.D. student in Software Engineering at [National University of Defense Technology](https://www.nudt.edu.cn/), Changsha, China.

<div style="border-left:4px solid #1A6EBC; background:#f4f8fd; padding:0.8em 1em; margin:1.2em 0; border-radius:4px">
  <strong>Seeking a visiting research position (CSC-funded), July 2027 – July 2028</strong><br>
  I am looking for a host group for a CSC-funded joint-training visit of <strong>12 months</strong> (duration can be adjusted), working on safe embodied task planning and execution, agentic robots, or VLA models. I have hands-on experience deploying AI algorithms on real hardware and would be glad to contribute to an ongoing project.<br>
  If your group might host me, I would be very happy to hear from you: <a href="mailto:xiaozhiqun@nudt.edu.cn">xiaozhiqun@nudt.edu.cn</a>
</div>

## About Me

I came to robotics through building electric racing cars. As an undergraduate in Vehicle Engineering at Central South University, I joined the university's Formula Student team, and I served as assistant technical director to co-operate with other teamates to build an electric racing car from scratch each year; in 2019 the team won the **First Prize at the NIO Cup China Electric Formula Student Competition (FSEC)** in Zhuhai. That is where I first built a comprehensive engineering system and learned how to work effectively with others.

I then moved from vehicles to autonomous robotics and was formally trained in research. During my M.S. and now Ph.D. at NUDT, my work has kept returning to the same underlying question: **how should a robot act safely and efficiently when operating in the open world?** My published work treats the plan as something that must be revised online as sensing arrives; my more recent work asks how such plans can be executed faster by running independent actions in parallel. 

My current direction moves toward embodied systems that can reason, act and stay safe: **embodied intelligence, agentic robots, VLA models, and safe AI systems**.

If you would like the full record — degrees, awards, publications and skills — it is on the [CV page](/cv/).

<TABLE>
<tr>
<td width="50%" align="center" style="vertical-align:top; padding:0 4px 4px 0">
  <img src="/images/fsec/fsec-2019-track.jpg" alt="The E16 car on the track at the 2019 FSEC" style="width:100%; border-radius:4px; display:block">
  <div style="font-size:0.78em; color:#666; padding-top:4px">Central South University's E16 at the 2019 FSEC</div>
</td>
<td width="50%" align="center" style="vertical-align:top; padding:0 0 4px 4px">
  <img src="/images/fsec/fsec-2019-finish.jpg" alt="The team at the finish arch of the 2019 FSEC" style="width:100%; border-radius:4px; display:block">
  <div style="font-size:0.78em; color:#666; padding-top:4px">The finish line, 2019 China FSEC, Zhuhai</div>
</td>
</tr>
</TABLE>

<div style="margin:1.2em 0 0.4em 0">
  <img src="/images/projects/mecanum-robot-2021.jpg"
       alt="Mecanum-wheel robot built for the 2021 Engineering Training Competition"
       style="width:50%; max-width:620px; border-radius:4px; display:block; margin:0 auto;">
  <div style="font-size:0.78em; color:#666; padding-top:4px">The mecanum-wheel robot I built for the 2021 Engineering Training Competition and won Second Prize when in Central South University. Built on Arduino: motor control, the pan-tilt vision module and the wiring were all developed from scratch, with the vision module providing the visual feedback for autonomous navigation.</div>
</div>

## Beyond the Lab

Outside research I hike, play table tennis and swim — partly because they are the same kind of problem as my work, just with better feedback.

## Selected Publications

**Published**

- **AReM-Plan: An Agenda-Guided Neuro-Symbolic Framework for Safe Embodied Task Planning**
  *Zhiqun Xiao* (first author), et al.
  Accepted at the *AAAI Conference on Artificial Intelligence (AAAI 2027)*, 2026.

  LLMs are remarkably good at high-level task planning, but their probabilistic nature offers no guarantee that a generated plan is *safe*. AReM-Plan separates the problem into three stages: an **Agenda** stage where the LLM specifies only what must be achieved and in what order, a **Realize** stage that grounds this into symbolic action schemas, and a **Monitor** stage that independently replays the resulting trajectory and rejects anything that violates the temporal safety constraints. On 150 VirtualHome tasks across six LLM backbones, this raises the average safe success rate from 0.387 (strongest baseline) to **0.859**, with the margin widening on longer-horizon tasks.

- **[OCP: An Online Contingent Planning Method for Robot Tasks with Incomplete Knowledge](https://doi.org/10.1007/978-981-97-5675-9_4)**
  *Zhiqun Xiao*, Shuo Yang, Yuanzhou Xue, Shuo Wang, Xinjun Mao.
  In *Advanced Intelligent Computing Technology and Applications (ICIC 2024)*, Lecture Notes in Computer Science, vol. 14879, pp. 39–50. Springer, 2024.
  
  Robot tasks are often specified against an initial state the robot cannot fully observe, and classical planning does not handle the resulting uncertainty. This paper presents an online contingent planning method that interleaves planning and execution: rather than committing to a full offline plan, the robot senses, updates what it believes about the world, and replans as new information arrives. This lets the robot still find a feasible plan when its knowledge of the initial state is incomplete.

<div style="margin:0.8em 0 0.2em 0">
  <video src="/images/videos/ocp-demo.mp4"
         poster="/images/videos/ocp-poster.jpg"
         controls preload="none"
         style="width:78%; max-width:660px; border-radius:4px; display:block; margin:0 auto;"></video>
  <div style="font-size:0.78em; color:#666; padding-top:4px; text-align:center">
    OCP running on the TiaGo robot: the plan is revised as observations arrive (Part I), followed by a comparison with CFF and DESPOT in planning and execution time (Part II).
  </div>
</div>

**Unpublished manuscripts**

- **Optimizing Contingent Plans with Parallel Relations and Leveled Plan Graphs**
  *Zhiqun Xiao* (first author), manuscript, 2024.
  
  Contingent plans are trees that branch on observation, but a tree enforces a strictly sequential execution order, so actions that could run together are serialized. This work introduces **POCP**, a parallel optimization approach: rules identify which actions in a branch are independent, a planning graph model turns each action sequence into a *leveled plan graph* whose actions can be executed level by level, and an algorithm assembles these graphs into a new tree structure. Evaluated on three robot domains covering the main parallelizable cases — one robot multitasking, multiple robots working in parallel, and multiple robots collaborating on a shared task — POCP cuts task execution time by about **15%** on a single robot, up to **41%** on average with two TiaGo robots, and **12.5%–28%** in the collaborative box-pushing domain.
  <br />See the [detailed description](/publication/2024-07-02-paper-title-number-2) and the demonstration videos below.

## Demonstration Videos

End-to-end execution of the optimized contingent plans on a **TiaGo** mobile manipulation robot, built with ROS and simulated in Gazebo. The left panel shows the action stream dispatched by the planner and the right panel the robot executing it in the coffee-serving environment.

<TABLE>
<tr>
<td width="50%" align="center"><video src="/images/videos/cocg-demo.mp4" poster="/images/videos/cocg-poster.jpg" controls preload="none" width="100%"></video></td>
<td width="50%" align="center"><video src="/images/videos/cff-baseline-demo.mp4" poster="/images/videos/cff-baseline-poster.jpg" controls preload="none" width="100%"></video></td>
</tr>
<tr>
<td align="center"><b>POCP: leveled plan graph execution</b><br/>Actions grouped into levels are carried out in parallel.</td>
<td align="center"><b>Baseline: sequential CFF plan tree</b><br/>The same task executed action by action.</td>
</tr>
</TABLE>

