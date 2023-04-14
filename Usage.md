neosekai-api offers mainly two objects to use as part of the API. These are `Novel` and `NovelChapter`. <br/>

- To use these classes in your Python program, you have to import them as shown:

```python
from neosekai_api import Novel, NovelChapter
```
- To use the methods provided by `Novel` or `NovelChapter`, call them as objects as shown:

```python
from neosekai_api import Novel, NovelChapter

novel = Novel('https://www.neosekaitranslations.com/novel/oresuki/')

chapter = NovelChapter('https://www.neosekaitranslations.com/novel/oresuki/volume-1/chapter-3-part-3/')

# the links and variable names are just part of the example
```