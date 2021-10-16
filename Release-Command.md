```bash
cd ~
APPVER=v1.23.0
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Support for changing the **`axis`** of attribute values
    - **`Concat`**, **`SoftMax`**
- Added display of **`axis`** and **`indices`** values in the debug log
    - **`Squeeze`**, **`Unsqueeze`**, **`ReduceMean`**, **`ReduceMax`**, **`ReduceMin`**, **`ReduceSum`**, **`ReduceProd`**, **`ReduceL2`**' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```