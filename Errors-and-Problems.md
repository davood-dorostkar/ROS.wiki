### If not recognizing ROS syntax:
**1. Edit your settings inside `ros_ws/.vscode/c_cpp_properties.json` as this.**<br>
**2. Also make sure you have these plugins installed: `ROS`, `CMake`, `C/C++`, `Clang-format`**<br>
**3. Enter `catkin_make`**
```
{
  "configurations": [
    {
      "name": "Linux",
      "includePath": [
        "${workspaceFolder}/**",
        "/opt/ros/noetic/include/**",
        "/usr/include/**"
      ],
      "defines": [],
      "compilerPath": "/usr/bin/gcc",
      "cStandard": "c11",
      "cppStandard": "c++14",
      "intelliSenseMode": "gcc-x64"
    }
  ],
  "version": 4
}
```