``` bat
@echo off

cmake -S . -B b-d-s -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=i-d-s -DLIBRARY_TYPE=STATIC -DMSVC_STATIC_RUNTIME_LIBRARY=ON -DBoost_DIR= -G "NMake Makefiles"
cmake --build b-d-s
cmake --install b-d-s

cmake -S . -B b-s -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=i-s -DLIBRARY_TYPE=STATIC -DMSVC_STATIC_RUNTIME_LIBRARY=ON -DBoost_DIR= -G "NMake Makefiles"
cmake --build b-s
cmake --install b-s

cmake -S . -B b-d -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=i-d -DLIBRARY_TYPE=SHARED -DMSVC_STATIC_RUNTIME_LIBRARY=OFF -DBoost_DIR= "NMake Makefiles"
cmake --build b-d
cmake --install b-d
```

``` bash
#!/bin/bash

cmake -S . -B build-static -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=install-static -DLIBRARY_TYPE=STATIC \
  -DMSVC_STATIC_RUNTIME_LIBRARY=OFF \
  -DBoost_DIR= -G "Unix Makefiles" || exit 1
cmake --build build-static || exit 1
(cd build-static && make install) || exit 1

cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=install -DLIBRARY_TYPE=SHARED \
  -DMSVC_STATIC_RUNTIME_LIBRARY=OFF \
  -DBoost_DIR= -G "Unix Makefiles" || exit 1
cmake --build build || exit 1
(cd build && make install) || exit 1
```