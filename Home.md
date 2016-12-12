**Experimental Car profile template**

* ~~Beware of lack of [turning restrictions](https://github.com/poutnikl/Car-Profile/wiki/Turning-restrictions-issue), given by current BRouter design.~~  Turn restriction implemented in BRouter 1.4.8 ( with RD5 data 14-NOV-2016 or newer ). No change needed for car profiles. Bicycle profile need it turn on explicitly. Be aware of still marked as incomplete.

* The most important profiles are published at [Brouter profiles repository](https://github.com/poutnikl/Brouter-profiles) in ZIP/7z archives.
* The full list of generated Car profiles is published in zip/7z archives at [Car profile template repository](https://github.com/poutnikl/Car-Profile).

* Otherwise follow the general [Guide for getting profiles](https://github.com/poutnikl/Brouter-profiles/wiki/Getting-profiles).

* If you are not satisfied with pre-generated ready to use profiles, you may want to design your own fine tuned version, using the modification table below.

* See also [Brouter-profiles](https://github.com/poutnikl/Brouter-profiles) and [Brouter profiles Wiki](https://github.com/poutnikl/Brouter-profiles/wiki)

* List below is under construction, not reflecting fully the profile packages

|Profile name(segment) |Related settings                |Comment                                              |
|----------------------|--------------------------------|-----------------------------------------------------|
|Car-Fast              |`assign drivestyle 3`            |Profile tries to suggest fastest routeto this profile|
|Car-FastEco           |`assign drivestyle 2` (default) |Trade-off between time and fuel spent.Recommended     |
|Car-Eco               |`assign drivestyle 1`             |Sacrifies speed for saving fuel. It may be slow.|
|Car-Short             |`assign drivestyle 0`             |Shortest rout useful for technical emergency only|
|   -TollFree          |`assign avoid_toll 1`             |Avoids paid motorways, boothes and bridges           |
|   -NoMotorway        |`assign avoid_motorways  1`       |Avoid motorways / motorroads                         |
|   -NoUnpaved         |`assign road_restriction 2`       |Avoids unpaved ways ( by default just penalizes them |
|   -NoMinorRoads      |`assign road_restriction 3`       |Long distances - accepts main and urban roads   |
|   -TertiaryRoads     |`assign road_restriction 4`       |Long distances - accepts mainroad network - 1 pass only|
|   -SecondaryRoads    |`assign road_restriction 5`      |Long distances - accepts secondaries or better- - 1 pass only    |
|   -PrimaryRoads      |`assign road_restriction 6`      |Long distances - accepts primaries or better- - 1 pass only |
|   -Whatever          |Any of above                    |The style/toll/restriction changes can be combined   |


