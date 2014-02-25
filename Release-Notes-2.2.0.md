This release mainly fixes some compatibility issues with postgis 2. It also contains smaller improvements of update handling and for displaying of postcodes.

### Upgrading from older versions

Users of Nominatim 2.1 may update their software to the latest release by following these steps:

1. Download and compile Nominatim 2.2.0.
2. Copy your old settings (`settings/local.php`, `settings/configuration.txt` and `settings/state.txt`)
3. If your database uses a postgis version older than 2.1, it needs to be adapted with the following command:

        psql -d nominatim -c 'ALTER FUNCTION st_line_interpolate_point(geometry, double precision) RENAME TO ST_LineInterpolatePoint'

4. Install the new code into your postgres database by running:

        ./utils/setup.php --create-functions --enable-diff-updates --create-partition-functions

**This release is not compatible with databases created with Nominatim 2.0.1 or older. To update from these releases the database must be reimported.**

### Adding UK postcodes

Nominatim can use a list of externally provided postcodes for the UK. This table was not imported correctly with newer versions of postgis, which occasionally may cause internal server errors. Your installation is affected if the table `gb_postcode` is missing. In that case, run the following command on your existing database:

    psql -d nominatim -f data/gb_postcode_table.sql

If you also wish to import the data for the table, you need to download it from nominatim.org:

    wget -O data/gb_postcode_data.sql.gz http://www.nominatim.org/data/gb_postcode_data.sql.gz
    zcat data/gb_postcode_data.sql.gz | psql -d nominatim

_These commands are safe to use on any Nominatim release._