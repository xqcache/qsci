cmake_minimum_required(VERSION 3.20.0)

project(qscintilla2_qt VERSION 2.14.0 LANGUAGES CXX)

set(CMAKE_AUTOMOC ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Widgets)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets PrintSupport)

set(TARGET_NAME ${PROJECT_NAME}${QT_VERSION_MAJOR})
add_library(${TARGET_NAME} SHARED)

file(GLOB PRIVATE_SOURCES
    "src/*.h"
    "src/*.cpp"
    "src/Qsci/*.h"
    "scintilla/include/*.h"
    "scintilla/lexers/*.cpp"
    "scintilla/lexlib/*.h"
    "scintilla/lexlib/*.cpp"
    "scintilla/src/*.h"
    "scintilla/src/*.cpp"
)

target_sources(${TARGET_NAME} PRIVATE ${PRIVATE_SOURCES})
target_link_libraries(${TARGET_NAME} PUBLIC
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::PrintSupport
)

target_include_directories(${TARGET_NAME} PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/scintilla/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/scintilla/src>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/scintilla/lexlib>

    $<INSTALL_INTERFACE:include/scintilla/include>
    $<INSTALL_INTERFACE:include/scintilla/src>
    $<INSTALL_INTERFACE:include/scintilla/lexlib>
)

target_compile_definitions(${TARGET_NAME} PRIVATE QSCINTILLA_MAKE_DLL INTERFACE $<INSTALL_INTERFACE:QSCINTILLA_DLL>)

target_compile_definitions(${TARGET_NAME} PUBLIC SCINTILLA_QT SCI_LEXER INCLUDE_DEPRECATED_FEATURES)

get_target_property(TARGET_LIBRARY_TYPE ${TARGET_NAME} TYPE)

if(TARGET_LIBRARY_TYPE STREQUAL "STATIC_LIBRARY")
    target_compile_definitions(${TARGET_NAME} PUBLIC QSCINTILLA_BUILD_STAITC)
else()
    target_compile_definitions(${TARGET_NAME} PUBLIC QSCINTILLA_MAKE_DLL)
endif()

if(QSCI_INSTALL)
    include(GNUInstallDirs)
    install(TARGETS ${TARGET_NAME} EXPORT ${TARGET_NAME}Targets DESTINATION)

    get_target_property(_header_files ${TARGET_NAME} SOURCES)
    list(FILTER _header_files INCLUDE REGEX ".*\\.h$")

    install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/src/Qsci TYPE INCLUDE FILES_MATCHING PATTERN "*.h")
endif()