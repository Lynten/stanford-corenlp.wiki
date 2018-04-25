## Simple Example

```python
nlp = StanfordCoreNLP('G:\JavaLibraries\stanford-corenlp-full-2018-02-27')
text = "My sister has a friend called John. Really, tell me more about him? She think he is so funny!"
print(nlp.coref(text))
nlp.close()

# Out:
# Each tuple represents (sentence_index, start_index, end_index, text), starts with 1-index
[[(1, 1, 2, 'My'), (2, 4, 5, 'me')], [(1, 7, 8, 'John'), (2, 7, 8, 'him'), (3, 3, 4, 'he')], [(1, 1, 3, 'My sister'), (3, 1, 2, 'She')]]
```