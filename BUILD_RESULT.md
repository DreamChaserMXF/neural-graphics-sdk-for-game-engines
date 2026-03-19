Neural Graphics SDK - Build Summary
====================================

Build Date: 2026-03-19
Build Type: Release
Backend: vk_linux_x64
Platform: Linux x86_64

Command: python3 build.py -t Release -b vk_linux_x64 -j 4

Status: SUCCESS

Build Output (bin/):
- bin/libngsdk_linux_x64.so         (main Neural Graphics SDK shared library)
- bin/libSPIRV-Tools-shared.so      (SPIRV Tools shared library)
- bin/ffx_sdk/libffx_backend_vk_linux_x64.a
- bin/ffx_sdk/libffx_nss_linux_x64.a
- bin/ffx_sdk/libSPIRV-Tools.a
- bin/ffx_sdk/libSPIRV-Tools-opt.a
- bin/ffx_sdk/libSPIRV-Tools-reduce.a
- bin/ffx_sdk/libSPIRV-Tools-diff.a
- bin/ffx_sdk/libSPIRV-Tools-link.a
- bin/ffx_sdk/libSPIRV-Tools-lint.a

Build Prerequisites:
- CMake 3.28.3
- GCC 13.3.0
- Vulkan 1.4.317
- Python 3.11.14
- Submodules initialized: sdk/libs/SPIRV-Tools, sdk/libs/SPIRV-Headers
