---
title: "Cart Pole: Classical Control vs Reinforcement Learning"
excerpt: "Balancing and swinging up one inverted pendulum with three controllers, scored the same way."
order: 1.2  # PROVISIONAL, waiting on Miguel's call: after ROAR (1), before the Go2 page (1.3) and the C++ capstone (1.5)
completed: "In progress"
img: cart-pole-control/cartpole_caught.png
# img-position: 50% 50%
---
<div class="section-header" markdown="1">
**Personal project. In progress since November 2026**
</div>

A cart slides along a rail with a pole hinged on top. The controller can only move the cart, and it has to keep the pole upright. I'm building one cart pole and running three controllers on it to see what each approach is good at.

1. Classical control, with a linear quadratic regulator (LQR) for balance and an energy based controller for swing up.
2. Reinforcement learning (RL) trained in NVIDIA Isaac Lab, then moved to the hardware.
3. PILCO, an RL method that learns directly on the machine from a few seconds of data.

All results so far are from simulation. The firmware and Raspberry Pi code are written, and building the rig is next.

**Project goals**
- Score all three controllers the same way on the same machine.
- Train a policy that survives the move to hardware by randomizing the physics, sensor noise and delay in simulation.
- Find out when RL is worth the extra work over a classical controller.

<div class="section-header" markdown="1">
**Simulating the real machine**
</div>

The real cart will use a stepper motor, which follows motion commands instead of force commands. Isaac Lab's cart pole template pushes the cart with a force, so I changed the action to a cart acceleration. The simulated controller now sends the same command the real one will, 100 times per second.

I checked the simulated cart by fitting a linear model to 132,000 samples of its motion. The fit matched the pole's physics closely, and I designed the LQR from that fitted model.

The pole and rail dimensions are placeholders until I measure the real parts, so the scores below will change.

<div class="section-header" markdown="1">
**Balance results**
</div>

Each controller ran on 1,024 simulated carts for 10 seconds. A perfect score is 10, and points are lost when the pole tilts, the cart drifts or the controller works too hard. The harder test varies the pole's mass and center of mass, adds sensor noise and delays each command by up to 20 ms.

<div class="data-table" markdown="1">

| Controller | Ideal simulation | Randomized physics, noise and delay |
|---|---|---|
| LQR, tuned | 9.81 | 9.57 ± 0.19 |
| RL policy | 9.45 ± 0.42 | 9.39 ± 0.40 |
| LQR, first version | 9.82 | 6.35 ± 2.96 |

</div>

All three kept the pole up in every episode. The first LQR looked best in the ideal simulation, but its gains were so aggressive that it amplified sensor noise and jittered. Penalizing cart acceleration more fixed that. For plain balancing the tuned LQR beats RL, and it takes about a minute to design.

The RL policy needed one change to train on the harder test. During training, the critic (the network that judges the policy) sees the true state without noise. The policy still sees only noisy readings, as it will on the real machine. Without that change, the pole stayed up but the cart drifted off the rail.

<div class="section-header" markdown="1">
**Swing up with RL**
</div>

Here the pole starts hanging down, and the cart has to swing it up and catch it. The RL policy took five training runs to get there.

<div class="data-table" markdown="1">

| Run | What changed | What the policy learned |
|---|---|---|
| 1 | Same reward as the balance task | Drive off the rail, because ending the episode early cost nothing |
| 2 | Leaving the rail costs the rest of the episode | Sit still with the pole hanging |
| 3 | A smoother reward that pays for any upward angle | Still sit still. The rail penalty seemed to stop it from exploring |
| 4 | The simulated cart brakes at the rail ends, like the real firmware | Swing the pole over the top, but not catch it |
| 5 | 2,000 more iterations from run 4 | Swing up, catch and hold |

</div>

The fix was making the simulation match the machine. The real firmware brakes the cart before it reaches the end of the rail, so the simulation shouldn't end the episode there. Once I modeled that braking, the policy had room to explore. Runs 4 and 5 took about 26 minutes of training in total.

I then ran the final policy for 20 seconds on a software copy of the rig. It got the pole upright in 3.2 seconds and held it to the end.

<figure class="plot-figure">
<a href="/assets/img/projects/cart-pole-control/swingup_graph.png" target="_blank" rel="noopener" title="Open full size"><img src="/assets/img/projects/cart-pole-control/swingup_graph.png" alt="Two panel graph of pole angle from upright over a 20 second trial, starting from hanging at 180 degrees. Top, after 1,000 iterations: the angle keeps reaching 0 and swinging back up to 180, faster and faster. Bottom, after 3,000 iterations: the angle drops to 0 at 3.2 seconds and stays inside the green band within 10 degrees of upright until the end" width="1365" height="945" loading="lazy"></a>
<figcaption>Pole angle in one test per policy. After 1,000 iterations the pole keeps reaching the top and falling through. After 3,000 iterations the policy catches it at 3.2 seconds and holds it.</figcaption>
</figure>

