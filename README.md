# 🎄 Aurora Noël · 极光粒子圣诞树

点开链接即可观看（手机电脑均可，无需安装）：

**https://wonyoung-coder.github.io/christmas-tree/**

- 47,817 个实时粒子 · Three.js · WebGL 2 · 单文件离线可运行
- 粒子从星系旋涡汇聚成圣诞树，极光流动、飘雪、萤火游走
- 拖动旋转 · 滚轮缩放 · 点击夜空放烟花
- 点击「音乐」播放 Web Audio 实时合成的八音盒《Jingle Bells》
- 圣诞快乐 🎄

源码来自 [Asxiangeshennan/3D-Glowing-Particle-Christmas-Tree](https://github.com/Asxiangeshennan/3D-Glowing-Particle-Christmas-Tree)（MIT License）。

## 本仓库的改动（基于原版）

- 去掉了树下的冰湖镜像倒影
- 入场动画加长到 7 秒：粒子从更远的银河带更大螺旋飞入，相机从高处俯冲推进，标题停留更久
- 增加粉色元素：粉色极光带、粉/玫瑰色彩球与花环、粉色星轨与魔法阵、粉色萤火与星尘、粉紫烟花、粉色标题渐变与按钮高光

## 第二轮改动

- **运镜**：18 秒 5 镜头分镜路径（高空建立 → 俯冲 → 低机位仰角 → 环绕上升 → 星顶特写 → 拉回最终构图），用户拖动即接管
- **左侧代码面板**：毛玻璃编辑器逐字敲出 Python 圣诞树代码（语法高亮 + 光标 + 行号），每敲完一行树脉动一次；桌面端树被推到右半屏，敲完后面板滑走、画面回中，标题再登场；手机端为底部面板、树上移
