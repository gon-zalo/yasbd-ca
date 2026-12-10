# yasbd-ca
External Catalan (`ca`) support for [`yasbd-lib`](https://github.com/speedyk-005/yasbd-lib). 

The language profile was created by a native speaker and experienced translator, mainly on the basis of the (corrected) official Spanish profile, using different Catalan language resources. The test data were automatically translated from Spanish, post-edited, and adapted by the same individual.

## Install

`pip install git+https://github.com/gon-zalo/yasbd-ca.git`

## Benchmark

The profile was evaluated on the test split of the Universal Dependencies AnCora treebank ([UD_Catalan-AnCora](https://github.com/UniversalDependencies/UD_Catalan-AnCora)), a standard modern Catalan news corpus. Raw text is reconstructed from the gold annotations to measure sentence-boundary precision, recall, and F1 against the reference splits.

Precision | Recall | F1 |
:---: | :---: | :---: |
0.9833 | 0.9902 | **0.9868** |

## Usage

```python
from yasbd import BoundaryDetector

detector = BoundaryDetector(lang="ca", external_lang_packs=["yasbd_ca"])

# Basic punctuation
sentences = list(detector.segment("Vas veure la pel·lícula? Sí, va ser increïble. Me n'alegro."))
# ['Vas veure la pel·lícula?', 'Sí, va ser increïble.', "Me n'alegro."]

# Abbreviations
address = list(detector.segment("La casa és a la urb. Les Roses, c/ Cuba núm. 20, bl. B, esc. esq."))
# ['La casa és a la urb. Les Roses, c/ Cuba núm. 20, bl. B, esc. esq.']

```
