```bash
APPVER=v1.15.2
PACK=${PWD}/packages/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Fixed a connection order bug when the destination of a skip connection was **`Concat`**.
- Fixes https://github.com/PINTO0309/openvino2tensorflow/issues/48' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu1804-cuda11.1-trt7.2.1.6-ga-20201007_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0rc1-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0rc1-cp38-none-linux_x86_64.whl
```