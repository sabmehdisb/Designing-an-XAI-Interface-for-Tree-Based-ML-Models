# Designing an XAI Interface for Tree-Based ML Models

## Supplementary Material

---

## Contents

This archive contains the following resources:

### **sources**
- `sources/pyxai-xai/pyxai/examples/ecai24`: This directory contains the code related to the experiments done in the paper (creation of the user, cases, statistics). In particular, the main file (`main.py`) is the one to be launched.

### **dataset**
The datasets converted and used in our experiments.

More precisely, for each dataset, you can find:
- `datasets/<dataset>.csv`: The converted dataset (one-hot encoding of categorical features).
- `datasets/<dataset>.types`: A JSON file containing all the information about the features.

### **logs**
The outputs produced by the algorithm run in the experiments.

---

## Software

### Setup

- Be sure to use a Linux OS and to use a version of Python ≥ 3.8.
- Install PyXAI. Follow these [instructions](https://www.cril.univ-artois.fr/pyxai/documentation/installation/github/). Instead of cloning the software, please use the source provided in this archive.

### How to Use Our Program

For a given dataset, the program `sources/pyxai-xai/pyxai/examples/ecai24/main.py` implements our protocol.

```bash
cd sources/pyxai-xai/pyxai/
export PYTHONPATH=..
python3 examples/ecai24/main.py -dataset=../../../datasets/compas.csv -types=../../../datasets/compas.types
```

The program outputs all information in the console.

---

## Citation

If you use this code, please cite our paper:

> Gilles Audemard, Sylvie Coste-Marquis, Pierre Marquis, Mehdi Sabiri and Nicolas Szczepanski. *Designing an XAI Interface for Tree-Based ML Models*. In ECAI 2024 – 27th European Conference on Artificial Intelligence, Frontiers in Artificial Intelligence and Applications, vol. 392, pages 1075–1082, IOS Press, 2024. [doi:10.3233/FAIA240599](https://doi.org/10.3233/FAIA240599)

```bibtex
@inproceedings{AudemardCMSS24,
  author    = {Gilles Audemard and Sylvie Coste{-}Marquis and Pierre Marquis and Mehdi Sabiri and Nicolas Szczepanski},
  title     = {Designing an {XAI} Interface for Tree-Based {ML} Models},
  booktitle = {{ECAI} 2024 - 27th European Conference on Artificial Intelligence},
  series    = {Frontiers in Artificial Intelligence and Applications},
  volume    = {392},
  pages     = {1075--1082},
  publisher = {{IOS} Press},
  year      = {2024},
  doi       = {10.3233/FAIA240599}
}
```

---

*Supplementary Material © 2024 | XAI Interface*
