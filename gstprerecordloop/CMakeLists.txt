cmake_minimum_required(VERSION 3.15)
project(gstprerecordloop C CXX)

file(GLOB sources src/*.c)
file(GLOB headers inc/gstprerecordloop/*.h)

add_library(gstprerecordloop MODULE "${sources}")
target_link_libraries(gstprerecordloop PRIVATE PkgConfig::gstreamer)
target_compile_features(gstprerecordloop PRIVATE c_std_11 cxx_std_20)
target_include_directories(gstprerecordloop PUBLIC inc)

if(PREREC_ENABLE_LIFE_DIAG)
	target_compile_definitions(gstprerecordloop PRIVATE PREREC_ENABLE_LIFE_DIAG=1)
else()
	target_compile_definitions(gstprerecordloop PRIVATE PREREC_ENABLE_LIFE_DIAG=0)
endif()

# Installation target
# The plugin library (.so on Linux, .dylib on macOS) gets installed to the GStreamer plugins directory
if(DEFINED GST_PLUGINS_INSTALL_DIR)
	install(TARGETS gstprerecordloop
		LIBRARY DESTINATION "${GST_PLUGINS_INSTALL_DIR}"
		COMPONENT plugin)
	message(STATUS "Plugin installation target: ${GST_PLUGINS_INSTALL_DIR}/libgstprerecordloop.so (or .dylib)")
else()
	message(WARNING "GST_PLUGINS_INSTALL_DIR not defined; plugin will not be installed. Set via -DGST_PLUGINS_INSTALL_DIR=<path>")
endif()
