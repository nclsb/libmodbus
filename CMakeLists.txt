cmake_minimum_required(VERSION 3.16)

project(libmodbus VERSION 3.1.11 LANGUAGES C)

configure_file(cmake/config.h.in ${PROJECT_SOURCE_DIR}/config.h)

configure_file(cmake/modbus-version.h.in ${PROJECT_SOURCE_DIR}/src/modbus-version.h)

configure_file(cmake/unit-test.h.in ${PROJECT_SOURCE_DIR}/tests/unit-test.h)

add_subdirectory(src)

#add_subdirectory(tests)