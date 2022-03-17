# Hello World!
NOTE: Not Tested  
NOTE: based on https://github.com/openvinotoolkit/openvino/wiki  
1. git clone openvino; cd openvino
2. git submodule update --init --recursive
3. chmod +x install_build_dependencies.sh; ./install_build_dependencies.sh
4. mkdir build && cd build
5. cmake -DCMAKE_BUILD_TYPE=Debug ..
6. make -j12 #NOTE: Too many thread kills cc1plus by Out of Memory
7. Write `slog::info << "hello world" << slog::endl;` to openvino/samples/cpp/hello_classification/main.cpp
8. make -j12
9. ./bin/intel64/Debug/hello_classification #done

Trouble Shooting  
* git submodule error: RPC failed; curl 56 GnuTLS recv error [TL;DR] unexpectedly
  * git config --global http.postBuffer 1048576000
* When running `make`, cc1plus dies.
  * Causation: Out of Memory
  * make -j4 (or even lower thread count)

# Hello Classification!
1. ./thirdparty/open_model_zoo/tools/model_tools/downloader.py --name squeezenet1.1 --output_dir ./models
2. cd openvino/tools/mo/
3. pip install -e .
4. python3 -m mo --input_model models/public/squeezenet1.1/squeezenet1.1.caffemodel --data_type FP16 --output_dir models/optimized
5. cd ~/openvino
6. wget https://storage.openvinotoolkit.org/data/test_data/images/cat.jpg -P ./inputs
7. sudo ./bin/intel64/Debug/hello_classification models/optimized/squeezenet1.1.xml inputs/cat.jpg GPU
