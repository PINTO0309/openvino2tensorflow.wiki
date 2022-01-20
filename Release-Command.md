```bash
cd ~
APPVER=v1.27.6
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Add **`onnxruntime-extensions`**
  - [How to export from TensorFlow to ONNX by importing extra_opset, etc.](https://zenn.dev/pinto0309/scraps/a46835a40c91f5)' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.2.1-ga-20211214_1-1_amd64.deb \
${PACK}/tensorflow-2.8.0rc0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.8.0rc0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```