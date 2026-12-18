# Investigation of Security of Deep Neural Networks for Image Analysis

Master's thesis, University of Zagreb, Faculty of Electrical Engineering and
Computing (FER), June 2023. Mentor: prof. dr. sc. Marko Subašić.

Implements patch-trigger and blended data-poisoning backdoor attacks on four
image-classification datasets (MNIST, CIFAR-10, GTSRB, Intel), then evaluates
STRIP and Neural Cleanse detection and Neural Cleanse-based unlearning.
The experimental work is in chapters 5 and 6.

[Read the thesis (PDF)](Smoljan_master_thesis_2023.pdf)

## Errata

- Table 6.8: the Intel blending rows duplicate the GTSRB rows (copy-paste error).
- Section 6.2: the text says the CIFAR-10 random-position attack performed worst;
  Table 6.2 shows it was Intel (0.926 attack success rate).
- p. 25: the FAR and FRR definitions are swapped relative to how they are used
  later; FRR is the false rejection rate.
