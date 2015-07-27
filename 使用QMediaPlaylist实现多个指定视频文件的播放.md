# QMediaPlaylist
具体代码如下，  
`QMediaPlaylist* playlist = new QMediaPlaylist;`  
`QString filesName[4] = {"1.wmv","2.wmv","3.wmv","4.wmv"};`  
`playlist->addMedia(QUrl::fromLocalFile(filesName[0]));`  
`playlist->addMedia(QUrl::fromLocalFile(filesName[1]));`  
`playlist->addMedia(QUrl::fromLocalFile(filesName[2]));`  
`playlist->addMedia(QUrl::fromLocalFile(filesName[3]));`  
`playlist->setCurrentIndex(1);`  

***

结合前面的QMediaPlayer实例进行视频文件的播放  
`player->setPlaylist(playlist);`