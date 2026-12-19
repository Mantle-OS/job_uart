cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_Uart
    VERSION 0.1
    DESCRIPTION "Uart abstraction layer for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBUART_SOURCES
    serial_info.cpp
    serial_io.cpp
    serial_manager.cpp
    serial_settings.cpp
    udev_monitor_thread.cpp
)

set(JOBUART_HEADERS
    serial_info.h
    serial_io.h
    serial_manager.h
    serial_settings.h
    udev_monitor_thread.h
)

set(JOBUART_COMPILE_THIS
    ${JOBUART_HEADERS}
    ${JOBUART_SOURCES}
)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Uart SHARED ${JOBUART_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Uart STATIC ${JOBUART_COMPILE_THIS})
endif()
add_library(Job::Uart ALIAS JosephsOddBuilder_Uart)

target_compile_options(JosephsOddBuilder_Uart PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Uart PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_Uart PROPERTIES
    EXPORT_NAME Uart
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobUart"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(JosephsOddBuilder_Uart PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_uart>
)

target_link_libraries(JosephsOddBuilder_Uart PRIVATE
    PkgConfig::LibUdev
    Job::Core
    Job::IO
    Job::Threads
)

install(TARGETS JosephsOddBuilder_Uart
    EXPORT JobUartTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ${JOBUART_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_uart)

# [pkgconfig]
set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobUart.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobUart.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBUART_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobUart)

install(EXPORT JobUartTargets
    FILE JobUartTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBUART_CMAKE_INSTALL}"
)

set(JOBUART_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobUartConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBUART_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBUART_VERSION_FILE} DESTINATION ${JOBUART_CMAKE_INSTALL})

set(JOBUART_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobUartConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobUartConfig.cmake.in"
    "${JOBUART_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBUART_CMAKE_INSTALL}"
)
install(FILES ${JOBUART_CONFIG_FILE} DESTINATION ${JOBUART_CMAKE_INSTALL})

# CHECKPOINT: v1