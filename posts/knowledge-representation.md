# Knowledge Representation

There are many ways to represent knowledge, the most obvious one is language (symbolic) of course. But there are other ways like in parameters of neural nets (weight matrices) or knowledge graphs that encode complex relations as a DAG. Since I first learned about neural nets (2016), I was fascinated that the knowledge to classify an image is hidden in these mysterious weight matrices (structured bags of numbers) - since then we learned a lot more about them.

Properties of useful knowledge representation:
- solves a problem
- understandable / interpretable
- robust: immune to adversarial examples and compact (atomic does not smear into other knowledge)
- editable
- extensible: no catastrophic forgetting
- generalizable / disentangled: not brittle / fractured
- sparse? efficient (low storage)

Candidates:
- regularized dense weight matrices
- sparse distributed representations (sparse, efficient, understandable, robust?)
- vector binding (associate)

## Goal
Develop robust, interpretable, editable and extendable knowledge file format for neural nets (LLMs in particular), so we can exchange and improve a global DB of knowledge chunks.

This also unlocks continuous learning: turning new learnings from experience into new useful knowledge chunks.

## Optimal Knowledge Representations
perfect factorized image embedding: one vector for object positions and one for content of objects

factored representations: measure position vs content by using geometric tranformations (change only position) vs content swaps (change only content)

general principle: represent atomic semantic units (complex input should result in complex representation)

## Neural Net Knowledge

In standard NNs knowledge lives in the nets parameters aka weights (dense matrices + bias vectors). Normal dense weight matrices (optimized by gradient descent) are susceptible to adversarial examples (in classifiers) and hallucinations (in generators). The reason is their inherent geometry: deep chains of weight matrices with non-linearities resulting in complex compositions of many small hyper-plane decision boundaries aka high-dimensional mosaics (in abstract sense: spaghetti code).

>a neural network is just a very intricate arrangement of (nested) if-then-else statements. It is just an effect of the hardware lottery [1], that we've found a very efficient way of encoding and running those if-then-else statements as large matrices and activation functions because GPUs, designed primarily for spitting out pixels on the screen very fast, had (most of) the necessary ingredients in place.

