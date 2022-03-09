# Hello World!
NOTE: Not Tested  
NOTE: based on https://github.com/openvinotoolkit/openvino/wiki  
1. git clone openvino; cd openvino
2. git submodule update --init --recursive
3. chmod +x install_build_dependencies.sh; ./install_build_dependencies.sh
4. mkdir build && cd build
5. cmake -DCMAKE_BUILD_TYPE=Debug ..
6. make -j4 #Too many thread kills cc1plus by Out of Memor
7. Write `slog::info << "hello world" << slog::endl;` to openvino/samples/cpp/hello_classification/main.cpp
8. make -j4
9. ./bin/intel64/Debug/hello_classification #done

Trouble Shooting  
* git submodule error: RPC failed; curl 56 GnuTLS recv error [TL;DR] unexpectedly
  * git config --global http.postBuffer 1048576000
* When running `make`, cc1plus dies.
  * Causation: Out of Memory
  * make -j4 (or even lower thread count)

# Hello Classification!
pip install openvino-dev
(WIP)