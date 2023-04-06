Validation
-----------
If we export CSL JSON from Zotero and modify it, we can import it back via the Zotero Desktop client, but if there are problems, Zotero provides no helpful information on the nature and location of the problems. However, we can validate the CSL JSON file locally as follows.

1. get the CSL JSON Schema [here](https://github.com/citation-style-language/schema/blob/master/schemas/input/csl-data.json).
2. `pip install check-jsonschema`

```.bash
(base) [10] Machine:~% which check-jsonschema                                      
/Users/user/miniconda3/bin/check-jsonschema
```

Zotero seems to use a modified CSL JSON Scheme, because it has an additional attribute `license`, so we must add it to the scheme file `csl-data.json`.

```.bash 
341a342,344
>       "license": {
>         "type": "string"
>       }, 
```

Then the validator only shows real errors that prohibit from importing a modified CSL JSON back to Zotero:
```.zsh
(base) [11] Machine:~% check-jsonschema check-jsonschema --schemafile csl-data.json zotero-edit\ 2.json 
Schema validation errors were encountered.
  zotero-edit 2.json::$[34].type: 'other' is not one of ['article', 'article-journal', 'article-magazine', 'article-newspaper', 'bill', 'book', 'broadcast', 'chapter', 'classic', 'collection', 'dataset', 'document', 'entry', 'entry-dictionary', 'entry-encyclopedia', 'event', 'figure', 'graphic', 'hearing', 'interview', 'legal_case', 'legislation', 'manuscript', 'map', 'motion_picture', 'musical_score', 'pamphlet', 'paper-conference', 'patent', 'performance', 'periodical', 'personal_communication', 'post', 'post-weblog', 'regulation', 'report', 'review', 'review-book', 'software', 'song', 'speech', 'standard', 'thesis', 'treaty', 'webpage']
  zotero-edit 2.json::$[67].type: 'other' is not one of ['article', 'article-journal', 'article-magazine', 'article-newspaper', 'bill', 'book', 'broadcast', 'chapter', 'classic', 'collection', 'dataset', 'document', 'entry', 'entry-dictionary', 'entry-encyclopedia', 'event', 'figure', 'graphic', 'hearing', 'interview', 'legal_case', 'legislation', 'manuscript', 'map', 'motion_picture', 'musical_score', 'pamphlet', 'paper-conference', 'patent', 'performance', 'periodical', 'personal_communication', 'post', 'post-weblog', 'regulation', 'report', 'review', 'review-book', 'software', 'song', 'speech', 'standard', 'thesis', 'treaty', 'webpage']
```