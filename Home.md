Welcome to the OpenXR-Tutorials wiki!

## Issues
### The special Meta key is not working when launching the app from Android Studio.
* The special Meta key is not working when launching the app by clicking the app icon in the Meta.

### could not find `AndroidNdkModules`
* Description
  * ndk contains `AndroidNdkModules.cmake` but Android Studio fails to find the file in sync process.
    ```
    CMake Error at CMakeLists.txt:85 (include):
      include could not find requested file:
    
        AndroidNdkModules
    ```
* Solution
  * https://github.com/KhronosGroup/OpenXR-Tutorials/pull/114
    ```diff
    diff --git a/Chapter1/CMakeLists.txt b/Chapter1/CMakeLists.txt
    index 258182a..2b3264b 100644
    --- a/Chapter1/CMakeLists.txt
    +++ b/Chapter1/CMakeLists.txt
    @@ -82,6 +82,7 @@ if(ANDROID) # Android
         )
     
         # native_app_glue
    +    list(APPEND CMAKE_MODULE_PATH "$ENV{HOME}/android-sdk/cmake/3.22.1/share/cmake-3.22/Modules")
         include(AndroidNdkModules)
         android_ndk_import_module_native_app_glue()
    ```
