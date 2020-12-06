Since version 102.0.0, the feature of multi-genre support has been added.

### Overview

 - Supports simple multi support with semicolon separation.
 - It does not affect existing features. For data that does not include semicolon-delimited multi-genre, usage remains the same.
 - The database definition has not changed. Almost all processing is done on the lucene side. This is because the lucene based search implementation is more useful to people in countries that use multibyte strings (including future genre search extensions).

![image](https://user-images.githubusercontent.com/27724847/57506975-556bc600-7338-11e9-8fd1-7ee190da5820.png)

![image](https://user-images.githubusercontent.com/27724847/57506108-c493eb00-7335-11e9-8da3-cba31e66f149.png)
