==design==
* make a rest request to a geocoding server
* put the response into a listview model
* once selected, fly there

geocoding is the name for going from place name -> lat / long

not all services allow for autocompletion (i.e., osm Nominatim does not)

== service providers ==
* [https://github.com/osmnames/osmnames osmnames] (free, but needs setup)
* [https://positionstack.com/ positionstack] (paid, needs registration, free for small number of requests)
* [https://developers.google.com/maps/documentation/geocoding google api]
* [https://wiki.openstreetmap.org/wiki/Nominatim nominatim] (osm, no auto completion, but links to several others. nominatim might be usable for a demo)
* [https://es.locationiq.com/demo#autocomplete locationiq] (commercial, but def autocomplete, and seems to be a nice api. maybe better for demo)
