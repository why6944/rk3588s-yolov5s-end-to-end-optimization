# OrangePi RK3588 移植说明

> 本文保留早期板端移植与调试记录。当前入口为 `src/main.cpp`，构建产物仍为 `build/app`；当前目录与脚本说明见 [目录结构与复现](../目录结构与复现.md)。

本文档记录将此项目从友善（YouShan）RK3588 开发板移植到 OrangePi RK3588 开发板时，需要额外进行的环境配置步骤。

---

## 移植前必须执行的环境配置

### 1. 安装 OpenCL 开发依赖

OrangePi 系统默认只安装了 OpenCL 运行时（`libOpenCL.so.1.0.0`），缺少：

- `libOpenCL.so` 符号链接（CMake `find_package(OpenCL)` 依赖此链接定位库）
- OpenCL 头文件（`/usr/include/CL/cl.h`）

不执行此步骤，CMake 配置阶段会报错：

```
Could NOT find OpenCL (missing: OpenCL_LIBRARY OpenCL_INCLUDE_DIR)
```

**解决方法：**

```bash
sudo apt install ocl-icd-opencl-dev opencl-headers
```

安装完成后，系统会自动创建 `/usr/lib/aarch64-linux-gnu/libOpenCL.so` 符号链接并安装头文件，无需手动操作。

## 完整构建与运行流程（OrangePi）

从项目根目录构建。动态库路径以项目目录为基准，验收示例使用 USB 摄像头。

不带注释版本

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j4

export LD_LIBRARY_PATH="$PWD/3rdparty/librknn_api/aarch64:$PWD/3rdparty/rga/RK3588/lib/Linux/aarch64:$LD_LIBRARY_PATH"
cd build
./app --mode snapshot --camera-id 0 --snapshot-frame 0
```

带中文注释版本

```bash
# 从项目根目录配置并编译 Release 版本
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j4

# 加载仓库提供的板端运行库，并进入程序运行目录
export LD_LIBRARY_PATH="$PWD/3rdparty/librknn_api/aarch64:$PWD/3rdparty/rga/RK3588/lib/Linux/aarch64:$LD_LIBRARY_PATH"
cd build

# USB 摄像头取首帧并生成检测截图
./app --mode snapshot --camera-id 0 --snapshot-frame 0
```

检测截图位于 `debug_records/snapshot.png`。

---

## 与友善板的差异说明

| 项目 | 友善 RK3588 | OrangePi RK3588 |
|------|-------------|-----------------|
| OpenCL 运行时 | 预装（含 `.so` 链接和头文件） | 只有运行时，缺开发包 |
| 第三方库路径 | 已在系统路径或预配置 | 需手动设置 `LD_LIBRARY_PATH` |
| 代码/CMake | 无需修改 | 无需修改 |

---
