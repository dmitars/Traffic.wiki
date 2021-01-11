We picked this region to analyze the traffic:

![](https://github.com/dmitars/Traffic/blob/master/img/yandex_map.jpg)

After removing secondary roads and buildings the region looks like this (the `.osm` file):

![](https://github.com/dmitars/Traffic/blob/master/img/osm_map.png)

Here is the corresponding `world.wbt` file:

![](https://github.com/dmitars/Traffic/blob/master/img/wbt_map.png)

There are some screenshots with crossroads and traffic jams generated with parameters described below:

![](https://github.com/dmitars/Traffic/blob/master/img/crossroad_1.png)

![](https://github.com/dmitars/Traffic/blob/master/img/crossroad_2.png)

![](https://github.com/dmitars/Traffic/blob/master/img/traffic_jam_1.png)

![](https://github.com/dmitars/Traffic/blob/master/img/traffic_jam_2.png)

By varying the number of machines the following results were obtained:

![](https://github.com/dmitars/Traffic/blob/master/img/graphic.png)

A four-minute interval was considered. Using the graph above we observe that if number of cars is more then 100 then we have problems with traffic jams. Using the sources given below one can calculate that without metro line in this region more than 200 cars can move during the rush hour; hence we conclude that the traffic scheme was already almost unable to cope with the traffic.

Data used for the configuration of traffic lights:
https://rep.bntu.by/bitstream/handle/data/23560/Tekhnicheskie_sredstva_organizacii_dorozhnogo_dvizheniya_praktikum.pdf

Sources for calculations:
* https://news.tut.by/society/595081.html 
* https://citydog.by/post/zaden_gai/
* https://minsknews.by/posle-stantsii-profsoyuznoy-tonnel-peresechet-svisloch-kakie-slozhnosti-zhdut-metrostroiteley-na-3-y-linii/

