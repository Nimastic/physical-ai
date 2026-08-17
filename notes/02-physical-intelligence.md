# Physical Intelligence

Speaker founded PI two years ago. Goal: any robot, any task, in the real world. Last year’s talk: laundry, rooms the robot had never been in. This year: greasy pan, carrot peel, grilled cheese, zucchini — then he refuses to make it a highlight reel. The actual talk is **how you make general-purpose robots useful**.

Two halves: (1) useful in the real world = long-term autonomy / reliability, (2) a single general-purpose model.

## Why robotics is not ChatGPT

Timeline of ML in production: recs/ads → deep learning on the same → ChatGPT (generalist, million users in five days) → coding agents.

Takeaways:

- Generalist models are increasingly what gets used.
- Nuance: in all of those apps, **the customer still decides**. A mistake is recoverable. Pressure to be perfect is low.

Physical AI is different. The system **directly acts** in the world. Useful when fully autonomous. Requires **far fewer mistakes** than anything deployed so far.

Hope: Waymo at 250k weekly autonomous rides — ML can be trustworthy in the physical world. Translation: robots need long-term autonomy, not a human clicking on a recommendation.

## Grounding example — espresso

To be useful, make espresso **reliably** so you don’t babysit. Hard on its own: portafilter needs precise forceful insertion, cups with liquid, **timing** (unusual for ML). Target: **>90% reliability**.

Usual loop: collect, train, eval. Rarely works first try. Then humans iterate: more data, better labels, edge cases, rebalance. People get tired. Hard to reach very high reliability by hand.

Better: the system itself seeks where it needs more data/supervision, for many more iterations because it’s automatic. Looks like RL: attempt, fail, improve.

## Why LLM RL recipes don’t port cleanly

PPO / GRPO scaled because each attempt is a forward pass in a data center. Millions to tens of millions of attempts.

Naive translation: 1M trajectories of a 1-minute task ≈ **700 robot days**. Hardware, not just compute.

Two inefficiencies to kill:

### 1. Dead-end trajectories

Example: box construction. Robot grabs two flush boxes, then wastes the episode trying to fold both. Useless data, expensive wall-clock.

Fix: **human intervenes** — show the recovery (separate the boxes), or terminate early. Keep robot time on useful experience.

### 2. Many attempts per prompt

PPO/GRPO roll out 10–50 times per prompt to estimate good vs bad. Amortize instead: train a **general-purpose value function** on lots of robot video (time-to-success). Same value head recognizes “unfolding the shirt is negative progress” and “this fridge retrieve is going well.” Cuts attempts needed.

## The improvement algorithm

1. Foundation model on diverse data.
2. Collect experience; human intervenes on dead-ends.
3. Train general value function.
4. Improve the policy from autonomous experience.

They only ran a few iterations. More iterations → more reliability. Still makes mistakes, still slower than people. Lots of headroom.

## Results they actually measured

**Latte / espresso (collab):** robot makes espresso, human steams milk. Direct joint control from camera images. Hardest bit: transferring a very full latte without spilling. Ran **13 hours straight** — not “good once,” but “useful for long stretches.” **>90% success** on espresso.

**Dandelion Chocolate:** their real workflow — construct boxes, label, stack. RL’d to higher reliability.

**Fold and close:** not one task in one room — unseen clothing in an unseen home, autonomous for an extended period.

**Metric they care about: throughput** = success rate coupled with speed (boxes per hour). Pre-train → SFT-like → RL post-train: drastic throughput increase. **~2× from the RL stage alone.**

Takeaway he wants: scalable recipe for high reliability on complex manipulation, long-term autonomy on workflows people actually do.

## Memory

Most SOTA robot foundation models have **no memory / no context**. Current sensors → actions. Fine for short motor skills and repetitive tasks. The espresso videos had no context.

Long tasks with sequenced steps need memory to track progress. Naive video context is brutal:

- 10 seconds @ 50 Hz, 4 cameras, ~256 tokens/image → **~500k tokens**. Unusable in real time.
- Subsample to 1 fps → still **~10k tokens** for 10 seconds of memory.

Their fix: **memory at multiple timescales**.

- Short-term: ~10 seconds of video, computed much more efficiently than naively stuffing frames in.
- Longer (minutes to hours): don’t need the video. **Text summaries** of the last 10–15 minutes.

Result: **10–15 minute non-repetitive kitchen clean** — sponge the counter, dry with paper towel, throw it away, mustard in the fridge, dishes in the cabinet, wash dirty dishes. Not looping espresso.

## Generalist model (π₀.₇)

Places robotics on the generalist-AI timeline:

| Era | Digital AI | Robotics until recently |
|---|---|---|
| 2012 | Train-from-scratch beats specialists (ImageNet) | Bespoke dataset, train from scratch (still common in 2023) |
| ~2014 | Pre-train then fine-tune (ImageNet/BERT) | Where PI thinks the field was “until recently” |
| GPT-2 onward | Generalists out of the box | Goal |
| 2021 DALL·E | Compositional generalization | Goal |

Two goals: **out of the box** (stop fine-tuning a specialist per task) and **compositional generalization** (combine concepts you didn’t see paired; data doesn’t need every combination).

Recipe: large diverse data + enough capacity. Data mix: diverse robot demos (including low quality), policy rollouts / RL experience, human video, web. Capacity trick that actually unlocked heterogeneous data: **prompt with all the context needed to predict actions**.

Inputs:

- memory
- instruction
- **subtask instruction** (what to do next, immediately)
- **metadata** (data quality, episode length, etc.)
- optional **sub-goal image** (“a few seconds from now, look like this”)

