cmake_minimum_required(VERSION 3.23)
project(pbkdf2 VERSION ${PBKDF2_PROJECT_VERSION} LANGUAGES CXX)

include(GNUInstallDirs)

find_package(nlohmann_json REQUIRED)
find_package(CLI11 REQUIRED)
find_package(OpenSSL REQUIRED)

add_library(pbkdf2 src/pbkdf2.cxx)

target_sources(pbkdf2 PUBLIC
    FILE_SET HEADERS
    BASE_DIRS include
    FILES
        include/pbkdf2.hpp
        include/pbkdf2/compatibility.hpp
)

target_link_libraries(pbkdf2 PRIVATE OpenSSL::Crypto)

target_compile_definitions(pbkdf2 PUBLIC
    PBKDF2_VERSION="${PROJECT_VERSION}"
    $<$<NOT:$<BOOL:${BUILD_SHARED_LIBS}>>:PBKDF2_STATIC>
)

install(TARGETS pbkdf2
    FILE_SET HEADERS
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

add_executable(derive_key
    src/main.cxx
    src/app_arguments.cxx
    src/hex.cxx
    src/app_arguments.hpp
    src/hex.hpp
)

target_link_libraries(derive_key PRIVATE
    pbkdf2
    nlohmann_json::nlohmann_json
    CLI11::CLI11
)

install(TARGETS derive_key
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)