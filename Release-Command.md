```bash
cd ~
APPVER=v1.24.6
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Support for **`ShuffleChannels`**
  - **`PP-PicoDet`**
  - https://github.com/PaddlePaddle/PaddleDetection/tree/release/2.3/configs/picodet' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.0.6-ea-20210922_1-1_amd64.deb \
${PACK}/tensorflow-2.7.0rc1-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.7.0rc1-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```