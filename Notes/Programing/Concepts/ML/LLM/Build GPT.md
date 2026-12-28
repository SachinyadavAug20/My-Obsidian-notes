It generates different answer for same prompt => temperature and grouping.
It is probabilistic system.
https://arxiv.org/pdf/1706.03762
proposed transformer.
will build something like GPT.
## Dataset
need a big enough data set to make it.
i don't have advantage like LLM labs to start telling all intellectual property so, get something copy-write free.
https://www.kaggle.com/datasets/debdeepsanyal/tiny-shakespeare-dataset
![[Pasted image 20261227152651.png]]
![[Pasted image 20261227152726.png]]
## Vocabulary 
collection of new words
![[Pasted image 20261227153312.png]]
there are 65 unique character used in dataset.
map all character into integers.
![[Pasted image 20261227160620.png]]
```python
# create a mapping from characters to integers
stoi = { ch:i for i,ch in enumerate(chars) }
itos = { i:ch for i,ch in enumerate(chars) }
encode = lambda s: [stoi[c] for c in s] # encoder: take a string, output a list of integers
decode = lambda l: ''.join([itos[i] for i in l]) # decoder: take a list of integers, output a string
  
print(encode("hii there"))
print(decode(encode("hii there")))
```
need encode decode between string and integer.
there are other ways to do it,(more advance methods to do it).
this are called tokenism.
make data tensor of the entire dataset.
![[Pasted image 20261227161734.png]]
dataset converted to training and testing data => to know how much our model is over-fitting.
![[Pasted image 20261227162731.png]]
work on dataset => chunks at a time => maximum name is block size.
![[Pasted image 20261227163639.png]]
examples
![[Pasted image 20261227163845.png]]
now, make batch of 32 input and outputs
![[Pasted image 20261228105913.png]]
input to transformer
![[Pasted image 20261228110052.png]]
make simple model => neural network model => Bigram language model.
![[Pasted image 20261228110204.png]]
![[Pasted image 20261228110220.png]]
