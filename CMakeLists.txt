# Fork patch: upstream's CMakeLists detects Arduino by a component named "arduino" and requires
# "arduinojson", but in this project they are "arduino-esp32" (managed component) and "ArduinoJson"
# (submodule). Upstream also adds -DESP32, which arduino-esp32 already defines:
#   <command-line>: warning: "ESP32" redefined
# and -fno-rtti, which isn't needed.

FILE(GLOB_RECURSE component_sources ${CMAKE_CURRENT_SOURCE_DIR}/src/*.*)

idf_component_register(SRCS ${component_sources}
                       INCLUDE_DIRS "src"
                       REQUIRES esp_http_server
                                esp_https_server
                                mbedtls
                                arduino-esp32
                                ArduinoJson
                       )