>The irreplaceable part, as far as I can tell, is not the neural-network as a structure for the model but optimization algorithms and objective (loss) functions as a way to find these heuristics / model parameters.
>
from [HN comment](https://news.ycombinator.com/item?id=51115880)



Relevant refs:

- https://blog.janestreet.com/visualizing-piecewise-linear-neural-networks/
- https://leonardbereska.github.io/blog/2025/superposition/
-  https://trinkle23897.github.io/beating-neural-nets/

Problems of normal NNs (including LLMs) weights:
- Fractured representations in gradient descent optimized neural networks
- Brittleness: subtle adversarial (image) manipulations lead to wrong predictions (animals do not need many examples to identify objects reliably -> hinting at architectural limits)
- Lack of confidence / familiarity score (how much is the input in vs out of training distribution)

**Entangled Representation Hypothesis**: Gradient descent optimised deep neural networks tend to develop redundant and fractured features instead of unified, modular representations that can be reused and controlled separately - explaining their brittleness (like adversarial examples and hallucinations).

- [The Fractured Entangled Representation Hypothesis](https://arxiv.org/abs/2505.11581) argues for fractured, redundant and entangled internal representations, but its direct evidence comes from a minimal single-image-generation setup comparing SGD-trained networks with evolved ones, so it should be treated as a speculative hypothesis rather than a general result for all deep networks.
- [Beta-VAE](/posts/vae#beta-vae) is one route toward disentangled representations, but unsupervised disentanglement is not guaranteed: Locatello et al. show it is impossible without inductive biases on both model and data ([Challenging Common Assumptions in Unsupervised Disentanglement](https://proceedings.mlr.press/v97/locatello19a.html)).

### Unified Factored Organizers (UFOs)
[UFO](https://arxiv.org/abs/2611.11862v1) is a regularization technique by Stanley et al, that encourages unified factored knowledge representations in neural nets instead of fractured entangled ones.

The primary network is trained with gradient descent both to achieve low loss on its task objective and to make its internal representations compressible by the UFO network. The UFO itself is trained with the intent to model and amplify regular representations from the primary network. UFO could be implemented with many different architectures, f.e. a non-linear autoencoder.

The main idea of UFO regularization is to encourage a primary network fθ to fit its training data while making its internal knowledge representations (either weights or activations) compressible by a UFO autoencoder gϕ. At each training step t, fθ ’s representations are extracted and reconstructed by gϕ.

UFO regularization leads to better knowledge representations and accelerates grokking (generalization) in neural network training (including transfomers).

Question: can we make UFO much cheaper by measuring UFO regularized networks representations for statistical regularities that can serve as a cheaper proxy to enforce UFO like representations? (replacing the expensive auto-encoder) Or can we train one universal, fast UFO knowledge auto-encoder so the UFO AE only has to be run in inference mode and not be trained (to also speed things up)?

### More

How can we quantify how good the learned knowledge geometry of the weight matrices is?

The Fisher Information Matrix measures how sensitive the model's probability predictions are to changes in its parameters. This can be used to heavily prune / compress large NNs ([Towards Extreme Pruning of LLMs with Plug-and-Play Mixed Sparsity](https://arxiv.org/abs/2503.11164)). [Compressible Representations: Functional Spines in Deep Neural Networks](https://arxiv.org/abs/2611.31817)

Cheap weight regularization scheme: [How to create beautiful internal representations (and grok 6× faster)](https://the-puzzler.github.io/blog/beautiful-on-the-inside/)

Another weight regeularizer by me: [DREGA](https://seanpedersen.github.io/drega-knowledge-representation/)

Plato's key (transfer knowledge between neural nets): [Good X thread](https://x.com/iamtrask/status/2127584792849830069)

### LLM Knowledge

- [Transformers learn factored representations](https://arxiv.org/abs/2602.02385): challenges the idea that gradient descent generally produces poor or unstructured representations, but it does not directly challenge the narrower hypothesis that gradient descent tends to produce fractured, redundant and entangled representations.
- [A Language Model Architecture Whose Initial Weights an LLM Can Write as Code](https://weights-as-code.pages.dev/): Externalized editable knowledge for LLMs.
- [Information Geometry prior speeds up training](https://arxiv.org/abs/2611.38504)

Current LLMs store massive amounts of text in their weights which contains both factual and liquid (structural / programmatic / planning / reasoning) knowledge. A better architecture would store facts as editable textual facts and focus the LLM weights only on liquid / meta knowledge (how to interrelate knowledge).

Weight-Space-Programming (WSP) is a promising newly discovered capability of big LLMs that can directly edit weights of other LLMs to edit facts / add new skills, this is useful but does not solve the knowledge representation problems of current LLMs (fractured entangled mess). Allow current WSP techniques already to make localized edits that do not degrade (alter) other unrelated knowledge parts in an LLM?

How can we estimate the knowledge representation impact of a WSP edit, without requiring exhaustive evaluation over all possible inputs or complete access to the model's training data?

A better neural knowledge representation should enable reliable WSP edits: localized altered / new capabiity without side-effects (unintended behavior changes).

Refs:
- [WeightBench: Evaluating Language Models as Weight-Space Programmers](https://arxiv.org/abs/2611.18553)
- [Extract (prune) small specialist from big LLM](https://github.com/ParkingSoman/Cale_Experimentation) 

## My Research Questions

- How do we measure the quality of knowledge representation?
- How can we solve adversarial examples for vision problems (CIFAR-10 etc.)? Critical for phyiscal AI (robots). 
- Can we learn reusable knowledge representations so individual knowledge chunks can be exchanged, edited and composed without retraining the entire model or degrading parts of it?
- Check if [improved knowledge representations](https://the-puzzler.github.io/blog/beautiful-on-the-inside/) in LLMs fix subliminal learning
- Can we use platos key (one learned matrix transform) to cheaply upgrade embeddings to a new model (without degrading retrieval performance for the transformed vectors with the new model)?

Ideas:

- to solve vision perception (real rgb images) adv ex free we need 3D info (depth and video) to create a 3D prototype of the class and not just a compositional surface stats flat feature set classifier (inspired by SDR HTM theory)

## References
- https://seanpedersen.github.io/posts/structure-of-neural-latent-space/
- https://seanpedersen.github.io/drega-knowledge-representation/
- https://blog.jxmo.io/p/there-is-only-one-model
- [Harnessing the Universal Geometry of Embeddings](https://arxiv.org/abs/2505.12540)
- [Revisiting the Platonic Representation Hypothesis: An Aristotelian View](https://arxiv.org/abs/2602.14486) -> disproves (limits): [The Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987)
- https://phillipi.github.io/prh/
- [Are UFOs Real? Introducing Unified Factored Organizers](https://arxiv.org/abs/2611.11862v1)
- https://the-puzzler.github.io/blog/beautiful-on-the-inside/
- [A Geometric Modeling of Occam's Razor in Deep Learning](https://arxiv.org/abs/1905.11027): Large parameter space of Neural Networks seem to defy Occam's razor but almost degenerate Fisher information explains their low complexity
- [The Many Faces of Information Geometry](https://www.ams.org/journals/notices/202201/rnoti-p36.pdf)

#AI #ML
