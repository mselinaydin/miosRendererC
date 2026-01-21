My ray tracing project. Now with Metal support! Denoising with AI (Intel Open Image Denoise)! PyTorch C++ support integrated!

## Dependencies

### macOS
If you're on macOS, you need to install libomp (OpenMP library) which is required by PyTorch:
```bash
brew install libomp
```

### Building and Running

To run the project in its simplest form:
Go to root directory of the project in terminal and do these

- mkdir build
- cd build
- cmake ..
- make
- ./miosRenderer

**Note:** The first time you run cmake, it will automatically download LibTorch (PyTorch C++ library) which may take a few minutes depending on your internet connection.

To show images on screen using Metal:

- ./miosRenderer -s

To run oidn denoiser:

- ./miosRenderer -d

Output will show up as "outputImage.ppm" in build folder if you choose to don't show it on screen.

Denoising output will show up as "denoisedOutputImage.ppm" in build folder.

Output image before denoising:
<img width="1200" height="675" alt="outputImage" src="https://github.com/user-attachments/assets/ee992e28-5360-42fe-a0ec-b8075f6a15eb" />

Output image after denoising:
<img width="1200" height="675" alt="denoisedOutputImage" src="https://github.com/user-attachments/assets/bff5ba6b-bda7-45ce-834a-d717d8ef5fd8" />



