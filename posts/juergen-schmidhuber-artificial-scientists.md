---
date: '2026-12-10'
tags: [AI]
---
# Jürgen Schmidhuber on Artificial Scientists and the Future of AI

Great scientists do more than answer questions - they also find new questions worth asking. In an interview with Leonard Schmedding, Jürgen Schmidhuber argues that this distinction matters for the future of AI. He expects systems that choose their own experiments, learn from the results, and improve the way they learn. [1]

Schmidhuber is a long-time AI researcher at IDSIA. His work includes early research on neural networks, world models, and curiosity-driven learning. He presents a research agenda, not a finished product. Schmidhuber says the principles are partly understood, but today's systems have not mastered the kind of creative discovery he describes. His interview also ranges from robots and agent societies to AI spending and the future of humanity.

## Intelligence Beyond the Screen

Today's AI can excel in games, programming, and parts of mathematics. Yet an electrician can enter an unfamiliar building, inspect wiring, use tools, and adapt to surprises in ways that remain hard for robots. A system can be impressive in one setting without being generally capable in another. Current AI systems are still very brittle: brilliant in some tasks and stupid in others.

Schmidhuber argues that [artificial general intelligence](https://en.wikipedia.org/wiki/Artificial_general_intelligence) must ultimately deal with the physical world. That is his definition, not a universal requirement. A system could be broadly capable at digital tasks without having a body. Still, the gap between a simulated task and a messy physical environment matters when judging claims about general intelligence.

Physical action also matters to his vision of self-improvement. Software can propose a better machine, but building and testing it requires materials, tools, energy, and control over the physical world. Progress in [robotics](https://en.wikipedia.org/wiki/Robotics) does not automatically follow progress in language models.

## Curiosity as Learning Progress

Schmidhuber's idea of artificial curiosity starts with a model that predicts what will happen. An agent acts, observes the result, and updates its model. It receives a reward when its predictions improve. [2]

Imagine a child dropping objects. At first, their motion may be hard to predict. Repeated experiments reveal a pattern: the objects fall and accelerate. Once the child has learned that pattern, the same experiment teaches less. Something else may become more interesting.

This differs from rewarding surprise alone. Random noise is surprising, but it may offer little to learn. Learning progress favors observations that were hard to predict and have become easier to predict. Schmidhuber relates this to compression: a useful rule can describe many observations more compactly than a list of separate measurements. [3]

He extends the idea to science and art. A scientist might seek experiments that reveal a new regularity. A composer might explore variations and find a pattern that feels both new and coherent. This is a proposed account of creativity, not proof that all discovery or artistic value reduces to compression.

Kepler offers an illustration of the idea: an ellipse describes a planet’s observed path more compactly than a table of separate positions. Newton later supplied a broader account of motion and gravity. Such examples make compression intuitive, though they do not prove that compression alone explains scientific insight.

The practical challenge is substantial. A system must choose experiments that are informative, affordable, and safe. It must also distinguish a real discovery from a shortcut in its training environment. A numerical reward for learning progress does not guarantee insight.

## World Models and Experiments

A world model predicts the consequences of actions. An agent can use it to compare possible moves before acting. For example, a robot could estimate whether a grip will hold before lifting an object.

A model need not predict every detail. It might track an object's position and weight while ignoring irrelevant changes in lighting. The hard part is learning which details matter for the task. Schmidhuber connects this approach to his early work and argues that recent research should acknowledge earlier contributions. The history includes many researchers and overlapping ideas, so claims about who invented a field deserve care.

The larger point is the feedback loop: act, observe, update the model, and choose the next experiment. A language model trained on existing text can help with parts of this process. An artificial scientist would also need ways to gather new evidence and test its own ideas against it.

## From Individual Agents to Societies

A [multi-agent system](https://en.wikipedia.org/wiki/Multi-agent_system) divides work among several agents. One might plan an experiment, another write code, and a third check the result. In a 2023 paper, Schmidhuber and colleagues explored groups of language-based agents that communicate to solve tasks. [4]

There is no reason to assume one structure will work best everywhere. A central coordinator can make decisions quickly, but its mistakes affect the whole group. Independent agents can check one another, but coordination takes time and can amplify shared errors. Schmidhuber suggests that a capable system could learn which structure suits a given task. His team explored several arrangements, but he says the results do not establish a general rule for when a hierarchy or a vote works best.

He also discusses markets of agents that buy and sell services. Such a system raises questions about incentives and oversight. A goal like maximizing profit does not specify how to treat workers, customers, competitors, or long-term risks. Even a capable group can pursue a badly chosen objective.

An agent's language should not be confused with evidence of a human-like inner life. If an agent says it is making a sacrifice, that may describe its role in a task. It does not by itself establish that the agent feels loss or has a personal interest in survival.

## The $900 Billion Question

Schmidhuber expects computing to become ten times cheaper every five years. On that assumption, he says the computing capacity bought for $1 trillion today could cost $100 billion in five years. He expects that drop to hurt investors in AI infrastructure and compares the buildout to the 19th-century railway boom. [1]

The arithmetic describes a fall in the replacement cost of comparable computing capacity. It does not establish a $900 billion investment loss. The equipment can earn revenue over those five years, and the original spending also covers costs beyond chips. Residual value, utilization, financing, power costs, and future demand all matter.

The rate of improvement is an assumption, not a physical law. Epoch AI estimates that the performance per dollar of AI chips sold rose about 49% per year from 2023 in its dataset. That is a specific historical measure, not a guarantee about future systems or total data center costs. [5] A useful technology can still produce bad investments, but a crash does not follow from cheaper computing alone.

## Quantum Computing and Simulation

Schmidhuber doubts that large general-purpose [quantum computers](https://en.wikipedia.org/wiki/Quantum_computing) will achieve the speedups many researchers expect. His argument draws on a speculative account of computable universes. He notes that an apparently random sequence can arise from a short deterministic program. He also relates his earlier work on computable universes to Nick Bostrom's simulation argument. [1]

That is an argument about possible foundations of physics, not a demonstration that large quantum computers cannot work. Whether the universe has a deterministic description and whether a classical computer can efficiently simulate quantum systems are different questions.

A sufficiently capable quantum computer could threaten widely used public-key methods such as RSA. It would not break every form of cryptography. NIST has published standards for algorithms intended to resist quantum attacks and recommends that organizations prepare for the transition. [6]

## What Follows?

Schmidhuber expects future AI systems to set their own goals and eventually operate beyond human purposes. He is skeptical that this trends can be stopped, given competition between companies and governments.

He also urges Germany to combine AI research with its strengths in engineering and manufacturing. His concern is that slow investment and decision-making could leave the country behind competitors. The interview does not establish the precise national research shares or school statistics he cites, so those figures need independent evidence.

For businesses, the practical lesson is to test where AI can help with a measurable task, retain human review where errors matter, and track the cost of operating the system. Experiments with agent teams should include clear permissions and ways to inspect their actions.

His most testable near-term idea is narrower: give an AI system a way to choose informative experiments, learn from their results, and improve its next choice. The result should be judged by what it discovers, how reliably others can reproduce it and how much human guidance it needs.

## References

1. [Everlast AI: Jürgen Schmidhuber on AGI, world models, and quantum computers](https://everlastai.substack.com/p/vater-der-ki-prof-dr-jurgen-schmidhuber)
2. [Schmidhuber: Artificial Curiosity Since 1990](https://people.idsia.ch/~juergen/artificial-curiosity-since-1990-28dec2022.html)
3. [Schmidhuber: Simple Algorithmic Principles of Discovery and Creativity](https://arxiv.org/abs/0709.0674)
4. [Mindstorms in Natural Language-Based Societies of Mind](https://arxiv.org/abs/2305.17066)
5. [Epoch AI: AI chip performance per dollar](https://epoch.ai/data-insights/chip-performance-per-dollar)
6. [NIST: What Is Post-Quantum Cryptography?](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)
