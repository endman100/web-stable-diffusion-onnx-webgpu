# web-stable-diffusion-onnx-webgpu

Standalone browser tool for Stable Diffusion ONNX WebGPU inference.

GitHub Pages URL:

https://endman100.github.io/web-stable-diffusion-onnx-webgpu/

## Notes

- This is a pure frontend HTML/CSS/JavaScript app.
- Tokenizer and scheduler metadata are stored locally in this repository.
- Large ONNX model files are downloaded by the browser from the configured Hugging Face source and are not stored in this repository.
- Browser cache uses OPFS and the tool's existing local caching flow.
