---
title: "Unitree Go2: Learning to Walk in Simulation"
excerpt: "Training a quadruped walking policy in NVIDIA Isaac Lab and preparing it for the robot's own controller."
order: 1.3  # PROVISIONAL, waiting on Miguel's call: after the cart pole page (1.2), before the C++ capstone (1.5)
completed: "In progress"
img: unitree-go2-walking/thumbnail.jpg  # frame at 8 s of assets/video/go2_walking.mp4, cropped to 5:3
# img-position: 50% 50%
---
<div class="section-header" markdown="1">
**Personal project. In progress since November 2026**
</div>

I trained a Unitree Go2 quadruped to follow walking commands in NVIDIA Isaac Lab. The robot model, training task and reward come from Unitree's open source template. I kept them unchanged so I could focus on the path from a trained policy to code that can run on the robot.

All results so far are from simulation.

<figure class="plot-figure" style="max-width: 640px;">
<video class="lazy-video" loop muted playsinline preload="none" style="width: 100%; display: block; border-radius: 4px;" aria-label="The trained Go2 policy walking in Isaac Sim">
<source src="/assets/video/go2_walking.mp4" type="video/mp4">
</video>
<figcaption>The trained Go2 policy walking in Isaac Sim.</figcaption>
</figure>

**Project goals**
- Train a policy that follows forward, sideways and turning commands.
- Export it to the controller that runs on the real robot.
- Check it in a second physics engine before trusting it on hardware.

<div class="section-header" markdown="1">
**Training**
</div>

The policy runs 50 times per second and sets a target angle for each of the 12 leg joints. It has no camera. It only reads the body's rotation rate and tilt, the joint angles and speeds, its own last action and the commanded velocity.

To keep the policy from depending on one exact simulation, training varies the ground friction and adds up to 3 kg to the body or removes up to 1 kg. It also adds sensor noise and shoves the robot every 5 to 10 seconds.

4,096 simulated robots trained in parallel on a laptop with an 8 GB RTX 2070. The run took 2 hours and 18 minutes for 1,500 iterations, which is 147 million steps.

<div class="data-table" markdown="1">

| Result at the end of training | Value |
|---|---|
| Walking velocity error | 0.12 m/s |
| Turning velocity error | 0.10 rad/s |
| Episodes that ran the full 20 seconds without a fall | 98.8% |

</div>

These were measured on flat ground during training, with the shoves and sensor noise on. Commands went up to 1.0 m/s forward or backward, 0.4 m/s sideways and 1.0 rad/s turning.

<div class="section-header" data-toc-label="Zero gain bug" markdown="1">
**A bug that would have dropped the robot**
</div>

The export step writes a settings file that tells the robot how stiff each joint should be. It wrote every joint's stiffness and damping gain as zero, so a real robot would have gone limp as soon as the policy took over.

I caught it while preparing the policy for a second simulator. The template was reading the simulator's built in joint gains, which are zero for this robot because its motors are modeled separately. I changed the exporter to read the gains from the motor model and exported again. The file now has a stiffness of 25 and a damping of 0.5, the same values used in training.

<div class="section-header" data-toc-label="Deployment prep" markdown="1">
**Getting the policy ready for the robot**
</div>

- The policy is exported to ONNX and loaded by Unitree's C++ controller, the same program that would run on the real robot.
- I built that controller and Unitree's MuJoCo simulator. The two connect, and the controller loads the policy and its settings.
- A gamepad will switch the robot between standing, walking and passive modes, and its sticks set the velocity command.

The walking test in MuJoCo is next. A policy that works in two different physics engines is less likely to depend on the quirks of one.

<div class="section-header" data-toc-label="Updated template" markdown="1">
**Training on the updated template**
</div>

Unitree updated the template in December with a new reward, faster sideways commands and shoves that also tip and twist the body. I trained a second policy on it for 1,500 iterations, which took 2 hours and 38 minutes. 98.4% of its episodes ran the full 20 seconds, with an error of 0.23 m/s for walking and 0.13 rad/s for turning. The two tasks are different, so those errors can't be compared directly with the first policy's.

<div class="section-header" markdown="1">
**What's next**
</div>

- Drive the policy with a gamepad in MuJoCo.
- Run the same test on the second policy and pick the better one.

<div class="section-header" markdown="1">
**Progress log**
</div>

<div class="data-table" markdown="1">

| Date | Progress |
|---|---|
| December 4, 2026 | Trained a second policy on Unitree's updated template. |
| November 26, 2026 | Moved to Isaac Lab 3.0 and confirmed the first policy exports the same way. |
| November 25, 2026 | Found and fixed the zero gain bug. Built the robot controller and the MuJoCo simulator. |
| November 24, 2026 | Trained the first walking policy and recorded the video. |

</div>

<div class="section-header" markdown="1">
**Tech details**
</div>

Isaac Sim, Isaac Lab, PyTorch, RSL-RL (PPO), ONNX, MuJoCo, Unitree SDK2, Docker, Python, C++

<div class="section-header" data-toc-label="Builds on" markdown="1">
**What this builds on**
</div>

- [unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab), Unitree's training template and robot controller
- [unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco), Unitree's MuJoCo simulator
