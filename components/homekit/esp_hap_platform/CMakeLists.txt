set(srcs src/esp_mfi_aes.c src/esp_mfi_base64.c src/esp_mfi_rand.c src/esp_mfi_sha.c src/hap_platform_httpd.c src/hap_platform_keystore.c src/hap_platform_memory.c src/hap_platform_os.c)

if(NOT CONFIG_IDF_TARGET_ESP8266)
    list(APPEND srcs src/esp_mfi_i2c.c)
endif()

if("${IDF_VERSION_MAJOR}.${IDF_VERSION_MINOR}" VERSION_GREATER_EQUAL "5.0")
    list(APPEND priv_req driver)
endif()

idf_component_register(SRCS ${srcs}
                        INCLUDE_DIRS "include"
                        REQUIRES esp_http_server
                        PRIV_REQUIRES ${priv_req} mbedtls nvs_flash mdns esp_hap_core)

# mbedtls 4.x (ESP-IDF v6) moved the symmetric-crypto headers (aes.h,
# sha1.h, sha256.h, sha512.h) under a private include tree that the
# mbedtls component does not export. Pull the path from the component
# itself instead of hardcoding it, so this works regardless of where
# ESP-IDF is installed.
idf_component_get_property(mbedtls_dir mbedtls COMPONENT_DIR)
set(mbedtls_builtin_inc "${mbedtls_dir}/mbedtls/tf-psa-crypto/drivers/builtin/include")
if(EXISTS "${mbedtls_builtin_inc}/mbedtls/private/aes.h")
    target_include_directories(${COMPONENT_LIB} PRIVATE "${mbedtls_builtin_inc}")
endif()
component_compile_options(-Wno-unused-function)
