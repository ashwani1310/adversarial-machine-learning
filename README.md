# Adversarial Machine Learning

Notebooks from graduate coursework on attacking and defending neural networks, using the MNIST handwritten digits dataset.

| Notebook | Topic |
|---|---|
| [Attack on MNIST](AdversarialAttackOnMNIST/adversarialAttackOnMNIST.ipynb) | Targeted and non-targeted attacks on a small network, and a thresholding defense |
| [Attacks on CNN and dense models](AdversarialAttackOnCNN/adversarialAttackTrainingCNN.ipynb) | FGSM, Basic Iterative Method, Saliency Map and Universal Perturbation attacks |
| [Adversarial training](AdversarialTraining/adversarialTraining.ipynb) | Training on adversarial examples, then feature squeezing, spatial smoothing and total variance minimization |
| [Attacks and defenses](AdversarialDefences/adversarialDefences.ipynb) | Carlini-Wagner L2, Elastic Net and Saliency Map attacks, and classifier ensembles |

The notebooks use Python, Keras/TensorFlow, scikit-learn and IBM's [Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox). Outputs are saved, so you can read them on GitHub without running anything. They were written for 2021-era library versions.

The `trained_network.pkl` files are Python pickles. Only load pickle files from sources you trust.

## Credits

The MNIST attack and adversarial training notebooks build on [Simple Adversarial Examples](https://github.com/dangeng/Simple_Adversarial_Examples) by Daniel Geng, whose network code comes from [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/). The others started from course templates.
