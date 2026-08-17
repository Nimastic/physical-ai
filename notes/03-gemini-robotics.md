# Gemini Robotics 2 — Google DeepMind

Release Notes with Logan Kilpatrick, in the Gemini Robotics lab. Carolina, Stuart, Kanishka, Jie. Headline: the **intelligence layer** to power any robot on a broad range of useful tasks. First-principles, no shortcuts: human-level understanding of the environment, reasoning about task completion, then action with human dexterity.

## What’s in the release

Gemini Robotics 2 = **whole-body intelligence**.

1. **Understand where every part of the robot is in space** and reason about complicated tasks. Real prompt energy: put the robot in a garage, “please clean this garage.” That means: cluster cleaning supplies, reach high, pick things off the floor if they fall, know what “clean a garage” even is. Could not do this before in a way that understood what was going on.
2. **Dexterity** — still a lot of work left. Folding, doors, not dropping things. Morning coffee is a dexterous task. Same model also drives a **Franka Duo** (two Franka arms) packing neatly with grippers — dexterity is not only humanoid hands.
3. **Multi-robot collaboration** — the model knows the task *and* that it can call other robots to parallelize.

Same recipe trained for whole body and high-DoF hands. Nothing special about the hand except more diverse dexterous data.

Demos: pack grapes into a Ziploc and close it; unscrew a spherical bulb on fingertips; reorient tools in a kit with parallel grippers; tie off a trash bag with multifingered hands. They collected teleop for these tasks so the action model learns the control.

## Arc to get here (what they claim they introduced)

- RL in simulation for whole-body control → today’s dancing / acrobatic humanoids.
- LLMs / VLMs for robot planning → robots understand “bring me a cup” instead of XYZ.
- Transformers → data-driven robotics, many tasks from data.
- **VLA** as a foundation-model type: language + vision in, actions out, general control.
- Dexterity demos that used to feel career-impossible (shoelaces, laundry).
- Last year: Gemini Robotics = Gemini’s multimodal world understanding + **actions as a modality**. “Turn this around” / “pick up all the pink things” means something.
- GR2 is a step function on that.

Frontier-lab posture: don’t solve robotics from scratch. Latch onto world understanding already in the big model, then hook up the physical thing. History was data-as-scaling; now it’s bootstrap robotics off frontier intelligence.

## What’s actually hard

Logan’s analog: agents have “book travel,” robots have “fold laundry.” Dancing / backflips exist; laundry in most homes maybe doesn’t.

**Locomotion is nearly solved** (their words). Remaining hard problem is **dexterous manipulation**:

- Contact-rich.
- Hands at 20+ DoF, joints and “muscles” coordinated.
- Way harder than locomotion on mostly-flat ground.
- Unsolved.

Quality gains: **data is a big part**. There is no internet of physical interaction — the sequence “I move, the world moves back.” Data quality matters. How to collect a scaled digital version of physical interaction is open. That’s a primary lever for “physical AGI.”

## Data pyramid

| Layer | What | Why it helps | Why it fails to scale / transfer |
|---|---|---|---|
| Teleop (top) | Human drives robot | Full action labels, on-embodiment | Costly. Human + robot in the loop. |
| Wearables (UMI etc.) | Human wears gripper, no robot in loop | More scalable | Embodiment gap. Human ≠ robot. |
| Egocentric video (base) | People doing things on camera | Widest | Missing force / muscle labels. Embodiment gap. Hardest to use. |

They are climbing the whole pyramid. Not there yet.

Contrast with main Gemini: 1,000 high-quality trajectories can move a digital model a lot because it’s pretrained on the internet. **Physical tokens do not play well with that pretraining.** Tiny vs digital token sets. That’s why a separate Gemini Robotics model exists — hard to upstream physical data without killing other capabilities. Either scale physical data until it plays, or find another way to connect. Unsolved. Why you don’t see frontier chat models directly controlling robots.

What you *do* inherit: language, visual understanding, object generalization (don’t collect every bottle). What you **do not** inherit: **motion, force, interaction.** Those have to be taught.

## Narrow vs general — capability vs deployment

**Capability:** don’t go narrow. A narrow policy is more brittle; change anything and it breaks. Train broad: general-purpose tasks, general-purpose motion, many objects. Diversity helps general intelligence. Narrow training made things worse in their experience.

