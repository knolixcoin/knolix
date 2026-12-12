# Knolix Windows 64-bit Build Guide

This repository has been patched to compile on Windows 64-bit using MSYS2 and modern GCC (16.x).

## Prerequisites
Install MSYS2 and the following packages:
\`\`\`bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-qt5 unzip
\`\`\`

## Dependencies (Statically Compiled)
1. **OpenSSL 1.0.1b** (Configured with \`mingw64 no-asm\`, patched \`e_capi.c\`)
2. **Berkeley DB 4.8.30** (Configured with \`--enable-mingw --enable-cxx --disable-replication\`)
3. **Boost 1.53.0** (Built with \`cxxflags="-DBOOST_USE_WINDOWS_H -std=gnu++11"\`)
4. **MiniUPnPc 1.6** (Compiled with \`UPNP_STATICLIB\`)
5. **LevelDB** (Patched \`env_win.cc\` to use \`GetFileAttributesW\`)

## Compilation
\`\`\`bash
# Daemon
cd src
make -f makefile.mingw

# GUI
cd ..
qmake-qt5 Knolix-qt.pro
make -j4
\`\`\`
