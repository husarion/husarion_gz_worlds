cmake_minimum_required(VERSION 3.20)
project(husarion_gz_worlds)

find_package(ament_cmake REQUIRED)

install(DIRECTORY config launch models worlds maps
        DESTINATION share/${PROJECT_NAME})

# colcon reads the .dsv instead of the .sh, which needs
# ament_prepend_unique_value that only ament's own setup scripts define.
ament_environment_hooks(
  "${CMAKE_CURRENT_SOURCE_DIR}/env-hooks/${PROJECT_NAME}.sh.in"
  "${CMAKE_CURRENT_SOURCE_DIR}/env-hooks/${PROJECT_NAME}.dsv.in")

ament_package()
