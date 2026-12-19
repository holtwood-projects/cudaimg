**English** | [中文](#chinese)

<a id="top"></a>

# cudaimg

A CUDA image-processing practice project written in modern C++17. It implements common operators from scratch and checks key operators pixel by pixel against CPU reference code. The goal is to learn GPU programming carefully, not to replace OpenCV `cv::cuda`.

## What is implemented

The main learning path moves from simple memory access to more realistic GPU work:

1. Scalar pixel operations and 2D thread mapping
2. `uchar4` vectorized reads and writes
3. Convolution with shared-memory tiles and halo cells
4. Separable convolution
5. Histograms with block-local storage and atomic reduction
6. Bilinear image resizing
7. A multi-stream asynchronous pipeline

Additional modules cover morphology, thresholding, Gaussian/median/bilateral filters, geometric transforms, and RGB / grayscale / HSV / YUV conversion.

Convolution, filter, and morphology tests include small hand-written CPU references and compare selected GPU operators pixel by pixel; other tests use fixed inputs, invariants, and expected small-case outputs. GPU memory and streams are wrapped with RAII types such as `DeviceBuffer` and `ExecutionContext`.

## Build and test

Requirements: CUDA Toolkit 11.0+, CMake 3.18+, and a C++17 compiler. An NVIDIA GPU is needed to run GPU examples and tests, not for compilation itself.

```bash
git clone https://github.com/holtwood-projects/cudaimg.git
cd cudaimg
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)

ctest --test-dir build --output-on-failure
```

Examples:

```bash
./build/bin/example_01_pixel        # pixel operations
./build/bin/example_02_convolution  # convolution
./build/bin/example_03_histogram    # histogram
./build/bin/pipeline_example        # asynchronous pipeline
```

## Small example

```cpp
#include "cudaimg/cudaimg.hpp"
using namespace cudaimg;

int main() {
    HostImage host = ImageUtils::createHostImage(1920, 1080, 3);
    // fill host.data ...

    ImageProcessor proc;
    CudaImage gpu = proc.loadFromHost(host);
    CudaImage blurred = proc.gaussianBlur(gpu, 5, 1.5f);
    CudaImage edges = proc.sobelEdgeDetection(blurred);
    HostImage result = proc.download(edges);
}
```

Asynchronous mode queues work on CUDA streams; call `proc.synchronize()` before reading the result.

## Repository layout

```text
include/cudaimg/   public headers and RAII wrappers
src/               CUDA kernels and host-side implementation
tests/             GoogleTest checks, including CPU references for selected operators
examples/          runnable examples
benchmarks/        simple benchmark tools
docs/              implementation notes and pitfalls
```

Useful documents:

- [Operator implementation notes](docs/learning-path.md)
- [CUDA concepts quick reference](docs/cuda-concepts.md)
- [Pitfalls and design notes](docs/pitfalls.md)
- [Build and test guide](docs/build-and-test.md)

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# cudaimg

一个用现代 C++17 写的 CUDA 图像处理练习项目。它从零实现常见算子，并用 CPU 参考实现逐像素校验关键算子。项目目的是认真练习 GPU 编程，而不是替代 OpenCV `cv::cuda`。

## 已实现内容

主线按难度从简单访存走到更完整的 GPU 工程问题：

1. 标量像素操作和二维线程映射
2. `uchar4` 向量化读写
3. 使用 Shared Memory tile 和 Halo 区域的卷积
4. 可分离卷积
5. 块内局部直方图和原子归并
6. 双线性插值缩放
7. 多 CUDA Stream 异步流水线

扩展模块包括形态学、阈值分割、高斯 / 中值 / 双边滤波、几何变换，以及 RGB / 灰度 / HSV / YUV 转换。

卷积、滤波和形态学测试里包含小型手写 CPU 参考实现，会对部分 GPU 算子做逐像素对照；其他测试使用固定输入、不变量或小规模预期输出。显存和 Stream 由 `DeviceBuffer`、`ExecutionContext` 等 RAII 类型管理。

## 构建和测试

需要 CUDA Toolkit 11.0+、CMake 3.18+ 和支持 C++17 的编译器。编译本身不需要 NVIDIA GPU，但运行 GPU 测试和示例需要。

```bash
git clone https://github.com/holtwood-projects/cudaimg.git
cd cudaimg
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)

ctest --test-dir build --output-on-failure
```

示例程序：

```bash
./build/bin/example_01_pixel        # 像素操作
./build/bin/example_02_convolution  # 卷积
./build/bin/example_03_histogram    # 直方图
./build/bin/pipeline_example        # 异步流水线
```

## 简单示例

```cpp
#include "cudaimg/cudaimg.hpp"
using namespace cudaimg;

int main() {
    HostImage host = ImageUtils::createHostImage(1920, 1080, 3);
    // 填充 host.data ...

    ImageProcessor proc;
    CudaImage gpu = proc.loadFromHost(host);
    CudaImage blurred = proc.gaussianBlur(gpu, 5, 1.5f);
    CudaImage edges = proc.sobelEdgeDetection(blurred);
    HostImage result = proc.download(edges);
}
```

异步模式会把任务提交到 CUDA stream；读取结果前先调用 `proc.synchronize()`。

## 仓库结构

```text
include/cudaimg/   公开头文件和 RAII 封装
src/               CUDA kernel 与主机端实现
tests/             GoogleTest 校验，部分算子含 CPU 参考实现
examples/          可运行示例
benchmarks/        简单基准工具
docs/              实现笔记和踩坑记录
```

推荐阅读：

- [算子实现笔记](docs/learning-path.md)
- [CUDA 概念速查](docs/cuda-concepts.md)
- [踩坑与设计记录](docs/pitfalls.md)
- [构建和测试指南](docs/build-and-test.md)

## 许可证

[MIT](LICENSE)
