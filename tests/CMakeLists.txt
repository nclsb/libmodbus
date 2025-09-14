add_executable(unit-test-server unit-test-server.c)

target_include_directories(unit-test-server PRIVATE ${CMAKE_BINARY_DIR} ${CMAKE_SOURCE_DIR}/src)