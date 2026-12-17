cmake_minimum_required(VERSION 3.16)
project(NepHotel)

add_executable(NepHotel
    Main.cpp
    Src/WebHost/Host.cpp
    Src/DataBase/Tables.cpp
    Src/DataBase/DataBase.cpp
    Src/DataBase/Query.cpp
    Src/Encryption/EncryptionManager.cpp
    Src/UUID.cpp
)

set_target_properties(NepHotel PROPERTIES
    CXX_STANDARD 23
    CXX_STANDARD_REQUIRED ON
)

find_package(OpenSSL REQUIRED)
find_package(PostgreSQL REQUIRED)

set(ASIO_INCLUDE_DIR
    "Libs/Asio/include")

set(SODIUM_DISABLE_TESTS ON)
# Disable tests before making available
target_include_directories(
    NepHotel PRIVATE
    Libs/Asio/include
    Libs/Crow/include
    Libs/Libpqxx/include/
    Libs/LibSodium/libsodium/src/libsodium/include/sodium
    Src/
    Src/PCH/
    Libs/JwtCpp/include
)

add_subdirectory("Libs/Crow/")
add_subdirectory("Libs/Libpqxx/")
add_subdirectory("Libs/LibSodium/")

# Linux: no kernel32/ws2_32/iphlpapi/mswsock needed
target_link_libraries(NepHotel
    Crow
    pthread
    OpenSSL::Crypto
    OpenSSL::SSL
    pqxx
    PostgreSQL::PostgreSQL
    stdc++exp
    sodium
)

target_precompile_headers(NepHotel PRIVATE Src/PCH/PCH.h)
