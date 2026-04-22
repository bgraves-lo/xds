# XDS Build Setup Guide

This document summarizes the issues encountered when building XDS from source and the solutions applied.

## Issues and Solutions

### 1. **Missing nmake Command**
**Error:** `'nmake' is not recognized as an internal or external command`

**Cause:** The `MSVC_HOME` path was pointing to the root of Visual Studio 2015 instead of the VC subdirectory, so the Visual C++ build tools weren't in the PATH.

**Solution:** Updated `.config\.env-GHS_BMG.bsc`:
```
MSVC_HOME=C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC
MSBUILD_HOME=C:\Program Files (x86)\MSBuild\14.0
```

**Files Modified:**
- `.config\.env-GHS_BMG.bsc`

---

### 2. **Missing rc.exe (Resource Compiler)**
**Error:** `'rc.exe' is not recognized as an internal or external command`

**Cause:** The Windows SDK bin directory wasn't in the PATH.

**Solution:** 
- Added `WINDOWS_SDK_BIN` to `.config\.env-GHS_BMG.bsc`
- Updated `.config\setenv.bat` to include this path in the PATH variable

**Files Modified:**
- `.config\.env-GHS_BMG.bsc` - Added Windows SDK bin path configuration
- `.config\setenv.bat` - Added PATH setup for Windows SDK

---

### 3. **Missing clang-cl Compiler**
**Error:** `'clang-cl' is not recognized as an internal or external command`

**Cause:** `LLVM_HOME` was pointing to the bin subdirectory instead of the LLVM installation root.

**Solution:** Updated `.config\.env-GHS_BMG.bsc`:
```
LLVM_HOME=C:\Program Files\LLVM
MINGW=C:\msys64\ucrt64
```

The PATH setup in `setenv.bat` already includes `LLVM_HOME\bin`, so pointing to the root allows proper subdirectory access.

**Files Modified:**
- `.config\.env-GHS_BMG.bsc`

---

### 4. **MSBuild: VCTargetsPath Not Found**
**Error:** `error MSB4019: The imported project "C:\Microsoft.Cpp.Default.props" was not found`

**Cause:** The `vcvarsall.bat` script wasn't being called with the proper x86 argument, leaving `VCTargetsPath` undefined.

**Solution:** Updated `.config\setenv.bat`:
- Modified the order of vcvarsall.bat calls to try the older location first
- Added fallback logic for newer VS versions
- Explicitly set `VCTargetsPath` to point to the correct MSBuild v140 location

**Files Modified:**
- `.config\setenv.bat`

---

### 5. **Windows SDK Version Mismatch**
**Error:** `error MSB8036: The Windows SDK version 8.1 was not found`

**Cause:** The project files (xlink.vcxproj, xrc.vcxproj) were targeting Windows SDK 8.1, but only Windows SDK 10 was installed.

**Initial Attempted Solution:** Set `WindowsTargetPlatformVersion=10.0.26100.0` to retarget projects to SDK 10.

**Result:** Compilation errors with missing SSE intrinsics (`_mm_loadu_si64`) that aren't compatible with VS 2015's compiler.

**Final Solution:** Installed Windows SDK 8.1 and reverted to the original SDK target.

**Files Modified:**
- `.config\.env-GHS_BMG.bsc` - Updated `WINDOWS_SDK_BIN` to point to SDK 8.1

---

## Final Environment Configuration

The `.config\.env-GHS_BMG.bsc` file should contain:

```
# Instrumental Native XDS-x86 (unzip ..\bin\xds-260-win32.zip)
XDSDIR=C:\Users\Brian\Documents\repos\xds\bin\XDS-x86

# Microsoft Visual C++ 2015 or later
MSVC_HOME=C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC

# Microsoft Build Engine 2015 or later
MSBUILD_HOME=C:\Program Files (x86)\MSBuild\14.0

# The Netwide Assembler: NASM
NASM_HOME=C:\Program Files\NASM

# MinGW - Minimalist GNU for Windows
MINGW=C:\msys64\ucrt64

# The LLVM Compiler Infrastructure (http://llvm.org)
LLVM_HOME=C:\Program Files\LLVM

# Windows SDK
WINDOWS_SDK_BIN=C:\Program Files (x86)\Windows Kits\8.1\bin\x86
```

## Required Software

The following software must be installed to build XDS:

1. **Visual Studio 2015 Community or Professional**
   - Download: https://visualstudio.microsoft.com/downloads/ (select "Visual Studio 2015" from older versions)
   - Alternative: https://learn.microsoft.com/en-us/visualstudio/releasenotes/vs2015-update3-rn

2. **Windows SDK 8.1** (required for project compatibility)
   - Download: https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads-archive
   - Direct: Search for "Windows SDK 8.1" on Microsoft's download page

3. **NASM** (Netwide Assembler)
   - Download: https://www.nasm.us/

4. **MinGW** (Minimalist GNU for Windows, usually via MSYS2)
   - Download: https://www.msys2.org/
   - Instructions: Install MSYS2 and use it to install MinGW toolchain

5. **LLVM** (for clang-cl support)
   - Download: https://github.com/llvm/llvm-project/releases
   - Look for the Windows x86 binary (e.g., LLVM-XX-win32.exe)

## Build Command

Once the environment is properly configured, build with:

```bash
xdswork.bat
```

The compiled binaries will be in the `XDS\bin\` directory.

## Troubleshooting

If you encounter build failures:

1. **Check the log files** in the `log\` directory - each failed component has a corresponding `.out` file
2. **Verify tool paths** in `.config\.env-COMPUTERNAME.bsc` match your installation directories
3. **Ensure `vcvarsall.bat` is accessible** - this is critical for MSBuild environment setup
4. **For SDK errors**: Confirm Windows SDK 8.1 is installed in the default location

## Files Modified During Setup

- `.config\.env-GHS_BMG.bsc` - Environment variables and tool paths
- `.config\setenv.bat` - Environment initialization script
- `README.md` - Updated with complete build requirements and example configuration
