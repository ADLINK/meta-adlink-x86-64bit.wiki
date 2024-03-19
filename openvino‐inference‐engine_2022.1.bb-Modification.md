
Due to change in openapi-src github branches, please do the below changes in your build in order to build openvino successfully 

```sh
#cd meta-intel/dynamic-layers/openembedded-layer/recipes-support/opencv
```

open the openvino-inference-engine_2022.1.bb and do the below changes 

```sh
Change this below line  
git://github.com/oneapi-src/oneDNN.git;protocol=https;destsuffix=git/src/plugins/intel_gpu/thirdparty/onednn_gpu;name=onednn;branch=master \  
to  
git://github.com/oneapi-src/oneDNN.git;protocol=https;destsuffix=git/src/plugins/intel_gpu/thirdparty/onednn_gpu;name=onednn;branch=main \
```