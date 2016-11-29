# GeoSpatial

For the geo-spatial component of the demo, the topic structure will look like:

`GEO/<LAT>/<LON>/USER/<Unique_username>`

Where:  
LAT = `[_-]xx.xxxxxx`  
LON = `[_-]yyy.yyyyyy`

Note: "_" denotes positive, "-" denotes negative. Zero-pad the coordinates to ensure latitude has exactly 2 digits, longitude has exactly 3 digits.  Both must have exactly 6 digits after the decimal.

e.g. lat = _23.193712 (23.2°N)  
e.g. lon = -032.02310 (32°S)


# Custom topics

If you wish to publish messages on your own custom topic, please prefix your topic hierarchy with you username, in order to separate it logically from other users of the global VPN.
