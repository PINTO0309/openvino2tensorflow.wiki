```bash
APPVER=v1.30.0

gh release create ${APPVER} \
--title "openvino2tensorflow ${APPVER}" \
--notes \
'- CUDA 11.6
- TensorRT 8.4.0
‐ cuDNN 8.4
- TensorFlow v2.9.0-rc0
- TensorFlow Lite v2.9.0-rc0
- PyTorch v1.11.0'
```