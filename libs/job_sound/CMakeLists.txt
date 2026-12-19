cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_Sound
    VERSION 0.1
    DESCRIPTION "Sound Lib for Joseph's Odd Builder"
    LANGUAGES CXX C
)

set(JOBSOUND_BACKEND_ALSA_HEADERS
    backends/alsa/alsa_playback_thread.h
    backends/alsa/alsa_sound_card.h
    backends/alsa/alsa_control.h
    backends/alsa/alsa_device.h
    backends/alsa/alsa_capture_thread.h
    backends/alsa/alsa_mixer.h
    backends/alsa/alsa_manager.h
)

set(JOBSOUND_BACKEND_PIPEWIRE_HEADERS
    backends/pipewire/pipewire_tone_source.h
    backends/pipewire/pipewire_graph_node.h
    backends/pipewire/pipewire_graph_adapter.h
    backends/pipewire/pipewire_stream.h
    backends/pipewire/pipewire_device.h
    backends/pipewire/pipewire_manager.h

    backends/pipewire/pipewire_port.h
    backends/pipewire/pipewire_link.h
    backends/pipewire/pipewire_graph_linker.h
    backends/pipewire/pipewire_link_layer.h
)

set(JOBSOUND_DSP_HEADERS
    dsp/virtual_eq_band.h
    dsp/equalizerbank.h
    dsp/biquad_eq_31band.h
    dsp/virtual_eq_processor.h
    dsp/fft_analyzer.h
    dsp/virtual_mixer_channel.h

    dsp/audio_effects.h
    dsp/overdrive_effect.h
    dsp/flanger_effect.h
    dsp/chorus_effect.h
    dsp/delay_effect.h
    dsp/compressor_effect.h
    dsp/reverb_effect.h
    dsp/tremolo_effect.h
    dsp/bitcrusher_effect.h
    dsp/phaser_effect.h
    dsp/noise_gate_effect.h
    dsp/envelope_filter_effect.h
    dsp/wah_effect.h
    dsp/ring_modulator_effect.h
    dsp/audio_effect_factory.h

    dsp/dsp_manager.h
)

set(JOBSOUND_MIDI_HEADERS
    # midi/midi_router.h
    # midi/midi_manager.h
    # midi/midi_event.h
)

set(JOBSOUND_CODECS_HEADERS
    codecs/audio_codec_params.h
    codecs/audio_decoder.h
    codecs/audio_encoder.h
    codecs/audio_packet.h
)

set(JOBSOUND_CODECS_PCM_HEADERS
    codecs/pcm/wav_reader.h
    codecs/pcm/wav_writer.h
)

set(JOBSOUND_CODECS_OPUS_HEADERS
    codecs/opus/opus_decoder.h
    codecs/opus/opus_encoder.h
)

set(JOBSOUND_CODECS_FLAC_HEADERS
    codecs/flac/flac_decoder.h
    codecs/flac/flac_encoder.h
)

set(JOBSOUND_BACKEND_ALSA_SOURCES
    backends/alsa/alsa_manager.cpp
    backends/alsa/alsa_playback_thread.cpp
    backends/alsa/alsa_sound_card.cpp
    backends/alsa/alsa_control.cpp
    backends/alsa/alsa_device.cpp
    backends/alsa/alsa_capture_thread.cpp
    backends/alsa/alsa-mixer.cpp
)

set(JOBSOUND_BACKEND_PIPEWIRE_SOURCES
    backends/pipewire/pipewire_tone_source.cpp
    backends/pipewire/pipewire_stream.cpp
    backends/pipewire/pipewire_graph_node.cpp

    backends/pipewire/pipewire_link_layer.cpp
    backends/pipewire/pipewire_graph_adapter.cpp
)

set(JOBSOUND_DSP_SOURCES
    dsp/audio_effect_factory.cpp
    dsp/dsp_manager.cpp
)

set(JOBSOUND_MIDI_SOURCES
    # midi/midi_router.cpp
    # midi/midi_manager.cpp
    # midi/midi_event.cpp
)

set(JOBSOUND_CODECS_SOURCES
)

set(JOBSOUND_CODECS_PCM_SOURCES
    codecs/pcm/wav_reader.cpp
    codecs/pcm/wav_writer.cpp
)

set(JOBSOUND_CODECS_OPUS_SOURCES
    codecs/opus/opus_decoder.cpp
    codecs/opus/opus_encoder.cpp
)

set(JOBSOUND_CODECS_FLAC_SOURCES
    codecs/flac/flac_decoder.cpp
    codecs/flac/flac_encoder.cpp
)

