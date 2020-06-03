## Create the package

In your workspace directory switch to your `src` directory. Once there, create a new package with: `ros2 pkg create --build-type ament_cmake <name>` where you replace `<name>` with the desired name of your package. Because this tool generates C++/C style programs, it is necessary that the build tool be based on CMake.

## Setup source files

Move your generated source files into the `src/<name>/src` where `<name>` was the name specified when you created the package with colcon. Next, edit the automatically generated `CMakeLists.txt` and make sure you add the following: 

* Under the line `find_package(ament_cmake REQUIRED)`, add `find_package(rclcpp REQUIRED)` and `find_package(tutorial_interfaces REQUIRED)`. The message used in the automatically generated ros program is based on that from `tutorial_interfaces`. However, you can swap that out in the program source code. See the Wiki pages for an explanation 

* Now, for each file in your `src` directory named `executor_<n>` where `<n>` is the identifier field given in the XML file, add the following two lines: (1) `add_executable(executor_<n> src/executor_<n>.cpp)` and (2) `ament_target_dependencies(executor_<n> rclcpp tutorial_interfaces)`. Try to group all the `add_executable` lines together, and the `ament_target_dependencies` ones too. Remember to add your own dependencies if you'ren ot using the `tutorial_interfaces` message type and have specified your own. 

* At the end of the file, right before `ament_package()`, add your executables as follows:

```
install(TARGETS
  executor_1
  ...
  executor_<n>
  DESTINATION lib/${PROJECT_NAME})
```


