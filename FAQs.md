#### Frequently asked questions
  + [[Which model type (i.e. "basic", "standard" and "full") should I use?|FAQs#q1-which-model-type-ie-basic-standard-and-full--should-i-use]]

<br>
<br>

##### Q1: Which model type (i.e. "*basic*", "*standard*" and "*full*" ) should I use?
**A:** The short answer is "*full*" for best accuracy, "*standard*" for a good accuracy-speed trade-off, and "*basic*" for best speed. 

The *basic* model type uses 1st-order features, and runs Chu-Liu-Edmond algorithm for decoding. The *standard* model type involves up to 3rd-order features and approximation decoding. The *full* model type adds two additional types of 3rd-order features, and some global features from re-ranking literature. Therefore it is the most accurate but the slowest model type.

