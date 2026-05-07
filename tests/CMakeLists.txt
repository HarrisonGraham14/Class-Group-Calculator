add_executable(cgtests)

target_link_libraries(cgtests
    PRIVATE
        cglib
)

target_include_directories(cgtests 
    PRIVATE 
        .
)

target_sources(cgtests 
    PRIVATE
        test_main.cpp
)

add_test(NAME TEST_ALL COMMAND cgtests)