**Deployment:** industrial / semi-structured first. Safety more under control. Real-world launch experience. Then retail / human-centric, still less vulnerable than a house with kids and pets. Home-first is appealing because it *forces* diversity, but they expect industrial first. Superfans may take robots home early anyway.

90% success / 10% cracked wine glass: open product question.

## Why there is no Waymo-style data flywheel yet (the important paragraph)

Next two years may change this. Talking to partners, two consistent things:

1. Policies show **incredibly cool generalizing capabilities**, but it is **difficult to get them narrowly successful yet broad enough** to handle all the little things that **vary and break over the course of an entire day**. Same shape as autonomy: impressive demo, not ready to pull the safety driver.
2. Distinction from cars: robots *have* teleop. Aloha-style, a person can jump in. As robots get bigger, more capable, more DoF (which you want), **it gets harder for a human to take over**. Bootstrap problem: not good enough to deploy, and no clean analog of “fix it quickly and learn from that moment.” Industry is rushing baseline capability first.

Partners own the hardware (none of the robots in the room were built by DeepMind). Goal: accelerate deployment, learn whether the learning is useful, deploy safely, get information early.

## If dexterity were solved tomorrow

Dexterity is the hardest task problem. Cracking it generally would blow the opportunity open. Second wall after that: **human-centric** — useful to humans, safe around humans, security, privacy. Parallel to dexterity, not the same. Skin / tactile sensing is an unsolved hardware problem; today is mostly vision + hand pose. Digital AGI would accelerate physical AGI on both intelligence and hardware design.

Timeline (Jie): 3 years ago “beyond my lifetime”; 2 years ago “maybe 10 years”; now **5–10 years** for general-purpose robots in daily life. Waymo doesn’t count as that. “Robotics is incredibly hard.”

AGI: this group is biased — you don’t have AGI until physical AGI. Moravec’s paradox: bar exam and OS code, cannot cook eggs. Physical AGI lands **after** digital AGI; digital AGI will speed it up. “Two plus three to get to five.”

## Recursive loops starting

Embodied reasoning model can watch the robot and have opinions (“grab a little higher”). Researchers want interfaces for the high-level model to guide lower-level ones. First times that loop is forming.

## Code vs data-driven

Deterministic code from raw pixels to joint angles is very hard in the real world. In **sim**, privileged info (exact lid-to-finger distance) lets code guide more precisely — useful as a data source or eval. Research loop already uses agents: run experiments, plot diffs, detect wrong direction, change params.

Rule-based robot code has been tried for decades and doesn’t generalize. That’s why the field went data-driven. Eventually auto-research might write the training/optimization code. Not “if-this-then-that” robot programs.

## Access (what you can actually touch)

- **Embodied Reasoning 2.0** — AI Studio, then Gemini Enterprise Agents Platform. API. Spatial + now **video** understanding. Task semantics / progress (“when do I stop pouring,” “is the Ziploc closed”). Safer: content safety + understands likelihood of completing a task + asks on ambiguous instructions + human proximity for collab robots. New open-source safety benchmark: **Asimov Agentic** (semantic physical common sense).
- ER is also used by **non-robotics** customers (video, spatial).
- **Action models** — strongest versions with deep hardware partners. On-device version for trusted testers (waitlist): fine-tune on your tasks/robots. Not a public π₀.₅ equivalent.

Cross-embodiment: GR2 is **not** per-embodiment. Signs of transfer gripper ↔ hands (called out more in GR 1.5). Hands will keep changing; models that work across embodiments matter. ~90% of “organize this” is semantics of where things go; ~10% is exact hand motion. Semantics transfer; gripper vs hand still differs on grasp repertoire.

## What this talk sets for the plan

- You **cannot** run Gemini’s action model. Don’t wait on the waitlist as the project.
- The constraint to steal: **narrowly good and still broad over a full day of variation.** That is the eval problem, not the demo problem.
- Dexterity is the unsolved capability. Your SO-101 / parallel-gripper work is still on the right side of “contact-rich manipulation,” just smaller.
- Industrial-first deployment is their product bet. Your harness can still be built in sim and on a cheap arm.
- ER API is optional later for spatial/progress/video — not Phase 0–3.
