cmake_minimum_required(VERSION 3.16)

project(libmodbus VERSION 3.1.11 LANGUAGES C)

configure_file(cmake/config.h.in config.h)

configure_file(cmake/modbus-version.h.in modbus-version.h)

configure_file(cmake/unit-test.h.in unit-test.h)

add_subdirectory(src)

#add_subdirectory(tests)