```bash
cd ~
APPVER=v1.28.0
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Support for specifying **`extra_opset`** in ONNX. **`--onnx_extra_opset`** can be converted using an extended opset by specifying the following string. **`com.microsoft:1`** or **`ai.onnx.contrib:1`** or **`ai.onnx.ml:1`**
  - https://github.com/onnx/tensorflow-onnx/issues/1617
  - https://github.com/onnx/tensorflow-onnx/blob/master/tf2onnx/constants.py
  - https://github.com/microsoft/onnxruntime-extensions/blob/main/tutorials/tf2onnx_custom_ops_tutorial.ipynb
  - https://github.com/microsoft/onnxruntime-extensions' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.2.1-ga-20211214_1-1_amd64.deb \
${PACK}/tensorflow-2.8.0rc0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.8.0rc0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```