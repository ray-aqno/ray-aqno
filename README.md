<img align="left" width="340" src="./ascii.svg" alt="ASCII portrait of Rayyan"/>

### Hey, I'm Rayyan, and I build tools that help people build.

My foundation is agentic systems: AI that gets real work done, not just answers. I'm drawn
to the parts most people skip, and I'd rather build something people trust than something
that only demos well. That's what I did at NaviStone, a Series B startup, as an AI Engineering Intern.

I also like the human side of building: running programs for founders, competing in sales,
and getting a student car to race day.

<br clear="left"/>

### Outside the code

- **Exec Board, SEED**: Marquette's startup incubator.
- **Exec Board, StartGate**: a Milwaukee tech hub.
- **Venture Studio**: built a studio that helped 11 high schoolers launch their own startups.
- **Music production lab**: created a $30,000 lab that let 50+ students create and develop in
  computer music. It was also my first attempt at an agentic system: a Duolingo for music
  producers.
- **Competitive sales**: member of Marquette's competitive sales team.
- **Marquette Eagle Racing**: electromechanical engineer.
- **ML research**: Computational Combustion Lab, Marquette University (details below).

### Research

**ML Researcher · Computational Combustion Lab, Marquette University** (Sep 2026 – present, in progress)

I'm segmenting primary particles in soot TEM (transmission electron microscope) images to support
combustion emissions research, advised by Dr. Somesh Roy. The baseline is the lab's existing
Mask R-CNN segmentation pipeline.

- Migrating the training pipeline from TensorFlow to PyTorch so it runs on an NVIDIA RTX 5070
  (CUDA 13)
- Upgrading the synthetic image generation pipeline that produces the model's training data,
  adding more realistic variation in particle and aggregate shapes
- Red-teamed the lab's image analysis pipeline with OpenCV; the findings confirmed the PyTorch
  migration was needed
- Next: comparing Vision Transformer (ViT) and Mask R-CNN models for this segmentation task

Stack: Python, PyTorch, TensorFlow, OpenCV, CUDA

### What I'm building now (agents)

- 🏭 **[Anville](https://github.com/ray-aqno/Anville)**: an agent that closes the loop between
  engineers and the shop floor. It reviews CAD parts for manufacturability, computes setups and
  tool reach from the real geometry instead of letting a model guess, and proposes fixes on a
  branch. Built at Meta's 2026 Global AI Developer Hackathon.
- 🧪 **[Farabi](https://github.com/ray-aqno/farabi)**: a micro-lab for local frontier
  intelligence. It modifies an open-weights model at the component level and tunes it to act
  as an agent, measuring every claimed win against a baseline on one consumer GPU (RTX 5070,
  8 GB).
- 🏛️ **[Toto-Wolff](https://github.com/ray-aqno/Toto-Wolff)**: persistent governance for
  Claude Code. A council of scouts, analysts, and a chairman reviews each architectural
  decision and writes it to a durable record, so later sessions inherit the ruling instead
  of arguing it again.

Interested in working together? --> rayyan.aquino@marquette.edu
