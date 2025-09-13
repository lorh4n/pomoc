cmake_minimum_required(VERSION 3.16)
project(PomodoroTimer VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find required packages
find_package(Qt6 REQUIRED COMPONENTS Core Widgets Multimedia)

# Auto-generate Qt MOC files
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

# Source files
set(SOURCES
    src/main.cpp
    src/PomodoroTimer.cpp
    src/NotificationManager.cpp
    src/ui/MainWindow.cpp
)

set(HEADERS
    src/PomodoroTimer.h
    src/NotificationManager.h
    src/ui/MainWindow.h
)

# Create executable
add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})

# Link Qt libraries
target_link_libraries(${PROJECT_NAME} Qt6::Core Qt6::Widgets Qt6::Multimedia)

# Platform-specific settings
if(WIN32)
    target_compile_definitions(${PROJECT_NAME} PRIVATE WINDOWS_PLATFORM)
    set_target_properties(${PROJECT_NAME} PROPERTIES WIN32_EXECUTABLE TRUE)
elseif(APPLE)
    target_compile_definitions(${PROJECT_NAME} PRIVATE MACOS_PLATFORM)
    set_target_properties(${PROJECT_NAME} PROPERTIES MACOSX_BUNDLE TRUE)
else()
    target_compile_definitions(${PROJECT_NAME} PRIVATE LINUX_PLATFORM)
endif()

# Install rules
install(TARGETS ${PROJECT_NAME}
    RUNTIME DESTINATION bin
    BUNDLE DESTINATION .
)