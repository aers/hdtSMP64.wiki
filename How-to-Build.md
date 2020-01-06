If you have no experience with building SKSE plugins, you can check out the [guide](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE/wiki/Getting-Started) on the CommonLibSSE wiki.

## Build Instructions

Requires Visual Studio 2019 (Community Edition is fine)

1) Download the clean skse64 source from [skse's website](http://skse.silverlock.org/)
2) Extract or clone this repository into the skse64 folder of the source. You can safely delete skse64_loader, skse64_steam_loader, skse64_loader_common, and the skse64 solution.
3) Download and build [bullet physics](https://github.com/bulletphysics/bullet3) using cmake and Visual Studio. Update the hdtSMP64 project to point to your bullet source and built libraries. The Release configuration is intended to be built with Bullet's "Use MSVC AVX" cmake option enabled, and Release_noavx without.
4) Download and build [Microsoft's detours library](https://github.com/microsoft/Detours) using nmake. Update the hdtSMP64 project to point to your built library.
5) Make the required [edits to SKSE source](https://github.com/aers/hdtSMP64/wiki/SKSE-Source-Changes).
6) Build the solution