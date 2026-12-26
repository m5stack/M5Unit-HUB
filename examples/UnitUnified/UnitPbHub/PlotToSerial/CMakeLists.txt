# ESP-IDF project for the UnitPbHub PlotToSerial example (M5Unit-HUB).
# Build: idf.py set-target <esp32|esp32s3|...> && idf.py build
cmake_minimum_required(VERSION 3.16.0)
# Shared ESP-IDF defaults for all UnitUnified examples (CPU / tick / stack / core / flash / PSRAM).
set(SDKCONFIG_DEFAULTS "${CMAKE_CURRENT_LIST_DIR}/../../common/sdkconfig.defaults")
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
# esp32p4: the board (-DM5_BOARD=tab5 / corep4x) adds its settings (see common/m5_board.cmake)
include(${CMAKE_CURRENT_LIST_DIR}/../../common/m5_board.cmake)
# M5 log level (E=1 / W=2 / I=3 / D=4 / V=5) for all components.
# M5_LOG_LEVEL drives M5Utility lib logs (incl. the unit internals); CORE_DEBUG_LEVEL is the
# fallback and also covers M5GFX/M5Unified. NOTE: if NDEBUG is defined (assertions disabled),
# M5Utility logs are forced OFF regardless of these. Use 5 to see begin()/I2C internals.
idf_build_set_property(COMPILE_OPTIONS "-DM5_LOG_LEVEL=3" "-DCORE_DEBUG_LEVEL=3" APPEND)
project(unitpbhub-plottoserial)
