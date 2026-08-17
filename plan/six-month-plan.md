# Six-month plan

Sim first. One hour a day. Entire explore slot for two quarters.

## What to run

**π₀.₅** via [openpi](https://github.com/Physical-Intelligence/openpi).

Physical Intelligence said it directly: a small team should start with a generalist policy and fine-tune it immediately. π₀ and π₀.₅ are open source. People already get a lot of use out of them. The only named exception is a severely constrained environment with a bad GPU — and even then, local inference on a workstation still works.

Fan’s “rest in peace VLAs, long live world action models” is a claim about where pre-training is heading, not a reason to skip the thing you can actually run today.

## Stack

| Layer | Tool | Why |
|---|---|---|
| Policy | π₀.₅ / openpi | Open generalist. Fine-tune immediately. |
| Sim | MuJoCo, then robosuite | Physics, then standardized tasks (Lift). |
| Data plumbing | LeRobot | Dataset conventions. SO-101 later. |
| Hardware (gated) | SO-101 | After salary. Native LeRobot support. |

## Constraint

~7 hours a week. Phase 3 alone is two to three months. Deep C++ interview prep, the quant lateral, the blog as a separate project — dormant. If this runs next to three other things, it dies at week 4.

Honest failure mode: Phase 0 and 1 are fun. Phase 2 is CUDA, checkpoint formats, dependency hell. Treat that wall as scheduled, not as evidence.

---

## Sequential flow

### Phase 0 — See physics move (week 1)

`pip install mujoco gymnasium`. Native MuJoCo viewer — not Matplotlib, not a notebook. Load a Menagerie Franka Panda. Drive it with random actions.

**Learn:** the sim loop exists.  
**Done when:** a window with a robot flailing. One evening. Start tonight.

### Phase 1 — Standardized tasks (weeks 2–3)

Install robosuite. Run Lift with the Panda. Then write a **scripted policy** yourself: hover, descend, close gripper, lift. No learning.

**Learn:** observation space, action space, controller — before a net hides them.  
**Done when:** the cube lifts because you told it to.

Most people skip the scripted policy and then cannot debug Phase 2.

### Phase 2 — Run a real policy (weeks 3–6)

Clone openpi. Get a π₀.₅ checkpoint loading and executing. Use LeRobot for dataset/plumbing conventions. While it runs, read the forward pass end to end and write down where time actually goes: vision encoder, action head, pixels → joint targets.

**Learn:** what a VLA does at inference.  
**Done when:** π₀.₅ moves a robot in sim.

This is the wall. Budget misery.

### Phase 3 — The harness (weeks 6–16)

The artifact. Wrap what you built into numbers people can trust:

1. Deterministic seeds and reset states — runs reproduce.
2. Parallel rollouts — N=500 is an evening, not a weekend.
3. Stage timing with p50/p99 — not means. Means hide the tail.
4. Structured failure logging — *how* it failed, not that it did.
5. Long-horizon runs — throughput and success rate over hours, not single-shot.

Then publish the numbers with the full methodology.

**Learn:** honest evaluation. Matching-engine skill applied to robots.  
**Done when:** a public write-up with methodology, not a demo GIF.

This is the systems wedge. Physical Intelligence ran espresso 13 hours and measured throughput (success × speed), hitting >90%. Gemini Robotics named the harder constraint: policies generalize, but it is hard to get them narrowly successful *and* still broad enough for everything that varies and breaks over a full day. Not “make inference faster.” Make evaluation reproducible, parallel, and honest about tails.

### Phase 4 — Hardware (once salary lands, ~months 4–6)

SO-101. Collect a small demo set. Fine-tune π₀.₅. Run the harness on the real arm. Write it up.

That is the Jenny path (see PI notes): algo trading → legal tech → cheap robot → bedroom fine-tune → share it → cold email. Walked with your tooling attached.

Hardware money you do not have yet. Sim first.

---

## Running throughout

**Publish the build log.** One short post per meaningful break. “Getting π₀.₅ running: what actually went wrong.” Twenty minutes a week. Cheapest luck-surface-area move.

**Outreach — gated on Phase 2.** Do not email until something has run. Then: first authors and junior researchers, not Fan or lab leads. One specific question answerable in a minute. Local surface: A\*STAR, NUS MAGIC, HCRL. After Phase 3 the email is “I built this, here are the numbers.”

---

## What not to do

- Reproduce DreamZero / world-action models.
- Treat VLA papers as a reading program instead of running π₀.₅.
- Optimize inference speed as the project.
- Email lab leads with no artifact.
- Run this next to three other explore projects.

Start tonight with the install. Everything else is downstream of a window with a robot in it.

## Notes these talks produced

- [Jim Fan / NVIDIA](../notes/01-jim-fan-nvidia.md)
- [Physical Intelligence](../notes/02-physical-intelligence.md)
- [Gemini Robotics 2](../notes/03-gemini-robotics.md)
