

## Features suppressed 

WIP

![image](https://github.com/tesshucom/jpsonic/assets/27724847/065898c6-aca4-470c-98cd-1d9a054773b5)


Features suppressed | Reason | Remarks
-- | -- | --
Use Remember Me authentication | I haven't reviewed it in detail, but it seems like the encryption isn't strong enough. | The first thing to do is to fix the password related functionality.
Use Internet TV/Radio | Its functionality remains very low because few people maintain it. It's better not to have it. | You have to stop and think about whether that really has anything to do with Selfhosted. If  only an implementation relays external streaming, it may only technically introduce drawbacks and risks. (Podcasts are downloads, not relays. You can even run a security scan before playing. Technically it's a different kind of structure)
Use Jsonp | Considered undesirable in modern times for security reasons | Since it is one of the definitions of Subsonic API, it will not be actively deleted.
Use Search Index Details | It is not a function of the media server. That would be a debug feature | It may be deleted someday
Use Information about database tables | It is not a function of the media server. That would be a debug feature | It may be deleted someday
Use Chromecast | Because a very low quality Javascript called [cast_sender.js](https://issuetracker.google.com/issues/36189708) is used. | It is possible to achieve it in other ways, but it is a very low priority. Since time immemorial, there have been apps that allow you to use Chromecast via UPnP. In other words, it is currently considered an unnecessary feature.



### Features scheduled for removal

WIP

## Features removed

These are clearly features that have had some or all of the code removed. Note that some features were removed because they were more in need of a better alternative than completely abandoned.

Version | Features removed | Reason | Remarks
-- | -- | -- | --
v111.6.0 | Refresh buttons | This button is meaningless as fast access mode has been removed in v111.2.0. It was deleted. |  
v111.6.0 | Database integrity check | This is a data check that was present in the internal details of About. Removed because it is unnecessary in Jpsonic |  
v111.2.0 | Fast access mode | When the high-speed access mode is OFF, it is possible to cause an overflow from the web screen using a specific procedure (reproducible with Subsonic), so it has been deleted. In Jpsonic, the initial value was set to ON as a temporary support, but this has been removed. In Jpsonic, fast access mode is always ON, which means it is mandatory to scan before browsing. | The partial scan that Subsonic wanted to achieve could probably be achieved by other methods as well.
v110.2.0 | SHOUTcast | SHOUTcast doesn't have a lot of traffic worldwide, and its usage is unevenly distributed. There is little point in maintaining the server function (aside from the client). The disadvantages of leaving unverified code against cross-site scripting are greater. |  
v110.1.0 | Sonos | Suppressed in v109.3.0 due to low quality. It was later removed because it caused problems when running Spring tests with certain IDEs. In any case, the implementation is outdated and probably won't work with current Sonos. Ever since Sonos' dispute with Google over patent rights, Jpsonic has focused on improving the quality of UPnP. One of the benefits of Open Source is that it avoids Vendor lock-in. | Chrome Cast and Sonos both use UPnP technology. Repurposing is possible if necessary, but reinventing the wheel is best avoided if possible. As a matter of fact, it is possible to send to various devices using UPnP as a window.<br><br>e.g [Highly reusable configuration](https://user-images.githubusercontent.com/27724847/241007056-9ead8ab2-6c63-447a-92b4-5d703e9aebea.png)<br>Don't you think core functionality should take priority when it comes to time spent improving quality and usability?
v110.1.0 | Java Jukebox | It was suppressed in v109.3.0 due to poor implementation quality. It was later removed to support Java 16 and later. This is an implementation that is out of the question from birth, as it violates the prohibition of "Don't use Sun's packages." | [Should Not call 'sun' Packages](https://www.oracle.com/java/technologies/faq-sun-packages.html)<br>[JEP 396](https://openjdk.org/jeps/396)
v108.0.0 | Artist images for web pages | This is because the images on Last.fm are no longer available. | It may be reimplemented in a different spec. In fact, Jpsonic's cover art process has been improved overall, with the exception of this. (First priority was to remove glitches in image processing.)
Airsonic era | Path search | This led to irregularities in analysis and cost calculations, and incorrect searches. Also, in general, it may be considered bad design for users to search internal file paths on the server. | Of course, it is possible to implement a fully functional file path search. However, it seems that this is not a very common feature.
