cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_BENCHMARKS "Build and run benchmarks (Release only)" ON)

add_executable(test_job_uart
    main.cpp
    test_serial_settings.cpp
    test_serial_info.cpp
    test_serial_manager.cpp
)

if(CMAKE_BUILD_TYPE STREQUAL "Release" AND JOB_TEST_BENCHMARKS)
    message(STATUS "Building benchmarks into tests")
    target_compile_definitions(test_job_uart PRIVATE JOB_TEST_BENCHMARKS)
elseif(JOB_TEST_BENCHMARKS)
    message(STATUS "Benchmarks require a Release build")
else()
    message(STATUS "Benchmarks disabled")
endif()

target_compile_options(test_job_uart PRIVATE
    -freflection
    -fcontracts
)

target_link_options(test_job_uart PRIVATE
    -fcontracts
)

set_target_properties(test_job_uart PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_uart PRIVATE
    Catch2::Catch2WithMain
    Threads::Threads
    PkgConfig::LibUdev
    Job::Threads
    Job::IO
    Job::Uart
)

add_test(NAME job_uart COMMAND test_job_uart)