At deploy: a high-level policy predicts subtasks; a world model generates sub-goal images.

### Out-of-the-box vs specialists

One π₀.₇ model: fold a collared shirt, insert-and-drill a screw into a robot arm, replace a trash bag. **Matches or outperforms** the fine-tuned π₀.₆ specialists (including RL-post-trained espresso/boxes) on throughput and success. Also holds vs SFT specialists. Videos shown are **no post-training**.

### Compositional generalization tests

1. **Rare appliance:** open air fryer, put sweet potato in, close. They thought there were zero air-fryer episodes; dataset was so diverse it had **three**. Expect it would still work without those. Then a high-level policy runs it fully autonomously.
2. **Task × embodiment:** fold clothes on a large industrial bimanual that **never saw folding data**. Folding data existed on a different platform (different size, link lengths, joint config). First time they saw it they were “floored.” Slow (1×), a few attempts, but it gets there. Sub-goal images visible in the overlay.
3. Quant: later models approach **human teleop** performance on that unseen folding platform.

### Ablations (the important experiment)

- Remove the **most diverse** data → held-out task performance collapses.
- Remove a **random 20%** that is less diverse → only a little drop. Diversity matters more than volume.
- **Metadata prompting:** without it, adding the last 20% (low-quality data) **hurts**. With it, adding that same low-quality data **helps**. Prompting is how you get juice out of heterogeneous / bad data.

Takeaway: one model matching specialists, DALL·E-like composition (skills × appliances, skills × new robots), all evaluated out of the box.

## Deployment, not just research

YC companies Ultra and Weave post-trained PI models for laundry folding and warehouse packaging. Same family adapts across embodiments: bimanual, drones, surgical robots, tractors.

Hiring, shamelessly.

## Q&A — the parts that set the plan

**ChatGPT moment for robotics?** Distribution will be slower — you need a physical robot. Waymo-like rollout, not a million users in five days. Capabilities of ChatGPT-for-robots: next few years, on the horizon. Won’t look like the same moment.

**When should a small team switch from bespoke to a generalist?**  
**Don’t switch. Start there.** Starting with a generalist and fine-tuning right off the bat can be really effective. π₀ and π₀.₅ are open source; people have gotten a lot of use out of them. Partners (tractor, Ultra, Weave) take the newest models and squeeze more out. **Only skip if you are severely constrained** — example: surgical robot in a basement OR, no internet, bad GPU. Even then you can do local inference on a workstation. Recommendation, stated: take **π₀.₅ or your favourite model and fine-tune it**.

**PhD vs industry?** He wasn’t planning a PhD (parents in industry; dad wouldn’t hire PhDs — different field, civil). PhD is how you learn to handle uncertainty and pick problems with no known time-to-result. Useful at the frontier because nobody knows the best path. Industry has the full stack: robot software that has to run reliably, hardware, ML/data infra. You don’t need a PhD for a lot of that engineering. Personal decision. Retrospectively he’d still want the PhD for uncertainty + frontier, but both paths are real.

**Robotics equivalent of internet-scale data?** Train should match test. Equivalent is **robots operating in real-world circumstances** — teleop to start, then lots of autonomous attempts (like LLMs now generating their own data). Human video, YouTube, captioned images are useful (kitchens have fridges to the right of sinks) but **no substitute for robot experience**. Watching Federer does not make you Federer.

**Open source like LLMs?** Embodied data + hardware cost could concentrate the best models. Also: large datasets and powerful models have already been opened (π₀ / π₀.₅). Hard to say. Optimistic there will be a strong open-source community because even closed labs open things to build ecosystem (Gemma, GPT open weights). May not play out identically to LLMs.

**Output space?** All models shown output **target joint positions**. PD controller tracks them. Also trained to predict gripper 3D targets (IK back to joints). Could go to torques/voltages (stiffness control) — pros/cons. Joints and gripper-space both work. **Not the bottleneck.** Focus on bottlenecks.

**Imagination?** π₀.₇ can imagine a future image and try to reach it. Quantitative bump (shirt folding). Model without it was still so good they almost didn’t lead the story with imagination. Empirically helps, maybe less than you’d expect. Predicting the future is a relevant objective vs predicting future actions. Hard to say if it becomes load-bearing.

**Speed?** Excited about it. RL already improved speed. Separate “RL token” release: faster than human teleop. Bottleneck: people teleop slowly. Either make the data faster or be faster than the data. They have evidence of the latter. More coming.

**Most surprising recent behavior?** Not a task — **left/right equivariance**. Pin-wheel assembly: all data was pin in right hand, paper in left. Robot erred, sides swapped, then inserted the pin with the **left** gripper. Never in post-training, never in pre-training. Emergent transfer across hands. What he wants next is not a task list — **reliability over long periods**, next capabilities. Knives / vegetable slicing recently, once they could do it safely.

**How to break in from software engineering?** Lots of SWE in robotics; you can join as an engineer. Path he has actually seen: **Jenny** — algorithmic trading, then Harvey (legal), got excited about robots, **bought a cheap robot**, played with it in her bedroom, **fine-tuned an open-source model**, shared what she’d done, **cold-emailed him**, now works at PI. Advice: get your feet wet, try stuff, learn from it, share that experience. Open source makes that possible.

## What this talk sets for the plan

- **Run π₀.₅. Fine-tune it. Do not wait for a bespoke specialist.**
- **The metric is long-horizon reliability / throughput, not a single success.**
- **The career move is Jenny’s path**, and the profile is close: trading → legal-adjacent → cheap arm → open model → write it up.
- Memory, π₀.₇, imagination, RL-from-intervention are lab-scale. Steal the *evaluation standard*, not the closed stack.
