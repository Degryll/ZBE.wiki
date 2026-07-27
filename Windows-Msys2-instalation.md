Ejecuta Msys2-ucrt64

Actualizar (más de una vez):
pacman -Syu

Instalar:
pacman -S --needed \
    mingw-w64-ucrt-x86_64-gcc \
    mingw-w64-ucrt-x86_64-clang \
    mingw-w64-ucrt-x86_64-cmake \
    mingw-w64-ucrt-x86_64-ninja \
    mingw-w64-ucrt-x86_64-ccache \
    mingw-w64-ucrt-x86_64-clang-tools-extra \
    mingw-w64-ucrt-x86_64-cppcheck \
    mingw-w64-ucrt-x86_64-doxygen \
    mingw-w64-ucrt-x86_64-graphviz \
    mingw-w64-ucrt-x86_64-gcovr \
    git

- Añadir al path:

C:\msys64\ucrt64\bin
C:\msys64\usr\bin

