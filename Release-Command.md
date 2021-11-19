```bash
cd ~
APPVER=v1.25.4
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Corresponding to the transformation of the final output layer of **`ndarray`**
  - Due to limitations in the TensorFlow specification, models with ndarray as the final layer cannot be transformed, so the final layer ndarray is now output as a *.npy file as a workaround. * is the sequential number of the file when it is output.' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.0.6-ea-20210922_1-1_amd64.deb \
${PACK}/tensorflow-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```