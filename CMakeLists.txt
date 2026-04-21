cmake_minimum_required(VERSION 3.0.2)
project(indooruav_msgs)

find_package(catkin REQUIRED COMPONENTS
  message_generation
)

add_service_files(
  FILES
    UavCameraShoot.srv
    UavCameraVideoEnd.srv
    UavCameraVideoStart.srv
    UavCameraZoomFactor.srv
    UavGimbalPitchAngle.srv
    UavLand.srv
    UavTakeoff.srv
    UavCameraSetVideoResolution.srv
)

generate_messages()

catkin_package(
  CATKIN_DEPENDS message_runtime
)
