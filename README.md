## 项目使用说明（CMake + VS Code）

本项目目前只有一个测试程序 `main.cpp`，用于输出 Hello World，方便你熟悉 CMake 和 VS Code 的基本操作。

---

### 一、环境准备

- **必备工具**
  - CMake（你已经通过 Scoop 安装好了）
  - C++ 编译器（任选其一）
    - Visual Studio / Build Tools（自带 MSVC 编译器）
    - 或 MinGW / MSYS2 / WSL 下的 g++
- **推荐 VS Code 插件**
  - `C/C++`（微软官方，智能提示、调试）
  - `CMake Tools`（管理 CMake 配置、构建、调试）
  - *可选*：`Code Runner`（快速运行简单代码片段）

---

### 二、命令行方式编译运行

在项目根目录（`Vector-LLM-CPP`）打开 PowerShell：

```powershell
mkdir build
cd build
cmake ..          # 生成工程（Visual Studio 工程或 Makefile 等）
cmake --build .   # 编译
cd ../
./main.exe
```

如果使用的是 Visual Studio 生成器，默认是多配置工程，编译后可执行文件在：

- `build/Debug/hello.exe`

运行：

```powershell
cd build/Debug
./hello.exe
```

终端应输出：

```text
Hello, World!
```

如需 Release 版本：

```powershell
cd build
cmake --build . --config Release
# 可执行文件在 build/Release/hello.exe
```

---

### 三、在 VS Code 中编译 / 调试

1. **打开项目文件夹**
   - 在 VS Code 中选择“文件 → 打开文件夹”，选中 `Vector-LLM-CPP`。

2. **安装插件**
   - 在扩展市场安装：
     - `C/C++`
     - `CMake Tools`

3. **用 CMake Tools 配置工程**
   - 左下角会出现 CMake 状态栏（或者使用命令面板 `Ctrl+Shift+P` 输入 `CMake: Configure`）。
   - 首次运行时选择一个编译器（MSVC 或 g++）。
   - 配置完成后会自动在 `build` 目录生成工程文件。

4. **构建工程**
   - 使用状态栏里的 **Build** 按钮，或命令面板执行 `CMake: Build`。
   - 编译成功后，`build/Debug` 下会出现 `hello.exe`。

5. **运行 / 调试**
   - 安装好 `C/C++` 和 `CMake Tools` 后，可以：
     - 在 CMake Tools 的面板中选择 `hello` 目标，点击“Debug”或“Run”。
     - 或者使用已配置好的 `.vscode/launch.json`，按 `F5` 启动调试。

---

### 四、直接运行代码片段的方案

对于简单的、非 CMake 工程的小片段测试，可以使用 VS Code 插件 **Code Runner**：

1. 在扩展市场安装 `Code Runner`。
2. 打开一个简单的 `xxx.cpp` 文件（最好是单文件、小示例）。
3. 选中要运行的代码，或将光标放在文件中，点击右上角的 **“运行代码”** 按钮，或使用快捷键：
   - `Ctrl+Alt+N`（运行）
   - `Ctrl+Alt+M`（停止）
4. Code Runner 会自动调用编译器编译并在下方终端显示输出。

> 注意：对于本项目这种基于 CMake 的工程，**建议仍然用 CMake + CMake Tools 来编译运行**；Code Runner 更适合随手测试一小段代码。

---

如果你希望，我可以进一步帮你把 VS Code 的调试配置（`.vscode/launch.json` 和 `tasks.json`）调到一键 F5 就能进断点调试的状态。


