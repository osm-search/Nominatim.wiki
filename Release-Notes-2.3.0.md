This release adds support for waterway relations and improves displaying of postcodes in addresses. There are also many bugfixes and quite a few improvements to result ordering.

### Upgrading from older versions

Users of Nominatim 2.1 or later may update their software to the latest release by following these steps:

1. Download and compile Nominatim 2.3.0.
2. Copy your old settings (`settings/local.php`, `settings/configuration.txt` and `settings/state.txt`)
3. When upgrading from Nominatim 2.1 and if your database uses a postgis version older than 2.1, it needs to be adapted with the following command:

        psql -d nominatim -c 'ALTER FUNCTION st_line_interpolate_point(geometry, double precision) RENAME TO ST_LineInterpolatePoint'

4. Install the new code into your postgres database by running:

        ./utils/setup.php --create-functions --enable-diff-updates --create-partition-functions

**This release is not compatible with databases created with Nominatim 2.0.1 or older. To update from these releases the database must be reimported.**