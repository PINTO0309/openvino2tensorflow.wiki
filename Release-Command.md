```bash
cd ~
APPVER=v1.20.1
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Fixed layer extrapolation process. **`Reshape`** and **`Transpose`** have been modified to give the highest priority to the extrapolated parameters when the parameters for transposition and shape change are extrapolated.' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0-cp38-none-linux_x86_64.whl
```