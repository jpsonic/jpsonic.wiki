Since version 102.0.0, the feature of multi-genre support has been added.

### Overview

 - Supports simple multi support with semicolon separation.
 - It does not affect existing features. For data that does not include semicolon-delimited multi-genre, usage remains the same.
 - The database definition has not changed. Almost all processing is done on the lucene side. This is because the lucene based search implementation is more useful to people in countries that use multibyte strings (including future genre search extensions).

### Limitations

Currently there are some limitations.
This may be considered as a future issue, but it may be a somewhat long-term specification.

##### String that can not be analyzed

Most special strings are considered.
However, **double quotes** can not be analyzed.

![image](https://user-images.githubusercontent.com/27724847/57506975-556bc600-7338-11e9-8fd1-7ee190da5820.png)

![image](https://user-images.githubusercontent.com/27724847/57506108-c493eb00-7335-11e9-8da3-cba31e66f149.png)

It is considered as a limitation of web presentation layer filter or JavaScript, but there is no plan to fix it immediately.

If the unparsable contains a string, it is discarded internally and handled.

This is expected behavior.


*  Any string including double quotes can be used within the tag of id3.
*  Even if you scan Genre including double quotation, genre classification is possible.
*  Genre that includes double quotes will be displayed as it is on the screen.
*  If you specify the genre including double quotation marks at the time of search, the same operation as "unspecified" is performed.
*  Also, if a search in such a case occurs, a warning will be logged.

##### A punctuation character other than a semicolon

Currently, you can not use delimiters other than semicolons.

In the future, support for null characters is being considered.

Support for the customization function (delimiters other than id3) is negative.
