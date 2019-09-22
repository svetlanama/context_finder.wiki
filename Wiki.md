### Contexts retreiving
1. Read file
2. Retreive contexts for the particular feature
3. Remove stop words
4. Define phrases in this context (using TextBlob) and replace to ```'_'``` 
e.g:
```
 temporal interval => temporal_interval
```
5. The app returns the array of objects
````
 return Token( term=replace_term_phrase_with_dash(token.term), #token.term,
        value=token.value,
        convergence=token.convergence,
        contexts=contexts) // contexts is array of contexts
````


### Prepare  words and related context arrays:
1. Grab all words from contexts to 1 big array
2. Perform word (Encoding): means represent word as int,
   For this reason we are taking the word ```index``` during the enumaration
   e.g:
  ```
      Temporal interval = 0
  ```
3. Forming contexts as sentences of word arrays for each feature

**feature**
```
   feature1: [[context1_word1, context1_word2], [context2_word1, context2_word2]]
```
**sentences** = all contexts of all features gathered in 1 big array
```
   [ 
      [[context1_word1, context1_word2], [context2_word1, context2_word2]] // feature1
      [[context1_word1, context1_word2], [context2_word1, context2_word2]] // feature2
   ]
```


### Prepare Data: (feature and neighbors)

1. Define **WINDOW_SIZE** - the amount of nearest words for the particular feature
e.g: ```WINDOW_SIZE = 2```
2. Form data array: finding by 2 neigbour(2 left, 2 right) from sentences array for particular word from words array
   for idx, word in enumerate(sentence):

   data = [[word, neighbor]]

3. Form table
forming table of data[rows x cols] e.g:
```
      input(word) label(neighbor)
0     Department    Computer
1     Department    Science
```


### Determine Tensorflow Graph

1.  Build **INPUT layer**

Build ONE_HOT_DIM vector (Encoding) - dimension is the size if words array
      encoding vectors like [0 1 0 0 0 0 0 ]
       	
e.g:
```
x: [1, 0, 0, 0] - input  - data[0]['input']
y: [0, 1, 0, 0] - neigbour - data[0]['label']

arr_x [x1, x2, x3]
arr_y [y1, y2, y3]
```
example:
```
X_train:  [[0. 0. 0. ... 0. 0. 0.]
          [0. 0. 0. ... 0. 0. 0.]
          ...
          [0. 0. 0. ... 0. 0. 0.]]

Y_train:  [[0. 0. 0. ... 0. 0. 0.]
          [0. 0. 0. ... 0. 0. 0.]
	  ...
	  [0. 0. 0. ... 0. 0. 0.]]
```


2. Build **HIDDEN layer** (linear neuron)

2.1 Set word embedding dimension => will be 2 dimension for 2D visualization

EMBEDDING_DIM = 2

2.2
```
a) setup w1
b) setup b1 (bias)
c) put ```w1 * b1``` in tensorflow
```

hidden layer represents word vector (TODO)
```
hidden_layer W1:  <tf.Variable 'Variable:0' shape=(772, 2) dtype=float32_ref>
hidden_layer b1:  <tf.Variable 'Variable_1:0' shape=(1,) dtype=float32_ref>
hidden_layer:  Tensor("Add:0", shape=(?, 2), dtype=float32)
```

3. Build OUTPUT layer (softmax)
a) setup w2
b) setup b2 = bias
which valculate the prediction of similarity between words

TODO: understand how they are working at deep level

- softmax (function or optimizer)

- optimizer: gradient descend (back propagation + cross entropy)


e.g:
```
we take
   Temporal interval -  word to input
   Time              -  target in output layer (neighbour)
```
<img src="https://github.com/svetlanama/context_finder/blob/file-reading-another-approach/wiki/output_layer.png" width="600">


### 4. TRAINING

<img src="https://github.com/svetlanama/context_finder/blob/file-reading-another-approach/wiki/training.png" width="600">

### 5. After the TRAINING
we have updated W1 and W2 in hidden layers

hidden as a lookup table

e.g:
```
Temporal interval and 	[1,1]
Time            	[1,2]
```

Example of vectors:
```
[-0.6833235  -1.7684081 ]
[-0.88691086 -1.0209565 ]
[ 1.030473   -0.21397686]
[-1.4845121  -0.7505225 ]
[ 1.2490017   1.8249559 ]
[-0.6313478  -2.8307536 ]
[-0.54742086  1.5449145 ]
[-1.3541288  -0.94264776]
[-0.5107101  -0.5790962 ]
```

### Example of result

Similar to word ```temporal_types```:
```
WINDOW_SIZE = 2
iteration = 20000
```

<img src="https://github.com/svetlanama/context_finder/blob/file-reading-another-approach/wiki/temporal_types_2D.png" width="600">

Distance:

<img src="https://github.com/svetlanama/context_finder/blob/file-reading-another-approach/wiki/temporal_types_distance.png" width="300">


### TODO:
- Use previously obtained scores

- Understand hidden layer at deep layer and how we obtain w1 and w2
- How softmax and backpropagation works
