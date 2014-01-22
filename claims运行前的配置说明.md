Claims中有以下环境变量需要配置：

**1. IP**

Claims实例在运行需要指定IP，在配置文件config中制定，此文件位于/home/imdb/*/config

**2. 端口范围**

Claims实例在运行需要指定port，在配置文件config中制定，此文件位于/home/imdb/*/coor.conf

**3. Coordinate的ip和端口**

Coordinate的ip和端口其实是mater的ip和端口
配置文件位于/home/imdb/*/coor.conf


**4. 数据路径**

数据路径在 Debug.h中制定，默认的位置为/home/imdb/data/wangli/

**5. 配置文件的读取路径**

在Debug.h中制定配置文件config和coor.conf的路径

