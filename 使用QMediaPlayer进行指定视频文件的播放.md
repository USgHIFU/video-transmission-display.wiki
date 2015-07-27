**QMediaPlayer**

流程：通过QGraphicsVideoItem实例实现视频输出，将item放入QGraphicsScene实例，并在QGraphicsView实例中显示该视频。

`QMediaPlayer* player = new QMediaPlayer；`

`QGraphicsVideoItem* item = new QGraphicsVideoItem;`

`player->setVideoOutput(item);`

`QString fileName("a.wmv");`

`player->setMedia(QUrl::fromLocalFile(fileName));`

`QGraphicsScene* scene = new QGraphicsScene;`

`scene->addItem(item);`

`QGraphicsView* view = new QGraphicsView;`

`view->setScene(scene);`