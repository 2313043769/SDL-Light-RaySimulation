## 中文
- 基于 C 语言与 SDL2 实现的二维光线投射光影模拟项目，学习向演示程序。
- 使用大量放射状光线模拟光源发射光束，演示光线与障碍物的相交效果。
## 项目特性
- 从光源点生成径向放射状光线
- 鼠标拖拽移动光源，光线跟随光源实时更新
- 障碍物球体自动上下往复运动
- 光线主色 + 模糊光晕双层绘制，模拟发光效果
- 基础圆形填充绘制函数
- 检测光线与圆形障碍物碰撞，光线碰到物体即终止
- 窗口事件循环，支持关闭窗口退出程序
## 操作说明
- 鼠标拖动：移动白色光源圆点，光束会跟随光源位置变化
- 关闭窗口：退出模拟程序
## 运行要求
- 支持 Windows / Linux /macOS，依赖 SDL2 库
- C99 及以上 C 语言编译器 (GCC/Clang/MSVC)
- 需要链接 SDL2 开发库
## 编译构建
- 单文件 C 源码，需要配置 SDL2 头文件与库文件路径进行编译。

## English
- A 2D light ray‑casting simulation demo written in C with SDL2, created for learning purposes.
- Emits massive radial rays from the light source to demonstrate ray‑obstacle intersection.
## Features
- Generate radial rays radiating outward from the light source point
- Drag mouse to move light source, rays update in real‑time
- Obstacle circle bounces automatically up and down
- Dual‑layer rendering with main ray color and blur glow for lighting effect
- Basic circle filling rendering function
- Detect intersection between rays and circular obstacle; rays terminate upon collision
- Window event loop, exit by closing the window
## Controls
- Mouse Drag: Move the white light source dot, light beams follow the source
- Close Window: Exit the simulation
## Requirements
- Cross‑platform (Windows / Linux / macOS), depends on SDL2 library
- C compiler supporting C99 or later (GCC / Clang / MSVC)
- SDL2 development library required
## Build
- Single‑file C source code. Compile with properly configured SDL2 header and library paths.