set(JOBSOUND_COMPILE_THIS
    ${JOBSOUND_BACKEND_ALSA_HEADERS}        ${JOBSOUND_BACKEND_ALSA_SOURCES}
    ${JOBSOUND_BACKEND_PIPEWIRE_HEADERS}    ${JOBSOUND_BACKEND_PIPEWIRE_SOURCES}
    ${JOBSOUND_DSP_HEADERS}                 ${JOBSOUND_DSP_SOURCES}
    # ${JOBSOUND_MIDI_HEADERS}              ${JOBSOUND_MIDI_SOURCES}
    ${JOBSOUND_CODECS_HEADERS}              ${JOBSOUND_CODECS_SOURCES}
    ${JOBSOUND_CODECS_PCM_HEADERS}          ${JOBSOUND_CODECS_PCM_SOURCES}
    ${JOBSOUND_CODECS_OPUS_HEADERS}         ${JOBSOUND_CODECS_OPUS_SOURCES}
    ${JOBSOUND_CODECS_FLAC_HEADERS}         ${JOBSOUND_CODECS_FLAC_SOURCES}
)

set(JOBSOUND_EXPORT ${CMAKE_CURRENT_BINARY_DIR}/jobsound_export.h)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Sound SHARED ${JOBSOUND_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Sound STATIC ${JOBSOUND_COMPILE_THIS})
    target_compile_definitions(JosephsOddBuilder_Sound PUBLIC JOBSOUND_STATIC_DEFINE)
endif()
add_library(Job::Sound ALIAS JosephsOddBuilder_Sound)

generate_export_header(JosephsOddBuilder_Sound
    BASE_NAME JOBSOUND
    EXPORT_FILE_NAME "${JOBSOUND_EXPORT}"
)

target_compile_options(JosephsOddBuilder_Sound PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Sound PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_Sound PROPERTIES
    EXPORT_NAME Sound
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobSound"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

target_include_directories(JosephsOddBuilder_Sound PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/backends/alsa>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/backends/alsa>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/backends/pipewire>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/backends/pipewire>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/dsp>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/dsp>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/codecs>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/codecs/pcm>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/pcm>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/codecs/opus>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/opus>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/codecs/flac>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/flac>

    ## export file
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

if(JOBSOUND_MIDI_HEADERS)
    target_include_directories(JosephsOddBuilder_Sound PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/midi>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_sound/midi>
    )
endif()

target_link_libraries(JosephsOddBuilder_Sound PRIVATE
    Threads::Threads
    atomic
    Job::Core
    Job::Threads
    PkgConfig::LibAlsa
    PkgConfig::LibSPA
    PkgConfig::LibPipewire
    PkgConfig::LibWirePlumber
    PkgConfig::LibOpus
    PkgConfig::LibFLAC
    PkgConfig::LibOgg
    PkgConfig::LibVorbis
)

# [optional codecs]
set(JOBSOUND_HAS_WAVPACK OFF)
if(LibWavPack_FOUND)
    set(JOBSOUND_HAS_WAVPACK ON)
    target_compile_definitions(JosephsOddBuilder_Sound PUBLIC JOB_HAS_WAVPACK=1)
    target_link_libraries(JosephsOddBuilder_Sound PRIVATE PkgConfig::LibWavPack)
endif()

install(TARGETS JosephsOddBuilder_Sound
    EXPORT JobSoundTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound
)

install(FILES ${JOBSOUND_EXPORT}                  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound)
install(FILES ${JOBSOUND_BACKEND_ALSA_HEADERS}     DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/backends/alsa)
install(FILES ${JOBSOUND_BACKEND_PIPEWIRE_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/backends/pipewire)
install(FILES ${JOBSOUND_DSP_HEADERS}              DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/dsp)
install(FILES ${JOBSOUND_CODECS_HEADERS}           DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs)
install(FILES ${JOBSOUND_CODECS_PCM_HEADERS}       DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/pcm)
install(FILES ${JOBSOUND_CODECS_OPUS_HEADERS}      DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/opus)
install(FILES ${JOBSOUND_CODECS_FLAC_HEADERS}      DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/codecs/flac)

if(JOBSOUND_MIDI_HEADERS)
    install(FILES ${JOBSOUND_MIDI_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_sound/midi)
endif()

# [pkgconfig]
set(JOBSOUND_PC_CFLAGS "")
set(JOBSOUND_PC_WAVPACK "")

if(NOT BUILD_SHARED_LIBS)
    string(APPEND JOBSOUND_PC_CFLAGS " -DJOBSOUND_STATIC_DEFINE")
endif()

if(JOBSOUND_HAS_WAVPACK)
    set(JOBSOUND_PC_WAVPACK "wavpack")
    string(APPEND JOBSOUND_PC_CFLAGS " -DJOB_HAS_WAVPACK=1")
endif()

if(JOBSOUND_MIDI_HEADERS)
    string(APPEND JOBSOUND_PC_CFLAGS " -I\${includedir}/midi")
endif()

set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobSound.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobSound.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBSOUND_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobSound)

install(EXPORT JobSoundTargets
    FILE JobSoundTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBSOUND_CMAKE_INSTALL}"
)

set(JOBSOUND_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobSoundConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBSOUND_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBSOUND_VERSION_FILE} DESTINATION ${JOBSOUND_CMAKE_INSTALL})

set(JOBSOUND_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobSoundConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobSoundConfig.cmake.in"
    "${JOBSOUND_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBSOUND_CMAKE_INSTALL}"
)
install(FILES ${JOBSOUND_CONFIG_FILE} DESTINATION ${JOBSOUND_CMAKE_INSTALL})