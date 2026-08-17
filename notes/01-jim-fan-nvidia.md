# Jim Fan — NVIDIA Robotics / GEAR

Talk: “Robotics, the endgame.” NVIDIA embodied autonomous research. Framing: copy the LLM playbook, give it a new name.

## The Great Parallel

LLM path he maps onto robotics:

1. Pre-train by simulating the next thing (GPT: next token / grammar of thought).
2. Align that simulation onto useful work (InstructGPT / SFT).
3. RL to surpass imitation (o1-style reasoning).
4. Auto-research accelerating the loop.

Robotics version:

1. Simulate **next physical world state**, not next string.
2. **Action fine-tune** onto the thin slice of that simulation that matters for real robots.
3. RL carries the last mile.

“If you can’t beat them, join them.” Model strategy + data strategy. That’s the whole talk.

## Model strategy — VLAs vs world-action models

Last three years dominated by **VLAs** (vision-language-action). π and Groot sit here: assume VLM pre-training is done, bolt an action head on.

Fan’s critique: they are really **LVAs**. Most parameters are language. Language is first-class, then vision, then action. By design they encode **knowledge and nouns**, not **physics and verbs**. “Head heavy in the wrong places.”

Example from the original VLA paper: “move the coke can to a picture of Taylor Swift.” It generalizes. That is not the pre-training ability he wants.

Second pre-training paradigm: **video models**. They look like slop until you notice they are learning to simulate next world state. V3 picks up gravity, buoyancy, lighting, reflection, refraction with none of it coded — physics emerges from next-pixel prediction at scale. Visual planning emerges (mazes solved by rolling simulation forward in pixel space). He calls the failure modes “physics slop” (geometry optional if you’re not looking).

### DreamZero — world-action model (WAM)

Make world models useful by action fine-tuning: collapse the superposition of possible futures onto the slice that matters for robots.

- Dreams a couple of seconds ahead, then acts.
- Motor actions are high-dimensional continuous signals — “looks just like pixels.”
- **Jointly decodes next world states and next actions.**
- Zero-shot on tasks/verbs never seen in training.
- You can visualize what it’s dreaming: if video prediction works, action works; if video hallucinates, action fails.
- Vision and action are now first-class citizens.
- Open-vocabulary prompting: type random things, it tries to get the *shape of the motion* right (GPT-2 energy, not 100% robust).

Punchline he wants remembered: “Rest in peace VLAs. Long live world action models.”

**For this plan:** that is a pre-training thesis, not a runtime. Do not skip π₀.₅ because of this slide.

## Data strategy

### Teleop is the bottleneck

Golden era: VR, low-latency streaming, complex rigs. Upper bound **24 hours per robot per day**. Realistically **~3 hours**, and only when the robot cooperates. Physical limit: robot has to be in the loop.

### Wearables — take the robot out of data collection

- **UMI** (Universal Manipulation Interface): wear the robot actuator on your own hand. Collect as a human. “Perhaps one of the greatest papers ever written in robotics data.” Spawned Generalist (wearable gripper) and Sunday (three-finger data gloves).
- **DexUMI**: NVIDIA exoskeleton with 1:1 mapping to five-finger dexterous hands. Human collects directly (fast). Teleop is slow, low success, skilled PhD still struggles. Policy trained on **zero teleop data** still rolls out autonomously.

Breaks the 24h/robot/day curse. Robots no longer needed in the loop for collection.

Still not FSD: wearables are cumbersome, intrusive. Driving a Tesla/Waymo, you contribute to a physical data flywheel without noticing. Need collection to fade into the background.

### EgoScale — egocentric video as the diet

All-in on human egocentric video with hand tracking and dense language.

- **99.9%** of training from human egocentric video.
- End-to-end: camera pixels → **22-DoF** dexterous hands.
- Pre-train: **21k hours** in-the-wild egocentric, **zero robot data**. Predict hand joints and wrist poses.
- Action fine-tune: **50 hours** high-precision mocap data gloves + **4 hours** teleop (<0.1% of mix).
- Generalizes to dexterous tasks (card sorting, syringe / liquid transfer). One-shot at test time for different shirt-folding strategies.
- **Neuroscaling law for dexterity:** clean log-linear relationship between pre-training hours and optimal validation loss. Six years after the language scaling law.

### The chart

X = alignment to robot hardware. Y = scalability.

| Source | Scalability | Alignment |
|---|---|---|
| Teleop | Worst | Highest |
| Data wearables | Hundreds of thousands of hours | Medium |
| Egocentric video | 10M hours in a year if the flywheel spins | Lowest / hardest to use |

Everything left of a line he draws is “sensorized human data.” Predictions:

1. Next 1–2 years: teleop drops toward negligible.
2. Ensemble of data wearables, custom per hardware.
3. Main diet: egocentric video.

“Rest in peace teleop. Long live sensorized human data.”

### Outer ring — environments / RL

Frontier LLM labs buy millions of coding environments for RL. Robotics needs the same: scale environments.

RL on the real robot can push tasks toward ~100% (GPU assembly for hours). Cannot get to 1M environments that way — that would be 1M robots.

**Real-to-sim-to-real:** iPhone photo → 3D scan → objects extracted → resynthesized in a classical physics sim, interactive → augment infinitely as “digital cousins.” iPhone as pocket world scanner.

**DreamDojo:** video world model as a neural simulator. Continuous actions in, next RGB + sensor states out, real time. No physics equation, no graphics engine. Learns robot mechanics from data. Not a single pixel is real.

Post-training picture: a few real robot stations + graphics cores running world scans + heavy inference running world models.

Equation: **compute = environment = data.**

## Endgame achievements (his tech tree)

1. **Physical Turing test** — across a wide range of activities you cannot tell human vs robot. Unit energy in, unit labor out. He guesses 2–3 years.
2. **Physical API** — a fleet configured like software, orchestrated by some future Opus. Enables “lithos factories” (printers of atoms: markdown design in, assembled product out) and wet labs.
3. **Physical auto-research** — robots design, improve, and build the next iteration of themselves.

AlexNet 2012 → AI Ascent 2026 was 14 years. Add another 14: **2040** as the end of the tree, 95% confidence, exponential not linear. “If you believe in robotics, robotics will believe in you.”

## What this talk is *not*

- Not a recommendation to train a world model from scratch.
- Not a reason to wait for WAMs before touching a robot.
- Not an open checkpoint you can run this week.

It is the research direction of a well-resourced lab. The open thing you can run is still π₀.₅ (see PI notes).
