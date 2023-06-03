### Overview

It is difficult to state the performance requirements. However, since v112.x, attempts have been made to provide a certain amount of guidance. Jpsonic was developed so as not to raise the performance requirements too much compared to legacy servers. Subsonic/Airsonic/Jpsonic can be run on a PC with roughly the same specs when running alone.

#### Difference between Sobsonic and Airsonic.

However, Subsonic's first release was in 2004. Be aware of maximum memory usage when referring to older information on the web. During the Airsonic era, most of the PCs on the market have moved from 32Bit to 64Bit. Therefore, from around this time, the maximum memory usage is expected to double the amount of the conventional one. Subsonic used **256Mb** in many samples, Airsonic use **512Mb**. (Of course, Airsonic did not unreasonably increase memory usage!) Jpsonic is also conscious of this threshold of **512Mb**.

#### Relationship between memory usage and library capacity

If you use the default database, the standby memory will gradually increase as the number of songs handled increases. If you keep increasing the number of songs while limiting the memory, it will overflow someday. Or you can see a slowdown as a sign just before that. We can't avoid this, but we should have some guideline. Based on the maximum memory of **512Mb**, these symptoms will be seen around **100,000** songs.

This can be avoided by increasing the memory. At present, the following high-load areas are assumed. (Note that this is not a recommended environment!)

Songs | Java heap | Docker memory
-- | -- | --
100,000 | -Xmx512m | 1g
200,000 | -Xmx1024m | 1.5g
300,000 | -Xmx1280m | 1.75g
400,000 | -Xmx1536m | 2g

Note that the specified Docker memory usage is the sum of Java's Heap and Alpine's working memory.

#### When using Synology DS220+

Synology DS220+ is used for Jpsonic's operation test. The distributed [production.synology.yml](https://raw.githubusercontent.com/jpsonic/jpsonic/master/install/docker/production.synology.yml) can be used with the standard configuration of DS220+, and with a little rewriting, it can be used with general Linux. This setting is supposed to use the memory of the DS220+ as follows :

![jpsonic-docker-memory-en](https://github.com/jpsonic/jpsonic/assets/27724847/6bda773b-307c-4397-b580-d7f713d332e2)

#### Why DS220+?

Practical phrase? The following points were considered.

 - When I happened to do this test, I often saw DS220j and DS220+ in the ranking of popular NAS in Japan.
 - The DS220+ seems to have a good balance between practical performance and price as an entry model spec.
 - The total amount of the main unit, 4Tb hard disk, and 8Gb memory is almost the same as the contract fee for 5 years of music subscription. With this spec, you can manage 100,000 5-minute FLAC songs. Most users will be well below this number of songs and will be comfortable with it. You could also use Docker containers other than Jpsonic.

Forums often have users with huge libraries. However, these specs seem to be practical enough for most common users.

#### About scan processing speed

Until now, the primary focus has been on eliminating data defects. So the scanning flow is completely different from legacy servers. Speed improvements will be made in v112.x while maintaining this process.

Speed is important, but Jpsonic considers things like the ones already described in this article to take precedence. It is to operate correctly, within the range of general specifications to some extent.