
# Removed these compile definitions
# <command-line>: warning: "ESP32" redefined
# <command-line>: note: this is the location of the previous definition

# target_compile_definitions(${COMPONENT_TARGET} PUBLIC -DESP32)
# target_compile_options(${COMPONENT_TARGET} PRIVATE -fno-rtti)

FILE(GLOB_RECURSE component_sources ${CMAKE_CURRENT_SOURCE_DIR}/src/*.*)

idf_component_register(SRCS ${component_sources}
                       INCLUDE_DIRS "src"
                       REQUIRES esp_http_server
                                esp_https_server
                                arduino-esp32
                                ArduinoJson
                                UrlEncode
                       )
