# DaVinci Resolve Installation on Linux

## Table of Contents

1. [Introduction](#introduction)
2. [Understanding the Compatibility Issue](#understanding-the-compatibility-issue)
3. [Installation Steps by Distribution](#installation-steps-by-distribution)
   - [Fedora](#fedora)
   - [CachyOS](#cachyOS)
   - [Arch Linux](#arch-linux)
   - [Ubuntu](#ubuntu)
   - [Linux Mint](#linux-mint)
   - [openSUSE](#opensuse)
   - [PikaOS](#pikaos)
   - [Debian](#debian)
   - [Manjaro](#manjaro)
   - [Pop!_OS](#pop_os)
   - [Elementary OS](#elementary-os)
4. [Downloading DaVinci Resolve](#downloading-davinci-resolve)
5. [Alternative Installation Method](#alternative-installation-method)
6. [Post-Installation Instructions](#post-installation-instructions)
7. [Desktop Entry Configuration](#desktop-entry-configuration)
8. [Verification](#verification)
9. [Troubleshooting](#troubleshooting)
10. [Additional Resources](#additional-resources)

---

## Introduction

This guide provides instructions for installing DaVinci Resolve on various Linux distributions. DaVinci Resolve is a professional video editing software developed by Blackmagic Design.

### What is zlib and Why Does it Matter?

- **zlib** is a software library used for data compression
- **zlib-ng** is a newer, optimized version of zlib
- Some older software, such as DaVinci Resolve, may not be compatible with the new library format
- This guide provides solutions to work around these compatibility issues

---

## Understanding the Compatibility Issue

Fedora 43 has transitioned from using the `zlib` library to `zlib-ng-compat` libraries. This change affects DaVinci Resolve installation because the software expects the older library format. However, workarounds exist to get DaVinci Resolve working on modern systems.

---

## Installation Steps by Distribution

### Fedora

**Requirements for AMD GPU Users:**

Fedora is a cutting-edge Linux distribution. If using an AMD graphics card (GPU), DaVinci Resolve requires specific OpenCL libraries to utilize GPU processing power for video rendering and effects.

**What is OpenCL?**

OpenCL (Open Computing Language) is a framework for writing programs that execute across different computing platforms, including CPUs and GPUs. DaVinci Resolve uses OpenCL to accelerate video processing on AMD GPUs. Without the proper OpenCL libraries, Resolve may run slowly or not utilize the GPU at all.

**Step 1: Install Required Dependencies**

The following command installs all required dependencies for Fedora 43. The `--allowerasing` flag is required because some packages may conflict with existing packages on the system:

```
sudo dnf install --allowerasing rocm-opencl-runtime apr apr-util zlib libxcrypt-compat libcurl libcurl-devel mesa-libGLU fuse fuse-libs
```

**Package Descriptions:**

| Package | Description |
|---------|-------------|
| rocm-opencl-runtime | ROCm OpenCL implementation for AMD GPUs, enabling hardware acceleration |
| apr | Apache Portable Runtime library, provides system-level functions |
| apr-util | Apache Portable Runtime utilities |
| zlib | Data compression library |
| libxcrypt-compat | Compatibility library for password encryption methods |
| libcurl, libcurl-devel | Networking libraries for download functionality |
| mesa-libGLU | Mesa OpenGL Utility library for graphics rendering |
| fuse, fuse-libs | Filesystem in Userspace for mounting operations |

**Step 2: Load NVIDIA Kernel Module (NVIDIA Users Only)**

If using an NVIDIA graphics card, load the NVIDIA kernel module:

```
sudo modprobe nvidia
```

This ensures the NVIDIA GPU is properly recognized by the system.

---

### CachyOS

**Requirements for AMD GPU Users:**

CachyOS is an Arch Linux-based distribution optimized for performance. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo pacman -S zlib libxcrypt-compat curl glu fuse2
```

**Package Descriptions:**

| Package | Description |
|---------|-------------|
| zlib | Data compression library |
| libxcrypt-compat | Compatibility library for password encryption methods |
| curl | Client-side URL transfer library |
| glu | Mesa OpenGL Utility library |
| fuse2 | Filesystem in Userspace library |

**Step 2: Proceed with Installation**

After installing dependencies, continue with the downloading and installation steps below.

---

### Arch Linux

**Requirements for AMD GPU Users:**

Arch Linux is a lightweight, flexible distribution. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo pacman -S rocm-opencl-runtime apr apr-util
```

**Package Descriptions:**

| Package | Description |
|---------|-------------|
| rocm-opencl-runtime | ROCm OpenCL implementation for AMD GPUs |
| apr | Apache Portable Runtime library |
| apr-util | Apache Portable Runtime utilities |

**Step 2: Download DaVinci Resolve**

Download the installer from the official Blackmagic Design website: https://www.blackmagicdesign.com/event/davinciresolvedownload

The installer file will be in the ~/Downloads folder with a .run extension, such as:
- DaVinci_Resolve_20.0.1_Linux.run (free version)
- DaVinci_Resolve_Studio_20.0.1_Linux.run (Studio version)

**Step 3: Navigate to Download Directory**

```
cd ~/Downloads
```

**Step 4: Make the Installer Executable**

```
chmod +x DaVinci_Resolve_Studio_20.0.1_Linux.run
```

Replace the filename with the actual name of the downloaded file.

**Step 5: Run the Installer**

```
sudo SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_Studio_20.0.1_Linux.run
```

This bypasses the package dependency check since the required packages are already installed.

**Step 6: Follow the Installation Wizard**

The installer will launch. Follow the on-screen instructions to complete the installation.

**Step 7: Post-Installation Library Configuration**

After installation, move problematic libraries to prevent conflicts:

```
cd /opt/resolve/libs && sudo mkdir disabled-libraries && sudo mv libglib* libgio* libgmodule* disabled-libraries
```

This moves Resolve's bundled GLib, GIO, and GModule libraries to force the use of system-compatible versions.

**Troubleshooting:**

- **"Command not found" error**: Verify the installation completed successfully
- **OpenCL/GPU not detected**: Verify rocm-opencl-runtime is installed: `pacman -Q rocm-opencl-runtime`
- **Dependency errors**: Install explicitly: `sudo pacman -S rocm-core comgr hsa-rocr rocm-opencl-runtime`

---

### Ubuntu

**Requirements for AMD GPU Users:**

Ubuntu is a popular, user-friendly Linux distribution based on Debian. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa
```

**Package Descriptions:**

| Package | Description |
|---------|-------------|
| rocm-opencl-runtime | ROCm OpenCL implementation for AMD GPUs |
| libapr1 | Apache Portable Runtime library |
| libaprutil1 | Apache Portable Runtime utilities |
| zlib1g | Data compression library |
| libxcrypt1 | Compatibility library for password encryption |
| libcurl4 | Client-side URL transfer library |
| libcurl4-openssl-dev | Development files for libcurl |
| libglu1-mesa | Mesa OpenGL Utility library |

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### Linux Mint

**Requirements for AMD GPU Users:**

Linux Mint is a user-friendly distribution based on Ubuntu. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### openSUSE

**Requirements for AMD GPU Users:**

openSUSE is a stable, community-driven Linux distribution. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo zypper install rocm-opencl-runtime libapr1 libapr-util1 zlib libxcrypt-compat libcurl4 libcurl-devel Mesa-libGLU1
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### PikaOS

**Requirements for AMD GPU Users:**

PikaOS is a Linux distribution built on Debian sid. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa libfuse2
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### Debian

**Requirements for AMD GPU Users:**

Debian is a stable, community-driven Linux distribution. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### Manjaro

**Requirements for AMD GPU Users:**

Manjaro is a user-friendly Arch Linux-based distribution. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo pacman -S rocm-core comgr hsa-rocr rocm-opencl-runtime apr apr-util zlib libxcrypt-compat curl glu
```

**Package Descriptions:**

| Package | Description |
|---------|-------------|
| rocm-core | ROCm core runtime libraries |
| comgr | Code Object Manager for ROCm |
| hsa-rocr | HSA Runtime for ROCm |
| rocm-opencl-runtime | ROCm OpenCL implementation for AMD GPUs |
| apr | Apache Portable Runtime library |
| apr-util | Apache Portable Runtime utilities |
| zlib | Data compression library |
| libxcrypt-compat | Compatibility library for password encryption |
| curl | Client-side URL transfer library |
| glu | Mesa OpenGL Utility library |

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### Pop!_OS

**Requirements for AMD GPU Users:**

Pop!_OS is an Ubuntu-based distribution developed by System76, optimized for productivity and gaming. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

### Elementary OS

**Requirements for AMD GPU Users:**

Elementary OS is an Ubuntu-based distribution focused on design and user experience. AMD GPU users need specific OpenCL libraries for GPU acceleration.

**Step 1: Install Required Dependencies**

```
sudo apt-get install rocm-opencl-runtime libapr1 libaprutil1 zlib1g libxcrypt1 libcurl4 libcurl4-openssl-dev libglu1-mesa
```

**Step 2: Proceed with Installation**

Continue with the downloading and installation steps below.

---

## Downloading DaVinci Resolve

**Step 1: Visit the Official Download Page**

Navigate to: https://www.blackmagicdesign.com/event/davinciresolvedownload

**Step 2: Select Your Version**

- Choose between DaVinci Resolve (free version) or DaVinci Resolve Studio (paid version with additional features)
- Select the Linux version
- Download the installer file (with .run extension)

**Step 3: Locate the Downloaded File**

The file will typically be in the ~/Downloads folder:
- DaVinci_Resolve_20.0.1_Linux.run (free version)
- DaVinci_Resolve_Studio_20.0.1_Linux.run (Studio version)

---

## Alternative Installation Method

If the standard installation does not work, bypass package dependency checks using this method.

**Step 1: Navigate to Download Directory**

```
cd ~/Downloads
```

**Step 2: Make the Installer Executable**

```
chmod +x DaVinci_Resolve_Studio_20.0.1_Linux.run
```

**Step 3: Run the Installer**

```
SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_Studio_20.0.1_Linux.run
```

Note: This method bypasses dependency checks. Ensure all required packages from the distribution-specific sections are installed first.

---

## Post-Installation Instructions

After successfully installing DaVinci Resolve, optimize compatibility by moving problematic libraries.

**Step 1: Navigate to Resolve Libraries Directory**

```
cd /opt/resolve/libs
```

**Step 2: Create a Directory for Disabled Libraries**

```
sudo mkdir disabled-libraries
```

**Step 3: Move Problematic Libraries**

```
sudo mv libglib* libgio* libgmodule* disabled-libraries
```

This moves the bundled GLib, GIO, and GModule libraries to prevent conflicts with system versions.

**Why This Is Necessary:**

Resolve bundles its own versions of these libraries, which may conflict with system versions. Moving them forces Resolve to use the system's compatible versions.

---

## Desktop Entry Configuration

To fix the application icon and ensure proper taskbar grouping, edit the desktop entry file.

**Step 1: Open the Desktop Entry File**

```
sudo nano /usr/share/applications/com.blackmagicdesign.resolve.desktop
```

**Step 2: Update the Exec Line**

Find the Exec= line and update it to:

```
Exec=/opt/resolve/bin/resolve %u
```

**Step 3: Add StartupWMClass Line**

Scroll to the bottom of the file. If the following line is not present, add it:

```
StartupWMClass=resolve
```

This helps the system properly identify Resolve windows for taskbar and window grouping.

**Step 4: Save and Exit**

Press Ctrl+S to save, then Ctrl+X to exit.

**Verification:**

```
cat /usr/share/applications/com.blackmagicdesign.resolve.desktop | grep -E "Exec=|StartupWMClass"
```

Expected output:
```
Exec=/opt/resolve/bin/resolve %u
StartupWMClass=resolve
```

---

## Verification

**Step 1: Launch DaVinci Resolve**

From the application menu, search for "DaVinci Resolve" and launch it.

Or from the terminal:
```
resolve
```

**Step 2: Check for Errors**

If Resolve launches successfully, the installation is complete. If errors occur, verify:
- All dependencies are installed
- Post-installation library moves were completed
- System logs for specific error messages

---

## Troubleshooting

### Common Issues

**Issue: "Command not found" when running sudo commands**
- Ensure the command is typed correctly and sudo privileges are available

**Issue: "Permission denied" when running the installer**
- Make the installer executable: `chmod +x DaVinci_Resolve_Studio_20.0.1_Linux.run`

**Issue: Resolve will not launch after installation**
- Verify all post-installation steps were completed, especially library moves

**Issue: Graphics/display problems**
- Ensure the latest graphics drivers are installed for the GPU (NVIDIA, AMD, or Intel)

---

## Additional Resources

- Blackmagic Design Support
- DaVinci Resolve User Manual

---

## Summary

This guide covered:

1. Understanding the zlib/zlib-ng compatibility issue
2. Installing dependencies for different Linux distributions
3. Downloading DaVinci Resolve
4. Running the installer (including bypass method)
5. Post-installation optimization steps
6. Desktop entry configuration
7. Verification and troubleshooting

For issues not covered in this guide, consult the official Blackmagic Design support forums.
