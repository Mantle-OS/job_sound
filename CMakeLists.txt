cmake_minimum_required(VERSION 3.25)
project(JobSound
    VERSION 0.0.1
    LANGUAGES CXX
)

option(BUILD_SHARED_LIBS "Build shared libraries" ON)
option(BUILD_TESTS "Build Job Sound Tests" ON)

include(CheckCXXCompilerFlag)
include(CheckSourceCompiles)
include(GenerateExportHeader)
include(GNUInstallDirs)
include(CheckIPOSupported)
include(CMakePackageConfigHelpers)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

check_ipo_supported(RESULT has_ipo OUTPUT output)
if(has_ipo)
    message(STATUS "IPO/LTO is supported: enabling")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
else()
    message(WARNING "IPO/LTO is not supported: ${output}")
endif()

# [dependencies]
find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)

if(NOT TARGET Job::Core)
    find_package(JobCore CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Threads)
    find_package(JobThreads CONFIG REQUIRED)
endif()

# [audio backends]
pkg_check_modules(LibAlsa        REQUIRED IMPORTED_TARGET alsa)
pkg_check_modules(LibSPA         REQUIRED IMPORTED_TARGET libspa-0.2)
pkg_check_modules(LibPipewire    REQUIRED IMPORTED_TARGET libpipewire-0.3)
pkg_check_modules(LibWirePlumber REQUIRED IMPORTED_TARGET wireplumber-0.5)

# [audio codecs]
pkg_check_modules(LibOpus        REQUIRED IMPORTED_TARGET opus)
pkg_check_modules(LibFLAC        REQUIRED IMPORTED_TARGET flac)
pkg_check_modules(LibOgg         REQUIRED IMPORTED_TARGET ogg)
pkg_check_modules(LibVorbis      REQUIRED IMPORTED_TARGET vorbis vorbisenc vorbisfile)
pkg_check_modules(LibWavPack              IMPORTED_TARGET wavpack)

add_subdirectory(libs)
# add_subdirectory(apps)

if(BUILD_TESTS)
    find_package(Catch2 3 CONFIG REQUIRED)
    enable_testing()
    add_subdirectory(tests)
endif()