### Contexts retreiving
1. Read file
2. Retreive contexts for the particular feature
3. Remove stop words
4. Define phrases in this context (using TextBlob) and replace to ```'_'``` 
```
e.g: temporal interval => temporal_interval
```
5. The app returns the array of objects
````
 return Token( term=replace_term_phrase_with_dash(token.term), #token.term,
        value=token.value,
        convergence=token.convergence,
        contexts=contexts) // contexts is array of contextxs
````