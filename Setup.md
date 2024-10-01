# 1. Requirements

To develop for Holovibes, ensure you have the following software installed:

- GIT
- CMake
- Visual Studio 2022 with C++ Desktop Development
- CUDA 12.6
- Python 3.8.10
- NSIS
- Conan 2.7.0

# 2. Initial setup

1. **Install GIT** from [here](https://github.com/git-for-windows/git/releases/download/v2.43.0.windows.1/Git-2.43.0-64-bit.exe).
2. **Install Visual Studio 2022** from [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false).
   - The minimum requirements in _Components_ (installable from Visual Studio installer) are the following:
      - Desktop applications in C++

   - The minimum requirements in _Individual Components_ (installable from Visual Studio installer) are the following:
      - C++ AddressSanitizer
      - MSVC vXXX - VS XXXX C++ x64/x86 build tools (Latest)
      - MSVC vXXX - VS XXXX C++ Spectre-mitigated Libs (Latest)
3. **Install CUDA 12.6** from [here](https://developer.download.nvidia.com/compute/cuda/12.6.1/local_installers/cuda_12.6.1_560.94_windows.exe)

4. **Add Paths to PATH Environment Variables**:
   - `C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin`
   - **Depending on your VS version (commonly *Community*):**
      - `C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.41.34120\bin\Hostx64\x64`
      - `C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.41.34120\bin\Hostx64\x86`
      **OR**
      - `C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Tools\MSVC\14.39.33519\bin\Hostx64\x64`
      - `C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Tools\MSVC\14.39.33519\bin\Hostx64\x86`
   - `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.6\bin`
5. **Reboot your PC**.
6. **Install Python 3.8.10** from [here](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe). Ensure to tick `Add Python 3.8 to PATH`.
7. **Install NSIS** from [here](https://sourceforge.net/projects/nsis/files/NSIS%203/3.09/nsis-3.09-setup.exe/download?use_mirror=netcologne&download=).
8. **Install Conan 2.7.0**:
   ```sh
   $ pip install conan && conan profile detect --force
   ```

>Bitflow frames grabber and euresys frames grabber SDKs must be installed on the computer when making a release executable or it will not contains the dll required to load the camera.
> - [BitFlow SDK 6.6](http://www.bitflow.com/downloads/bfsdk66.zip)
> - [Euresys EGrabber for Coaxlink](https://euresys.com/en/Support/Download-area)

# 3. Building the project

All commands (except cpack) must be run at the root of the project:

1. **Install Dependencies (once)**:
   ```sh
   $ conan install . --build missing --settings compiler.cppstd=20 --settings build_type=Release
   ```
   OR
   ```sh
   $ ./dev.py install
   ```

2. **Configure the CMake Project**:
   ```sh
   $ build\generators\conanbuild.bat && cmake --preset conan-release
   ```
   OR
   ```sh
   $ ./dev.py cmake
   ```

3. **Build the Project**:
   ```sh
   $ build\generators\conanbuild.bat && cmake --build --preset conan-release
   ```
   OR
   ```sh
   $ ./dev.py build
   ```

4. **Run the Project**:
   ```sh
   $ ./dev.py run
   ```

5. **Create an Installer (you must be in the build/bin folder)**:
   ```sh
   $ cpack
   ```
