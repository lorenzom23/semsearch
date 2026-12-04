cmake_minimum_required(VERSION 3.20)
project(semsearch CXX)

# C++20
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Build Release
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

include(FetchContent)

# ONNX Runtime (from NuGet)
FetchContent_Declare(
    onnxruntime
    URL https://www.nuget.org/api/v2/package/Microsoft.ML.OnnxRuntime/1.31.1
    DOWNLOAD_NAME onnxruntime.zip
)
FetchContent_MakeAvailable(onnxruntime)
set(ONNXRUNTIME_ROOT ${onnxruntime_SOURCE_DIR})
set(ONNXRUNTIME_LIB ${ONNXRUNTIME_ROOT}/runtimes/linux-x64/native)
file(CREATE_LINK libonnxruntime.so ${ONNXRUNTIME_LIB}/libonnxruntime.so.1 SYMBOLIC)

# SentencePiece
FetchContent_Declare(
    sentencepiece
    GIT_REPOSITORY https://github.com/google/sentencepiece.git
    GIT_TAG        v0.2.2
)
FetchContent_MakeAvailable(sentencepiece)
set(CMAKE_BUILD_RPATH ${ONNXRUNTIME_LIB})

# nlohmann/json
FetchContent_Declare(
    json
    URL https://github.com/nlohmann/json/releases/download/v3.12.0/json.tar.xz
)
FetchContent_MakeAvailable(json)

# Library target (explicit sources, no file(GLOB))
add_library(semsearch_lib
    src/index.cpp
    src/search.cpp
    src/indexer.cpp
    src/embedder.cpp
)
target_include_directories(semsearch_lib PUBLIC
    src
    ${ONNXRUNTIME_ROOT}/build/native/include
    ${sentencepiece_SOURCE_DIR}/src
    ${sentencepiece_SOURCE_DIR}
)
target_link_libraries(semsearch_lib PUBLIC
    ${ONNXRUNTIME_LIB}/libonnxruntime.so
    sentencepiece-static
    nlohmann_json::nlohmann_json
)
target_compile_options(semsearch_lib PRIVATE -Wall -Wextra -Wpedantic)

# CLI executable
add_executable(semsearch src/main.cpp)
target_link_libraries(semsearch PRIVATE semsearch_lib)
target_compile_options(semsearch PRIVATE -Wall -Wextra -Wpedantic)

# Enable testing
enable_testing()
add_subdirectory(test)
add_subdirectory(benchmark)
