- - - 
**Please do not change any wiki page without permission from Time-Matters developers.**
- - -

Unlike previous metadata and query log-based approaches, we follow a content-based approach where the information is extracted from the document's contents. 

In this wiki, we will explore:
* [Text Representation](#Text-Representation), which will detail the features used to represent a text;
* [Relevant Keywords](#Relevant-Keywords), which will explain the software used to extract relevant keywords;
* [Temporal Expressions](#Temporal-Expressions), which will explain the software used to extract candidate temporal expressions.

## Text Representation
Each _T<sub>i</sub>_, for _i = 1,...,n_, that is, each text, is represented by a number of relevant keywords and a number of candidate temporal expressions. In what follows, we assume that each text _T<sub>i</sub>_ is composed by two different sets denoted _W<sub>T<sub>i</sub></sub>_ and _D<sub>T<sub>i</sub></sub>_:<br>
<p align="center"> 
T<sub>i</sub> = (W<sub>T<sub>i</sub></sub>, D<sub>T<sub>i</sub></sub>)	
</p>

where _W<sub>T<sub>i</sub></sub>_ = {_w<sub>1,i</sub>, w<sub>2,i</sub>, ..., w<sub>k,i</sub></sub>_} is the set of the _k_ most relevant terms associated with a text _T<sub>i</sub>_ and _D<sub>T<sub>i</sub></sub>_ = {_d<sub>1,i</sub>, d<sub>2,i</sub>, ..., d<sub>t,i</sub></sub>_} is the set of the _t_ candidate temporal expressions associated with a text _T<sub>i</sub>_. Moreover, <br>
<p align="center">
  <img src="http://www.ccc.ipt.pt/~ricardo/images/Wt.jpg" width="100">
</p>
is the set of distinct relevant keywords extracted, within a text or a set of texts T, i.e., the relevant vocabulary. Similarly, <br>
<p align="center">
  <img src="http://www.ccc.ipt.pt/~ricardo/images/Dt.jpg" width="100">
</p>
is defined as the set of distinct candidate temporal expressions extracted from a text or a set of texts T.<br>
<br>
To illustrate our algorithm we present the following running example:
Let W<sub>T</sub> = {w<sub>1</sub>; w<sub>2</sub>; w<sub>3</sub>; w<sub>4</sub>; w<sub>5</sub>; w<sub>6</sub>} be the set of distinct relevant keywords, D<sub>T</sub> = {d<sub>1</sub>; d<sub>2</sub>; d<sub>3</sub>; d<sub>4</sub>;} the set of candidate dates and (W<sub>j</sub><sup>*</sup>) as the set of relevant words W<sub>T</sub> that co-occur (within a given search space - to be defined) with each of the four candidate dates D<sub>T</sub> found in the text (or texts, in case we are talking about multiple documents).
<br>
<br>
The following picture shows the list of six keywords W<sub>T</sub> that co-occur with the four candidate dates D<sub>T</sub>. In each column, the "X" indicate the keywords belonging to the (W<sub>j</sub><sup>*</sup>). For the sake of understanding we consider d<sub>1</sub> to be "2010", and w<sub>1</sub> to be "Haiti". By looking at the picture we can understand that the candidate date 2010, occurs (within a given search space, for instance a sentence) with the relevant keywords w<sub>1</sub>, w<sub>2</sub> and w<sub>3</sub>. For instance, it could have occurred (hyphotetically) with w<sub>1</sub> on sentence one, with w<sub>2</sub> and w<sub>3</sub> on sentence two.

<p align="center">
  <img src="http://www.ccc.ipt.pt/~ricardo/images/coOccurrences.jpg" width="350">
</p>

### Relevant Keywords

***

Relevant keywords in Time-Matters can be identified through YAKE!, a keyword extractor system ([ECIR'18](http://www.ecir2018.org) Best Short Paper) which is available as a [demo](http://yake.inesctec.pt), as a [Python package](https://github.com/LIAAD/yake) and as an app on [Google Play](https://play.google.com/store/apps/details?id=com.yake.yake&hl=pt_PT). In this work, relevant keywords (num_of_keywords) equals to *n*, where *n* is any number > 0.

If you are interested in knowing more about YAKE! please refer to the [Publications](#Publications) section where you can find a few papers about it.

### Temporal Expressions

***

Temporal expressions in Time-Matters can be identified through:
- [Heideltime Temporal Tagger](https://heideltime.ifi.uni-heidelberg.de/heideltime/) by means of a [Python wrapper package](https://github.com/JMendes1995/py_heideltime);
- [Rule-based approach](https://github.com/JMendes1995/py_rule_based) a self-defined rule-based approach in regex.

The first (temporal_tagger = "py_heideltime") uses a Python wrapper of Heideltime Temporal Tagger (state-of-the-art in this kind of task). It is able to detect a huge number of different types of temporal expressions, yet, depending on the size of the text it may require a considerable amount of time to execute. In this work, we set py_heideltime to its default parameters (that is, Language='English' and document_type='news'). If you are interested in knowing more about Heideltime please refer to the [Publications](#Publications) section where you can find a few papers about it.

The second (temporal_tagger = "rule_based") makes use of a self-defined rule-based approach developed in regex which is able to detect the following patterns:
- yyyy(./-)mm(./-)dd
- dd(./-)mm(./-)yyyy
- yyyy(./-)yyyy
- yyyys
- yyyy

While not as good (i.e., effective) as Heideltime, it can be used when efficiency (time-performance) is a requirement.