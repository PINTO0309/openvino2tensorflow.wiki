```bash
cd ~
APPVER=v1.17.0
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Add **`Transpose`** or **`Reshape`** just before the operation specified by layer_id
- Upgraded the JSON format version of weight_replacement_config to version 2.' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0rc1-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0rc1-cp38-none-linux_x86_64.whl
```