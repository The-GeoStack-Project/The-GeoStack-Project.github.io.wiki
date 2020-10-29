**GeoStack - Known issues**


20201029Thursday: Release PGSQL v13 breaks OSM2PGSQL installation!

- As of 29-10-2020 PostgreSQL version 13 was released. The newer version of PostgreSQL is not recognized when running "cmake" to build the  OSM2PGSQL files. The following error occurs when running installation script 7 or when running the "cmake" command described on page 109 in the cookbook: "Creating the GeoStack Course VM":
`
CMake Error at /usr/share/cmake-3.18/Modules/FindPackageHandleStandardArgs.cmake:165 (message):
  Could NOT find PostgreSQL (missing: PostgreSQL_TYPE_INCLUDE_DIR) (found
  version "13.0")
`


