cmake_minimum_required(VERSION 3.22.1)
project(video_player_android)

# ---- Shared first-party libraries (T30): ONE checkout of each, next to the apps, never a per-app copy.
# Siblings of this repository: src-vulkan-canvas-engine, src-vulkan-font-engine, src-vulkan-compute-engine.
# Override any of them with -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=... -DVKC_DIR=...
get_filename_component(MINERVARR_ROOT "${CMAKE_CURRENT_LIST_DIR}/../.." ABSOLUTE)
set(VK_CANVAS_DIR   "${MINERVARR_ROOT}/src-vulkan-canvas-engine"   CACHE PATH "src-vulkan-canvas-engine checkout (shared)")
set(FONT_ENGINE_DIR "${MINERVARR_ROOT}/src-vulkan-font-engine" CACHE PATH "src-vulkan-font-engine checkout (shared)")
set(VKC_DIR         "${MINERVARR_ROOT}/src-vulkan-compute-engine"         CACHE PATH "src-vulkan-compute-engine checkout (shared, optional)")

# Reached from app/build.gradle's externalNativeBuild.cmake.path. This is a
# SEPARATE top-level project from the repo root's CMakeLists.txt, which builds
# only core/ and its desktop tests — see the note at the top of that file.
set(REPO_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/..)
set(NATIVE_APP_GLUE ${ANDROID_NDK}/sources/android/native_app_glue)

# ---------------------------------------------------------------------------
# The three first-party submodules.
# ---------------------------------------------------------------------------

# audio_engine — for FLAC. Linked as a C++ target directly; this app's native
# code is C++ throughout, so there is no JNI language boundary to cross.
add_subdirectory(${REPO_ROOT}/framework/audio_engine ${CMAKE_BINARY_DIR}/audio_engine)

# The font engine is its own submodule (framework/vulkan_font_engine), no longer nested in
# vk_canvas; vk_canvas finds it through FONT_ENGINE_DIR (cmake/VceFontEngine.cmake).

# vk_canvas — its own CMakeLists.txt already has an if(ANDROID) branch linking
# vulkan/android/log (the NDK provides libvulkan), so linking the target is
# enough.
add_subdirectory(${VK_CANVAS_DIR}/core ${CMAKE_BINARY_DIR}/vk_canvas_core)

# app_shell — the Host seam, the Android Host, and the JNI plumbing (safe area,
# storage permission, launch intent). The name below is the logcat tag.
set(APP_SHELL_APP_NAME "video_player" CACHE STRING "" FORCE)
set(APP_SHELL_NATIVE_APP_GLUE_DIR ${NATIVE_APP_GLUE} CACHE PATH "" FORCE)
# app_shell's ui_metrics.cc includes ui_min_text_size.gen.h, normally emitted by
# a host tool run over the app's own font files. This app ships none yet — see
# generated/ui_min_text_size.gen.h for the stand-in and when it goes away.
set(APP_SHELL_EXTRA_INCLUDE ${CMAKE_CURRENT_SOURCE_DIR}/generated)
add_subdirectory(${VK_CANVAS_DIR}/app_shell ${CMAKE_BINARY_DIR}/app_shell)
target_include_directories(app_shell PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/generated)

# video_core — the Matroska reader, the clock, the state machine. Unmodified,
# and with no Android-specific branch anywhere in it. That is the point.
add_subdirectory(${REPO_ROOT}/core ${CMAKE_BINARY_DIR}/video_core)

# ---------------------------------------------------------------------------
# Shaders -> app/src/main/assets/shaders/, so AGP packages them into the APK.
# Three lists: the font engine's text shaders, vk_canvas's own, and this project's one
# video shader.
# ---------------------------------------------------------------------------
set(VP_SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/app/src/main/assets/shaders)
include(${VK_CANVAS_DIR}/cmake/VceShaders.cmake)

# Canvas shaders (composite, tiling, coverage, overlay, image, shape) live in
# vk_canvas/shaders_src; the font engine owns only the text ones.
vce_compile_slang(compile_font_shaders ${VP_SHADER_DIR}
    ${FONT_ENGINE_DIR}/shaders_src
    text_vert text_frag glyph_area glyph_resolve)
