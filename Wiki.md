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
        contexts=contexts) // contexts is array of contextxs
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

### Prepare Data: feature and neighbors:
1. Define **WINDOW_SIZE** - the amount of nearest words for the particular feature
e.g: ```WINDOW_SIZE = 2```
2. Form data array: finding by 2 neigbour(2 left, 2 right) from sentences array for particular word from words array
   for idx, word in enumerate(sentence):

   data = [[word, neighbor]]

3. Form table
forming table of data[rows x cols] e.g:
      input(word) label(neighbor)
0     Department    Computer
1     Department    Science