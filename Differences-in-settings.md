Basically the operation method of Airsonic and Jpsonic is almost the same.
However, Jpsonic has made some changes in order not to conflict with Airsonic or Subsonic.

## Data directory base

Subsonic and Subsonic family servers have default data directories.

Under Windows, it is under the `C:\\` drive.
Under Linux under `/var`.

In Jpsonic, `c:\\jpsonic` is the default data directory in Windows.
In Linux, `/var/jpsonic` is the default data directory

## Default directory

For the Music folder, podcast folder, and playlist folder, default values ​​are determined for each OS.
You can specify a default value before starting.

The keys that Jpsonic uses at this time are as follows.

 - jpsonic.home
 - jpsonic.defaultMusicFolder
 - jpsonic.defaultPodcastFolder
 - jpsonic.defaultPlaylistFolder

Usage examples will be seen below.

https://github.com/jpsonic/jpsonic/blob/master/install/docker/run.sh

## After starting



#### 設定 > 一般 > デフォルトの言語

The default is Japanese.

Please change the setting if necessary.


#### 設定 > 一般 > 索引の頭文字

By default, it is setting the Japanese premise index.
Please change the setting if necessary.

![index setting](https://i0.wp.com/tesshu.com/wp/wp-content/uploads/2018/06/init1.gif)

	A B C D E F G H I J K L M N O P Q R S T U V W X-Z(XYZ) あ(アイウエオ) か(カキクケコ) さ(サシスセソ) た(タチツテト) な(ナニヌネノ) は(ハヒフヘホ) ま(マミムメモ) や(ヤユヨ) ら(ラリルレロ) わ(ワヲン)

Originally, the indexes of only English are as follows.

	A B C D E F G H I J K L M N O P Q R S T U V W X–Z(XYZ)

## About Jpsonic Index Processing

Jpsonic creates an index using the normalized character string of "sort" instead of "name".

For languages ​​that use the acute accent or accent phrase symbols, depending on the setting, there is a possibility that good results can be obtained for languages ​​other than Japanese.

(Formal verification has not been done. It will also depend on the accuracy of the CDDB data of each country.)

The following Japanese articles may be helpful.

[About tags specifications of Jpsonic](https://tesshu.com/jpsonic/jpsonic-tag-specifications)

![jpsonic tag](https://i0.wp.com/tesshu.com/wp/wp-content/uploads/2019/01/mspc03.png)

