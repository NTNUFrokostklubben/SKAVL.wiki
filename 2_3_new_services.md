# Implementing new services

When implementing entirely new servies that will interface with SKAVL it is important that the cmakelist for both windows and linux are updated to copy over these services to the built release.
These files are available under

```
windows > CMakeLists.txt
linux > CMakeLists.txt
```

An example of implementation from the windows CMakeLists to copy over a service
```cmake
set(TILER_DEST "${CMAKE_INSTALL_PREFIX}/services/tiler")
if(NOT EXISTS "${TILER_DEST}")
  install(DIRECTORY "${CMAKE_SOURCE_DIR}/../services/tiler"
    DESTINATION "${CMAKE_INSTALL_PREFIX}/services"
    USE_SOURCE_PERMISSIONS
    COMPONENT Runtime)
endif()
```

