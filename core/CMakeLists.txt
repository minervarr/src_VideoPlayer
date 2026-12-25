# ---------------------------------------------------------------------------
# video_core — the portable half of the player: Matroska, timing, state.
#
# Zero OS headers, zero Vulkan, zero Canvas. It parses, schedules, and decides;
# it never decodes and never draws. See CLAUDE.md rule 1 — if this target ever
# needs an OS library on its link line, something leaked in.
# ---------------------------------------------------------------------------

add_library(video_core STATIC
    src/ebml.cpp
    src/mkv.cpp
    src/demux.cpp
    src/clock.cpp
    src/audio_clock.cpp
    src/frame_period.cpp
    src/shader_colour.cpp
    src/player.cpp)

target_include_directories(video_core PUBLIC include)

if(MSVC)
    target_compile_options(video_core PRIVATE /W3 /utf-8)
else()
    target_compile_options(video_core PRIVATE -Wall -Wextra)
endif()

# The tests (mkv_test, clock_test, frame_period_test) and the mkvdump instrument live in the sibling
# repository test-video-player, which builds this one as a subproject.