<div class="figure-pair">
<figure class="plot-figure">
<a href="/assets/img/projects/cart-pole-control/cartpole_swinging.png" target="_blank" rel="noopener" title="Open full size"><img src="/assets/img/projects/cart-pole-control/cartpole_swinging.png" alt="Several simulated cart poles on parallel rails in Isaac Sim, their poles swinging below the rail" width="948" height="474" loading="lazy"></a>
<figcaption>Simulated carts swinging their poles.</figcaption>
</figure>
<figure class="plot-figure">
<a href="/assets/img/projects/cart-pole-control/cartpole_caught.png" target="_blank" rel="noopener" title="Open full size"><img src="/assets/img/projects/cart-pole-control/cartpole_caught.png" alt="The same simulated cart poles later, with the front two poles balanced upright above their carts" width="948" height="474" loading="lazy"></a>
<figcaption>Later, with the front two balanced. The outward lean is camera perspective.</figcaption>
</figure>
</div>

<div class="section-header" data-toc-label="Choosing the pole" markdown="1">
**Choosing the pole before building it**
</div>

I used the classical swing up controller to pick the pole's length. I tested it on 20 combinations of pole length and cart acceleration, with 30 randomized trials each.

The pole reached the top in every combination. The catch is what failed, because the cart was often already at top speed or close to the end of the rail when the pole arrived. Poles with their center of mass 0.2 to 0.3 m from the pivot were caught in 70 to 90% of trials. With the template's longer pole (0.47 m), that dropped to 37 to 60%.

<div class="section-header" data-toc-label="PILCO" markdown="1">
**Learning from 7.75 seconds of data**
</div>

PILCO builds a statistical model of the machine from each attempt and uses it to improve the controller. I tested its balance controller with Isaac Sim standing in for the real rig. The first random attempt dropped the pole in under a second. After three rounds of learning and 7.75 seconds of total data, the controller balanced a 10 second trial and kept the pole within 2.2° of upright. It scored 8.28.

<figure class="plot-figure" style="max-width: 640px;">
<a href="/assets/img/projects/cart-pole-control/cartpole_pilco.png" target="_blank" rel="noopener" title="Open full size"><img src="/assets/img/projects/cart-pole-control/cartpole_pilco.png" alt="A single simulated cart pole in Isaac Sim with its pole balanced straight up" width="1280" height="720" loading="lazy"></a>
<figcaption>The PILCO controller balancing the pole in Isaac Sim.</figcaption>
</figure>

<div class="section-header" data-toc-label="Hardware prep" markdown="1">
**Getting ready for hardware**
</div>

An Arduino Uno will generate the step pulses, read the sensors and stop the cart at the rail ends. A Raspberry Pi 5 will run the controller over USB serial. All three controllers use the same firmware, the same Pi code and the same scoring, so only the controller changes between tests.

- The software copy of the rig speaks the same serial protocol as the Arduino and rounds the pole angle like the real 12-bit sensor. I use it to test the Pi code without hardware.
- The Pi code refuses to run a policy that was trained with different speed or acceleration limits than the measured machine.
- The firmware homes the cart and brakes it near the rail ends. It also stops the cart if commands stop arriving.

<div class="section-header" markdown="1">
**What's next**
</div>

- Build the cart pole, measure it and replace the placeholder dimensions.
- Retrain the policy and redesign the LQR with the measured values.
- Run all three controllers on the real machine, with 10 trials each.

<div class="section-header" markdown="1">
**Progress log**
</div>

<div class="data-table" markdown="1">

| Date | Progress |
|---|---|
| December 5, 2026 | The RL policy swings up, catches and holds the pole. PILCO balances after 7.75 seconds of data. |
| December 4, 2026 | Wrote the Arduino firmware and Raspberry Pi code. |
| November 26, 2026 | Moved to Isaac Lab 3.0 and confirmed the results matched. |
| November 25, 2026 | LQR and RL both balance the simulated cart pole. |

</div>

<div class="section-header" markdown="1">
**Tech details**
</div>

Isaac Sim, Isaac Lab, PyTorch, RSL-RL (PPO), ONNX, Docker, Python, Arduino C++, Raspberry Pi 5

<div class="section-header" data-toc-label="Methods" markdown="1">
**Methods this builds on**
</div>

- [Muratore et al. 2019](https://arxiv.org/abs/1907.04685), randomized training for a real cart pole
- [Åström and Furuta 2000](https://lup.lub.lu.se/record/162902), swing up by energy control
- [PILCO](https://arxiv.org/abs/1502.02860), learning control from very little data
- [dm_control](https://github.com/google-deepmind/dm_control/blob/main/dm_control/suite/cartpole.py), the smoother swing up reward from run 3 onward
