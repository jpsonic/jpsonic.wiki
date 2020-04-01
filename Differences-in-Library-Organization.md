This is for developers, not for users.

Unlike Airsonic, some libraries are added / updated / scoped in Jpsonic.

These are necessary measures for Jpsonic, and other libraries basically conform to Airsonic.

For libraries not listed here, there is a possibility that library versions will differ temporarily due to CVE measures.

____

### Japanese processing related

In consideration of license and portability, kuromoji is the best for present Japanese morpheme analysis.

When using kuromoji with lucene, lucene needs at least 4.0 or more and should be newer.

#### Necessary for processing Japanese metadata

 - com.ibm.icu : icu4j 
 - com.atilika.kuromoji : kuromoji-ipadic

#### In addition, Necessary for Japanese search

 - org.apache.lucene : lucene-core 
 - org.apache.lucene : lucene-analyzers-common
 - org.apache.lucene : lucene-analyzers-kuromoji
 - commons-collections : commons-collections



