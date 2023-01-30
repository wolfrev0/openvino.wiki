# Build hello_classification
1. git clone openvino; cd openvino
2. git submodule init && git submodule update --recursive --force
3. chmod +x install_build_dependencies.sh; ./install_build_dependencies.sh
4. mkdir build && cd build
5. cmake -DCMAKE_BUILD_TYPE=Debug -GNinja ..  
위의 설정이 기본이고, 현재는 아래 옵션을 쓰고있다. OFF하는건 상관없고 ON할것을 안하면 문제있을듯?  
cmake -DENABLE_TESTS=ON -DCMAKE_BUILD_TYPE=Debug -DENABLE_CLDNN=ON -DENABLE_INTEL_GNA=OFF -DENABLE_INTEL_MYRIAD=OFF -DENABLE_INTEL_MYRIAD_COMMON=OFF -DENABLE_DEBUG_CAPS=ON -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=gold -DENABLE_OV_ONNX_FRONTEND=OFF -DENABLE_OV_TF_FRONTEND=OFF -DENABLE_OV_PADDLE_FRONTEND=OFF -GNinja ..  
아래는 릴리즈빌드  
cmake -DENABLE_TESTS=ON -DCMAKE_BUILD_TYPE=Release -DENABLE_CLDNN=ON -DENABLE_INTEL_GNA=OFF -DENABLE_INTEL_MYRIAD=OFF -DENABLE_INTEL_MYRIAD_COMMON=OFF -DENABLE_DEBUG_CAPS=ON -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=gold -DENABLE_OV_ONNX_FRONTEND=OFF -DENABLE_OV_TF_FRONTEND=OFF -DENABLE_OV_PADDLE_FRONTEND=OFF -GNinja ..
6. cd build && ninja -j$(nproc)
7. cd ..
8. ./bin/intel64/Debug/hello_classification #done

mkdir -p build && cd build && ninja -j$(nproc) ov_gpu_unit_tests openvino_intel_gpu_plugin onednn_gpu_build && cd .. && bin/intel64/Debug/ov_gpu_unit_tests --device_suffix=1 --gtest_filter=

# Hello Classification!
1. ./thirdparty/open_model_zoo/tools/model_tools/downloader.py --name squeezenet1.1 --output_dir ./models
2. cd openvino/tools/mo/
3. pip install -e .
4. python3 -m mo --input_model models/public/squeezenet1.1/squeezenet1.1.caffemodel --data_type FP16 --output_dir models/optimized
5. cd ~/openvino
6. wget https://storage.openvinotoolkit.org/data/test_data/images/cat.jpg -P ./inputs
7. sudo ./bin/intel64/Debug/hello_classification models/optimized/squeezenet1.1.xml inputs/cat.jpg GPU