# tiling and coverage are compute shaders; the stage cannot be inferred.
vce_compile_slang_stage(compile_font_compute_shaders ${VP_SHADER_DIR}
    ${VK_CANVAS_DIR}/shaders_src
    compute tiling coverage)

vce_compile_slang(compile_vk_canvas_shaders ${VP_SHADER_DIR}
    ${VK_CANVAS_DIR}/shaders_src
    composite_vert composite_frag overlay_vert overlay_frag image_vert image_frag shape_vert shape_frag)

# This project has no shaders of its own. It nearly did: a video_frag.slang
# doing the BT.2020 matrix and the PQ curve. That was the wrong shape — in this
# engine the Y'CbCr matrix is applied by the SAMPLER (a
# VkSamplerYcbcrConversion over the imported AHardwareBuffer), not in shader
# code, and the fragment stage that runs over it is vk_canvas's
# composite_frag. So PQ went there, next to the HLG path that was already
# beside it, and the matrix became a parameter on the conversion. See
# Renderer::set_external_colour().

# ---------------------------------------------------------------------------
# The app.
# ---------------------------------------------------------------------------
set(VK_CANVAS_ANDROID_PLATFORM ${VK_CANVAS_DIR}/platform/android)

add_library(video_player_android SHARED
    src/main.cc
    ${REPO_ROOT}/gui/src/player_view.cc
    ${REPO_ROOT}/gui/src/video_layer.cc
    ${CMAKE_CURRENT_LIST_DIR}/platform/codec/mediacodec_video.cc
    ${CMAKE_CURRENT_LIST_DIR}/platform/codec/hdr_metadata.cc
    ${CMAKE_CURRENT_LIST_DIR}/platform/codec/hevc_annexb.cc
    ${CMAKE_CURRENT_LIST_DIR}/platform/audio/flac_output.cc
    ${CMAKE_CURRENT_LIST_DIR}/platform/fd_stream.cc
    ${VK_CANVAS_ANDROID_PLATFORM}/android_platform.cc
    ${NATIVE_APP_GLUE}/android_native_app_glue.c)

target_include_directories(video_player_android PRIVATE
    ${NATIVE_APP_GLUE}
    ${VK_CANVAS_ANDROID_PLATFORM}
    ${REPO_ROOT}/gui/src
    ${CMAKE_CURRENT_LIST_DIR}/platform
    # ae_aaudio's AAudioSink is included by path from platform/android/audio/.
    ${REPO_ROOT}/framework/audio_engine
    ${CMAKE_CURRENT_SOURCE_DIR}/generated)

target_link_libraries(video_player_android
    app_shell
    app_shell_android
    video_core
    vk_canvas_engine vk_canvas_text vk_canvas_ui
    # FLAC through audio_engine's own vendored libFLAC on every platform, not
    # through AMediaCodec — see platform/android/audio/flac_output.hh.
    ae_core ae_flac ae_aaudio
    # The NDK media library: AMediaCodec + AImageReader, the video decode path.
    mediandk
    android log)

add_dependencies(video_player_android
    compile_font_shaders compile_font_compute_shaders compile_vk_canvas_shaders)

# Playback statistics: one line a second naming how evenly frames reached the
# screen, how many were dropped and how late they were. Off by default — it ran
# unconditionally while the pipeline was being diagnosed and that is exactly
# what should not be shipped. Turn on with:
#
#   ./gradlew assembleDebug -PVP_STATS=1
#
# and read it with `adb logcat -s video_player:V`.
option(VP_STATS "Log playback statistics once a second" OFF)
if(VP_STATS)
    target_compile_definitions(video_player_android PRIVATE VP_STATS=1)
    message(STATUS "VideoPlayer: playback statistics ON")
endif()

# Keep the glue's NativeActivity entry point alive against linker GC (the same
# rule framework/vk_canvas/platform/android/CMakeLists.txt documents).
target_link_options(video_player_android PRIVATE -u ANativeActivity_onCreate)
