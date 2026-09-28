# AGENTS.md — cudaimg

基于现代 C++17 与 CUDA 从零实现的轻量级 GPU 图像处理实验场（个人练手项目）：以常见图像算子为载体实践 GPU 编程，每个 GPU kernel 均配有纯 CPU 黄金参考实现，并用 GoogleTest 逐像素/逐通道对比验证。

## 常用命令

```bash
# 配置 + 构建（stb、GoogleTest 经 FetchContent 自动拉取，首次构建需联网）
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)

# 运行全部单元测试（无 GPU 时 GPU 用例自动 SKIP）
ctest --test-dir build --output-on-failure
ctest --test-dir build --output-on-failure -R 'ImageIO'  # 仅 CPU 路径测试（必须通过）

# 运行示例程序
./build/bin/example_01_pixel        # Lv1-2 像素运算与向量化
./build/bin/example_02_convolution  # Lv3-4 卷积 / 可分离卷积
./build/bin/example_03_histogram    # Lv5 直方图
./build/bin/pipeline_example        # Lv7 多流异步流水线

# 基准测试（默认关闭，需显式开启后重新配置构建）
cmake -S . -B build -DBUILD_BENCHMARKS=ON && cmake --build build -j$(nproc)
./build/bin/cudaimg_benchmark
```

常用构建选项：`BUILD_TESTS=ON`、`BUILD_EXAMPLES=ON`、`BUILD_BENCHMARKS=OFF`、`CUDAIMG_ENABLE_IO=ON`（stb 图像文件 I/O）。

## 代码结构

- `include/cudaimg/cudaimg.hpp` — 统一头文件入口（`namespace cudaimg`），引入即可使用全部功能
- `include/cudaimg/core/`、`src/core/` — `Image` / `DeviceBuffer` / `ExecutionContext`（RAII 管理显存与 CUDA Stream）、`cuda_error`、设备端共享工具 `device_kernels.cuh`
- `include/cudaimg/operators/`、`src/operators/` — 各算子 GPU kernel 与对应 CPU 参考实现（像素运算、卷积、直方图、缩放、形态学、阈值、滤波、几何、色彩空间）
- `include/cudaimg/processing/`、`src/processing/` — `ImageProcessor` 门面（Sync/Async 模式）与 `PipelineProcessor`（Lv7 异步流水线）
- `include/cudaimg/io/`、`src/io/` — `ImageIO`，基于可选 header-only stb
- `tests/` — GoogleTest 单元测试，按 core / operators / processing / io 分目录
- `examples/` — 由浅入深的可运行示例（`01_pixel.cu`、`02_convolution.cu`、`03_histogram.cu`、`pipeline_example.cpp`）
- `benchmarks/` — 自包含手写计时基准（10 次预热 + 100 次计时取平均）
- `docs/` — 中文文档：`learning-path.md`（实现记录）、`cuda-concepts.md`（概念与源码映射）、`pitfalls.md`（踩坑）、`build-and-test.md`（构建测试指南）

## 关键约束

- 工具链：C++17（CXX 与 CUDA 均为 17）、CUDA Toolkit 11.0+、CMake 3.18+；运行测试/示例需 NVIDIA GPU（CC 7.5+），纯编译不需要 GPU
- GPU 架构：CMake 3.24+ 默认 `CMAKE_CUDA_ARCHITECTURES=native`，否则回退 `75;80;86;89`
- 测试框架：GoogleTest v1.14.0（FetchContent）；`tests/core/test_main.cpp` 自带 main，链接测试只能用 `GTest::gtest`，不得链接 `GTest::gtest_main`（main 重复定义会链接失败）
- 无 GPU 环境下 GPU 测试用 `GTEST_SKIP()` 跳过；CI（`nvidia/cuda:12.4.1-devel-ubuntu22.04` 容器，无 GPU）只验证编译通过、ImageIO CPU 测试与代码格式
- 格式：clang-format（LLVM 风格、2 空格缩进、80 列），CI 对 .h/.hpp/.cpp/.cu/.cuh 执行 `clang-format --dry-run --Werror`
- 源文件在 CMakeLists.txt 中显式列出：新增源码/测试需手动加入 `cudaimg` 库或 `cudaimg_tests` 目标；新增算子须附 CPU 参考实现，并通过逐像素对齐的单元测试

## 文档约定

- CHANGELOG.md：面向用户的变更在合入时写入 [Unreleased]（Keep a Changelog zh-CN 格式）
- 文档全中文
