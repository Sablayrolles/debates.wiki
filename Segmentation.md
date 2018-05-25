Debates wiki
===

Segmentation
---

### Sentences segmentation

Segmentation of dicourse in sentences tabular
```python
import my_coreNLP.parseNLP as parseNLP

sentences = "It's a great thing for companies to expand. And when these people are going to put billions and billions of dollars into companies, and when they're going to bring $2.5 trillion back from overseas, where they can't bring the money back, because politicians like Secretary Clinton won't allow them to bring the money back, because the taxes are so onerous, and the bureaucratic red tape, so what -- is so bad. So what they're doing is they're leaving our country, and they're, believe it or not, leaving because taxes are too high and because some of them have lots of money outside of our country. And instead of bringing it back and putting the money to work, because they can't work out a deal. We have a president that can't sit them around a table and get them to approve something. And here's the thing. Republicans and Democrats agree but we have no leadership. And honestly, that starts with Secretary Clinton."
 
sNLP = parseNLP.StanfordNLP()
sentences_tab = sNLP.segmente(sentences) #segmentation par phrase
```
### EDU segmentation

**Ponctuation**

Segmentation of sentence in EDU with ponctuation.

```python
import my_coreNLP.parseNLP as parseNLP
import my_coreNLP.segment as segment

sentences = "It's a great thing for companies to expand. And when these people are going to put billions and billions of dollars into companies, and when they're going to bring $2.5 trillion back from overseas, where they can't bring the money back, because politicians like Secretary Clinton won't allow them to bring the money back, because the taxes are so onerous, and the bureaucratic red tape, so what -- is so bad. So what they're doing is they're leaving our country, and they're, believe it or not, leaving because taxes are too high and because some of them have lots of money outside of our country. And instead of bringing it back and putting the money to work, because they can't work out a deal. We have a president that can't sit them around a table and get them to approve something. And here's the thing. Republicans and Democrats agree but we have no leadership. And honestly, that starts with Secretary Clinton."
 
sNLP = parseNLP.StanfordNLP()
sentences_tab = sNLP.segmente(sentences) #segmentation par phrase

sSpliter = segment.Spliter(sNLP)
EDU_punct_tab = []
for s in sentences_tab:
    EDU_punct_tab.extend(sSpliter.punct_split(s)) #segmentation par symbole de ponctuation
```

<!---
**Ponctuation and link words**

Segmentation of EDU in smaller EDU with link words

```python
import my_coreNLP.parseNLP as parseNLP
import my_coreNLP.segment as segment

sentences = "It's a great thing for companies to expand. And when these people are going to put billions and billions of dollars into companies, and when they're going to bring $2.5 trillion back from overseas, where they can't bring the money back, because politicians like Secretary Clinton won't allow them to bring the money back, because the taxes are so onerous, and the bureaucratic red tape, so what -- is so bad. So what they're doing is they're leaving our country, and they're, believe it or not, leaving because taxes are too high and because some of them have lots of money outside of our country. And instead of bringing it back and putting the money to work, because they can't work out a deal. We have a president that can't sit them around a table and get them to approve something. And here's the thing. Republicans and Democrats agree but we have no leadership. And honestly, that starts with Secretary Clinton."
 
sNLP = parseNLP.StanfordNLP()
sentences_tab = sNLP.segmente(sentences) #segmentation par phrase

sSpliter = segment.Spliter(sNLP)
EDU_punct_tab = []
for s in sentences_tab:
    EDU_punct_tab.extend(sSpliter.punct_split(s)) #segmentation par symbole de ponctuation
    
EDUs = sSpliter.linkwords_split(EDU_punct_tab) #segmentation par link words and smaller ponctuation
```

| **Home wiki file**                   |
| :---------------------------: |
| *[Home](https://github.com/Sablayrolles/debates/wiki)* |