```bash
cd ~
APPVER=v1.29.6
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Applying NCHW<->NHWC transposition to **`Subtract`** 4D constant
- OpenVINO 2022.1 Added logic to ignore the second output of MaxPool with opset=8' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.3.0-ga-20220113_1-1_amd64.deb \
${PACK}/tensorflow-2.8.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.8.0-cp38-none-linux_x86_64.whl \
${PACK}/onnxruntime_gpu-1.11.0-cp38-none-linux_x86_64.whl
```