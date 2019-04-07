This is for developers, not for users.

Unlike Airsonic, some libraries are added / updated / scoped in Jpsonic.

These are necessary measures for Jpsonic, and other libraries basically conform to Airsonic.

For libraries not listed here, there is a possibility that library versions will differ temporarily due to CVE measures.

____


### Japanese processing related

In consideration of license and portability, kuromoji is the best for present Japanese morpheme analysis.

When using kuromoji with lucene, lucene needs at least 4.0 or more and should be newer.

Although icu4j is used for simple character string replacement, it can replace it with its own code or reduce the distribution size by data trimming.

(Of course it will not be possible to support multi-language with that method.)

#### Necessary for processing Japanese metadata

 - com.ibm.icu : icu4j 
 - com.atilika.kuromoji : kuromoji-ipadic

[browse](https://github.com/jpsonic/jpsonic/commit/1bc2cea50c740af771f4e73600480dcee2e09caf)

#### In addition, Necessary for Japanese search

 - org.apache.lucene : lucene-core 
 - org.apache.lucene : lucene-analyzers-common
 - org.apache.lucene : lucene-queryparser
 - commons-collections : commons-collections
 - org.apache.lucene : lucene-analyzers-kuromoji

[browse](https://github.com/jpsonic/jpsonic/commit/75ec09d716146f3c4bb6ca8efd34ee7824290b23)

##### v101.0.1 or later
In 101.0.1, the lucene-queryparser has been removed.

[browse](https://github.com/jpsonic/jpsonic/commit/9727d4028241a17e591da34f9148419569b239bb)

____

### Jetty related

At the present moment.
In the long term, it may be resolved naturally.

#### Avoid Jetty compilation barriers

 - org.assertj : assertj-core

[browse](https://github.com/jpsonic/jpsonic/commit/838266578faac27bb33c1af5c06b27b082ad6397)


#### Avoid overlapping loading under certain circumstances

 - org.springframework.boot : spring-boot-maven-plugin

[browse](https://github.com/jpsonic/jpsonic/commit/51aa0f43cffff076fee901e5408fa2846f7fc2d5)
____


