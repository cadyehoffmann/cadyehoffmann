# Hi, I'm Cady Hoffmann

Incoming **Machine Learning Engineer Co-op at MORSE Corp** and MS Computer Science candidate at **Northeastern University**, expected December 2027, specializing in Deep Learning, Machine Learning, and Computer Vision.

Interested in developing and understanding intelligent systems through applied research, experimental evaluation, and interpretable visualizations.

---

## Featured Projects

### 1. [World Models: Learning and Acting in Latent Space](https://cadyehoffmann.github.io/world-models/)

**<ins>Technologies:</ins>** Python · PyTorch · JavaScript · Gymnasium

**<ins>Concepts:</ins>** World Models · Generative Modeling · Representation Learning · Reinforcement Learning · Evolutionary Optimization (CMA-ES)

A reproduction and extension of the World Models architecture, investigating how agents can learn compressed representations of their environments, predict future states, and develop control policies entirely within learned simulations.

- Implemented a modular architecture consisting of a **Variational Autoencoder (VAE), Mixture Density Network Recurrent Neural Network (MDN-RNN), and controller optimized using CMA-ES**.
- Constructed a training dataset of 10,000 CarRacing episodes using diverse driving policies and evaluated latent-space prediction across multiple temporal horizons.
- Extended the original architecture with a learned reward model, enabling controller optimization entirely within the learned dream environment.
- **Key result:** Reality-trained and dream-trained controllers achieved average rewards of **787.27 and 687.83**, respectively, across 100 previously unseen racetracks, demonstrating policy transfer from a learned world model to the original environment.
- Developed an interactive browser-based simulation supporting manual driving, autonomous controllers, side-by-side reality and dream comparisons, and adjustable sampling temperature.

→ [Read Technical Blog](https://cadyehoffmann.github.io/world-models/) · [Explore Interactive Simulation](https://cadyehoffmann.github.io/world-models/simulation.html)

### 2. [Dreaming Differently: An Experimental Comparison of Feature Amplification Across CNN Architectures](https://github.com/cadyehoffmann/deepdream-cnn-comparison)

**<ins>Technologies:</ins>** Python · PyTorch · NumPy · Matplotlib

**<ins>Concepts:</ins>** Computer Vision · Feature Visualization · Representation Learning · Neural Network Interpretability · Gradient Ascent

An experimental investigation of how convolutional neural network architectures influence the visual features amplified by DeepDream, a gradient-ascent-based feature visualization technique.

- Developed a comparative framework using **VGG16, ResNet50, and ConvNeXt-Tiny**, examining learned representations across early, intermediate, and deep network layers.
- Conducted controlled experiments investigating **texture vs. shape bias, spatial constraints, image-category effects, and RGB channel sensitivity**.
- Completed 720 spatially constrained optimizations using instance-level segmentation masks from MS COCO, comparing unrestricted, foreground, background, and boundary-specific feature amplification.
- Investigated region-selective channel activation, feature suppression, and multiscale optimization to examine how learned representations can be selectively amplified.
- Analyzed architecture-specific differences in visual feature emergence, spatial localization, and the preservation of image structure.

→ [View Repository](https://github.com/cadyehoffmann/deepdream-cnn-comparison)

### 3. [Comparative Robustness of SVMs and CNNs Under Gaussian Noise](https://github.com/cadyehoffmann/svm-cnn-noise-robustness)

**<ins>Technologies:</ins>** Python · PyTorch · scikit-learn · NumPy · Matplotlib

**<ins>Concepts:</ins>** Image Classification · Model Robustness · Statistical Analysis · Experimental Design · Bootstrap Resampling

An experimental comparison of four image classifiers—CNN, RBF SVM, linear One-vs-One SVM, and linear One-vs-Rest SVM—evaluating how classification performance degrades under Gaussian noise on CIFAR-10.

- Evaluated 10,000 held-out test images across 11 noise levels and three independent noise seeds.
- Developed a reproducible evaluation pipeline with matched noise perturbations, controlled preprocessing, and 10,000 class-stratified paired bootstrap resamples for confidence intervals.
- **Key finding:** At σ = 0.10, the RBF SVM maintained **54.14% accuracy**, compared with **19.36% for the CNN**, despite the CNN achieving substantially higher clean-image accuracy (80.96% vs. 56.07%).

→ [View Repository](https://github.com/cadyehoffmann/svm-cnn-noise-robustness) · [Read Research Report](https://github.com/cadyehoffmann/svm-cnn-noise-robustness/blob/main/docs/research_report.md)

### 4. [Deep Learning Demos](https://github.com/cadyehoffmann/deep-learning-demos)

**<ins>Technologies:</ins>** Python · PyTorch · JavaScript · HTML · CSS

**<ins>Concepts:</ins>** Neural Network Architectures · Automatic Differentiation · Gradient-Based Optimization · Generative Modeling · Interactive Visualization

A collection of interactive technical demonstrations designed to explain the mathematics, algorithms, and computational behavior underlying deep learning.

- Built visual explanations of **forward propagation, backpropagation, automatic differentiation, and gradient-based optimization**.
- Developed interactive demonstrations of the **Adam optimizer**, including momentum, exponential moving averages, bias correction, adaptive scaling, and gradient behavior.
- Created visualizations of **ResNet architectures and residual learning**, exploring identity shortcuts, gradient propagation through depth, and the degradation problem.
- Implemented interactive demonstrations of **diffusion models and flow matching**, illustrating forward and reverse diffusion processes, noise schedules, Markov chains, and learned velocity fields.

→ [View Repository](https://github.com/cadyehoffmann/deep-learning-demos) · [Explore Interactive Demos](https://cadyehoffmann.github.io/deep-learning-demos/)

---

## Publications

Hoffmann, C., Ghosh, K. (2026). Modeling and Reasoning About Digital Evidence Using Temporal Networks. In: Kurkowski, E., Shenoi, S. (eds) Advances in Digital Forensics XXI. DigitalForensics 2025. IFIP Advances in Information and Communication Technology, vol. 762. Springer, Cham.

→ [Read Publication](https://doi.org/10.1007/978-3-032-09802-38)

---

## Technical Skills

**Languages:** Python · Java · C · SQL · JavaScript

**Machine Learning & Deep Learning:** PyTorch · TensorFlow · scikit-learn · Neural Networks · Computer Vision · NLP · Generative Modeling · Reinforcement Learning · Evolutionary Optimization

**Data & Scientific Computing:** NumPy · Pandas · Matplotlib · NetworkX · NLTK · Pathpy · Statistical Analysis

**Tools & Environments:** Git · GitHub · AWS · Jupyter · Gymnasium

---

## Contact

**LinkedIn:** [linkedin.com/in/cady-hoffmann-838138251](https://www.linkedin.com/in/cady-hoffmann-838138251/)

**Email:** hoffmann.ca@northeastern.edu · cadyehoffmann@gmail.com
