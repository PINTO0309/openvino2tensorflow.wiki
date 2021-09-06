```bash
cd ~
APPVER=v1.20.0
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Added the ability to specify output layers. When you want to debug the output values of each operation, you can now censor the output of the model with the specified LayerID. https://github.com/PINTO0309/openvino2tensorflow#6-10-ability-to-specify-an-output-layer-for-debugging-the-output-values-of-the-model' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0-cp38-none-linux_x86_64.whl
```