# Mac mini · Inside

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

在浏览器里拆开一台 2024 款 M4 Mac mini。拖动滑块分离六组部件，点选模型查看中文说明，或打开自动导览，跟着讲解看一遍内部结构。

这是一个使用 Three.js 参数化建模的教学项目。外观参考官方机身比例，内部结构和拆解动作经过简化。请勿将动画当作实际维修步骤。

## 本地启动

需要 Node.js 22.13 或更新版本，首次安装依赖时需要网络。进入仓库根目录运行以下命令。

```sh
npm ci
npm run dev -- --port 4317
```

打开 [localhost:4317](http://localhost:4317/)，保持终端运行，按 `Ctrl+C` 停止服务。macOS 用户也可以双击 [启动 Mac mini.command](./启动%20Mac%20mini.command)，脚本会在缺少依赖时安装并尝试打开页面。

## 建议的探索路线

1. **先看外观。** 拖动旋转模型，滚轮或双指缩放。用侧边按钮切到前视图、后视图和俯视图，观察接口与机身比例。
2. **再看内部。** 点击「一键拆解」或拖动「拆解程度」。开启「部件标注」，从模型或列表中依次选择铝金属外壳、内置电源、主板与 M4 芯片、SSD 存储模块、风扇与散热器、底盖与通风结构。
3. **跟着讲解复习。** 开启自动导览，或用前后箭头逐项查看。点击喇叭可朗读当前部件的讲解，朗读期间自动导览会暂停。
4. **回到整机。** 点击「组装还原」合拢部件。模型获得键盘焦点后，可用 `+` 和 `-` 缩放，`Home` 复位。

模型、材质和字体在本地生成或加载。中文朗读依赖浏览器语音服务和系统语音。若 3D 区域无法显示，请检查 WebGL 支持和硬件加速，仍可从部件列表阅读文字说明。

## 开发与贡献

| 修改目标 | 入口 |
| --- | --- |
| 部件文案、讲解顺序 | [parts.ts](./app/components/parts.ts) |
| 几何结构、相机、光照与拆解动画 | [mac-scene.ts](./app/components/mac-scene.ts) |
| 视角控制、导览与语音 | [page.tsx](./app/page.tsx) |
| 桌面与移动布局 | [globals.css](./app/globals.css) |

```sh
npx tsc --noEmit
npm run build
```

支持 WebMCP 的浏览器还可以使用 `get_mac_mini_state` 和 `configure_mac_mini`。普通浏览器无需配置这两个接口。

提交模型调整时，请附同一视角下的组装和拆解截图。修订硬件描述时请给出来源，并注明适用的机型与年份。

## 资料来源与范围

- [Apple：Mac mini (2024) 技术规格](https://support.apple.com/zh-cn/121555)
- [iFixit：Mac mini 2024 拆解](https://www.ifixit.com/News/104302/all-hail-the-return-of-upgradeable-storage-mac-mini-2024-teardown)

模型展示外壳、电源板、主板与 M4、存储模块、风扇和散热器、底盖。布局、元件形状与拆解运动经过简化；省略了部分线缆、屏蔽罩与紧固件。拆解展示顺序按功能组织，不等同于真实拆卸顺序。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
