add_library(modbus modbus.c modbus-tcp.c modbus-rtu.c modbus-data.c)

target_include_directories(modbus PRIVATE ${PROJECT_SOURCE_DIR} PUBLIC "./")