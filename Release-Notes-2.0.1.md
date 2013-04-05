This is a bugfix release which fixes the following issues:

* delete outdated entries from location_area_country
* allow OSM node IDs larger than 2^31

This new version is required for importing any OSM data created after 09/02/13.
If you have an existing installation of a Nominatim database, the new version is needed only if you are running regular updates. Static installations are not affected.

In order to update an existing installation of Nominatim, follow these steps:

1. Download and compile Nominatim 2.0.1.
2. Copy your old settings (`settings/local.php`, `settings/configuration.txt` and `settings/state.txt`)
3. Install the new code into your postgres database by running:

        ./utils/setup.php --create-functions --enable-diff-updates --create-partition-functions

Please note that this only works if your database is already ready for 64 bit IDs. To check that print the version of your osm2pgsql:

    me@home > cd nominatim
    me@home > ./osm2pgsql/osm2pgsql
    osm2pgsql SVN version 0.81.0 (64bit id space)

It should say `64bit id space` as above. If it says `32bit id space`, then you need to reimport your database from scratch.