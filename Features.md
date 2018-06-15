Debates wiki -- Features
===

Features Extaraction
---

Segmentation of dicourse in sentences tabular
```python
import sys
sys.path.append("..")

import my_coreNLP.parseNLP as parseNLP

import features.saveData as saveData
import features.computeFeatures as computeFeatures

NLP = parseNLP.StanfordNLP()
txt = {"num": 1, "question": 1, "edu": "My cat is eating the mouse!"} 
#num : number of EDU
#question : number of associate question
#edu : text

s = saveData.compute(txt, NLP)
f = computeFeatures.returnFeatures(s, ["as?", "as!", "nb1stPers", "nb2ndPers"])

print(f)
```

Examples
---

Some of examples files in can help you to use this project

|**Files**|**Description**|
|-----|-----|
| *example_features_extract.py* | Extraction of a feature from a sentence |

-----
**Home wiki file** : [Home](https://github.com/Sablayrolles/debates/wiki)
-----