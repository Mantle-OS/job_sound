cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_BENCHMARKS "Build and run benchmarks (Release only)" ON)

add_executable(test_job_sound
    ../transient_test_file.h
    main.cpp
    test_dsp.cpp
    test_models.cpp
    test_alsa.cpp
    test_pipewire.cpp
    test_audio_pipeline.cpp
    test_codecs.cpp
)

if(CMAKE_BUILD_TYPE STREQUAL "Release" AND JOB_TEST_BENCHMARKS)
    message(STATUS "Building benchmarks into tests")
    target_compile_definitions(test_job_sound PRIVATE JOB_TEST_BENCHMARKS)
elseif(JOB_TEST_BENCHMARKS)
    message(STATUS "Benchmarks require a Release build")
else()
    message(STATUS "Benchmarks disabled")
endif()

target_compile_options(test_job_sound PRIVATE
    -freflection
    -fcontracts
)

target_link_options(test_job_sound PRIVATE
    -fcontracts
)

set_target_properties(test_job_sound PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_sound PRIVATE
    Catch2::Catch2WithMain
    Threads::Threads
    atomic
    Job::Threads
    Job::Core
    Job::Sound

    PkgConfig::LibAlsa
    PkgConfig::LibSPA
    PkgConfig::LibPipewire
    PkgConfig::LibWirePlumber
    PkgConfig::LibOpus
    PkgConfig::LibFLAC
    PkgConfig::LibOgg
    PkgConfig::LibVorbis
)

if(LibWavPack_FOUND)
    target_link_libraries(test_job_sound PRIVATE PkgConfig::LibWavPack)
endif()

add_test(NAME job_sound COMMAND test_job_sound)