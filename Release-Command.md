```bash
cd ~
APPVER=v1.18.2
PACK=${PWD}/packages/openvino2tensorflow

cd git/openvino2tensorflow
gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- Support for Transpose and Reshape extrapolation (Add, BiasAdd, AddN, Concat, Multiply, Interpolate, Pad, GroupConvolution, Gather, ReduceMean, ReduceMax, ReduceMin, ReduceSum, ReduceProd, ReduceL2, Range, Divide, FloorMod, Power, Subtract, Unsqueeze, Equal, NotEqual, GreaterEqual, Less, LessEqual, Select, LogicalAnd, LogicalNot, LogicalOr, Broadcast, MVN, NonZero, Sqrt, SquaredDifference, FakeQuantize, Tile, Gelu, NormalizeL2)' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0-cp38-none-linux_x86_64.whl
```