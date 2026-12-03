# ##############################################################################
# Build Soapy SDR support module for Audio Devices
# ##############################################################################
cmake_minimum_required(VERSION 2.8.12...3.10)
project(SoapyAudio CXX)

find_package(SoapySDR "0.4.0" NO_MODULE REQUIRED)

get_filename_component(_SoapySDR_ROOT "${SoapySDR_INCLUDE_DIRS}/.." ABSOLUTE)
message(STATUS "SoapySDR root directory: ${_SoapySDR_ROOT}")
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT AND NOT "${_SoapySDR_ROOT}"
                                                   STREQUAL "/usr")
    set_property(CACHE CMAKE_INSTALL_PREFIX PROPERTY VALUE ${_SoapySDR_ROOT})
endif()

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake/Modules/")
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

option(USE_HAMLIB OFF "Support hamlib for radio control functions.")

if(USE_HAMLIB)
    find_package(hamlib REQUIRED)

    if(NOT hamlib_FOUND)
        message(FATAL_ERROR "hamlib development files not found...")
    endif()

    include_directories(${hamlib_INCLUDE_DIRS})
    if(${hamlib_STATIC_FOUND})
        link_libraries(${hamlib_STATIC_LIBRARIES})
    else()
        link_libraries(${hamlib_LIBRARIES})
    endif()

    add_definitions(-DUSE_HAMLIB)
endif()

# enable c++11 features
if(CMAKE_COMPILER_IS_GNUCXX)

    # C++11 is a required language feature for this project
    include(CheckCXXCompilerFlag)
    check_cxx_compiler_flag("-std=c++11" HAS_STD_CXX11)
    if(HAS_STD_CXX11)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
    else(HAS_STD_CXX11)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x")
    endif()

    # Thread support enabled (not the same as -lpthread)
    list(APPEND AUDIO_LIBS -pthread)

    # disable warnings for unused parameters
    add_definitions(-Wno-unused-parameter)

endif(CMAKE_COMPILER_IS_GNUCXX)

if(APPLE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -Wc++11-extensions")
endif(APPLE)

# ##############################################################################
# Find RtAudio build dependencies
# ##############################################################################
set(EXTERNAL_RTAUDIO
    AUTO
    CACHE STRING "Use external RtAudio sources")
set_property(CACHE EXTERNAL_RTAUDIO PROPERTY STRINGS AUTO ON OFF)
if(EXTERNAL_RTAUDIO STREQUAL "AUTO")
    find_package(RtAudio 6.0)
elseif(EXTERNAL_RTAUDIO) # ON
    find_package(RtAudio 6.0 REQUIRED)
endif()

if(RTAUDIO_FOUND)

    set(AUDIO_LIBS ${AUDIO_LIBS} ${RTAUDIO_LIBRARIES})
    add_definitions(${RTAUDIO_DEFINITIONS})
    include_directories(${RTAUDIO_INCLUDE_DIR})

else(RTAUDIO_FOUND)

    message(STATUS "Using internal RtAudio library")
    include_directories(${CMAKE_CURRENT_SOURCE_DIR}/RtAudio)

    set(RTAUDIO_SOURCES RtAudio/RtAudio.cpp RtAudio/RtAudio.h)

    if(WIN32)
        set(USE_AUDIO_DS
            ON
            CACHE BOOL "Support DirectSound Audio")
        set(USE_AUDIO_WASAPI
            OFF
            CACHE BOOL "Support WASAPI Audio")
        # TODO: set(USE_AUDIO_ASIO OFF CACHE BOOL "Include support for ASIO
        # Audio")

        # WASAPI
        if(USE_AUDIO_WASAPI)
            add_definitions(-D__WINDOWS_WASAPI__)
            if(NOT MSVC)
                set(AUDIO_LIBS ${AUDIO_LIBS} -luuid -lksuser)
            endif(NOT MSVC)
        endif(USE_AUDIO_WASAPI)

        # DirectSound
        if(USE_AUDIO_DS)
            add_definitions(-D__WINDOWS_DS__)
            if(MSVC)
                set(AUDIO_LIBS ${AUDIO_LIBS} dsound.lib)
            else(MSVC)
                set(AUDIO_LIBS ${AUDIO_LIBS} -ldsound)
            endif(MSVC)
        endif(USE_AUDIO_DS)
    endif(WIN32)

    if(UNIX AND NOT APPLE)
        set(USE_AUDIO_PULSE
            ON
            CACHE BOOL "Support Pulse Audio")
        set(USE_AUDIO_JACK
            OFF
            CACHE BOOL "Support Jack Audio")
        set(USE_AUDIO_ALSA
            OFF
            CACHE BOOL "Support ALSA Audio")
        set(USE_AUDIO_OSS
            OFF
            CACHE BOOL "Support OSS Audio")

        if(USE_AUDIO_PULSE)
            set(AUDIO_LIBS ${AUDIO_LIBS} pulse-simple pulse)
            add_definitions(-D__LINUX_PULSE__)
        endif(USE_AUDIO_PULSE)

        if(USE_AUDIO_JACK)
            find_package(Jack)
            set(AUDIO_LIBS ${AUDIO_LIBS} ${JACK_LIBRARIES})
            add_definitions(-D__UNIX_JACK__)
            include_directories(${JACK_INCLUDE_DIRS})
        endif(USE_AUDIO_JACK)

        if(USE_AUDIO_ALSA)
            set(AUDIO_LIBS ${AUDIO_LIBS} asound)
            set(ALSA_INCLUDE_DIR
                "/usr/include"
                CACHE FILEPATH "ALSA include path")
            include_directories(${ALSA_INCLUDE_DIR})
            set(ALSA_LIB_DIR
                "/usr/lib"
                CACHE FILEPATH "ALSA lib path")
            link_directories(${ALSA_LIB_DIR})
            add_definitions(-D__LINUX_ALSA__)
        endif(USE_AUDIO_ALSA)

        if(USE_AUDIO_OSS)
            set(AUDIO_LIBS ${AUDIO_LIBS} oss)
            add_definitions(-D__LINUX_OSS__)
        endif(USE_AUDIO_OSS)
    endif(UNIX AND NOT APPLE)

    if(APPLE)
        add_definitions(-D__MACOSX_CORE__)

        find_library(COREAUDIO_LIBRARY CoreAudio)
        find_library(COREFOUNDATION_LIBRARY CoreFoundation)
        set(AUDIO_LIBS ${COREAUDIO_LIBRARY} ${COREFOUNDATION_LIBRARY}
                       ${AUDIO_LIBS})
    endif(APPLE)

endif(RTAUDIO_FOUND)

if(USE_HAMLIB)
    set(HAMLIB_SOURCES RigThread.cpp RigThread.h)
endif()

soapy_sdr_module_util(
    TARGET
        audioSupport
    SOURCES
        SoapyAudio.hpp
        Registration.cpp
        Settings.cpp
        Streaming.cpp
        ${RTAUDIO_SOURCES}
        ${HAMLIB_SOURCES}
    LIBRARIES
        ${AUDIO_LIBS}
)
