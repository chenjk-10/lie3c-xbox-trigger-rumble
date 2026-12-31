# 猎3C Xbox 扳机震动测试

一个纯前端的本地测试页，用于测试 **8BitDo 猎户座 3C+ Xbox 有线版** 的按键、扳机行程，以及很多主流测试器测不到的**左右扳机马达独立震动**。

**在线使用：** <https://chenjk-10.github.io/lie3c-xbox-trigger-rumble/>

> 非官方工具，与八位堂无关。仅用于测试，不修改手柄固件或配置。

## 适用范围

- 手柄：**8BitDo 猎户座 3C+ Xbox 有线版**（Ultimate 3C+ Wired Controller for Xbox，USB `VID 2DC8 / PID 2070`）
- 测试环境：Windows 11（26H2，Build 26300）、Microsoft Edge 159、手柄固件 1.02
- 其他 Xbox 手柄未验证；3C+ **无线版**（青春竞技版）的扳机振动与握把马达同频，不能独立测试，**不适用**本页面。

## 为什么主流测试器测不了扳机震动

- **Hardware Tester / Gamepad Tester**（gamepad-tester.com）：当前 JS 只调用 `playEffect("dual-rumble", ...)`，没有 `trigger-rumble`，只能驱动握把主马达。
- **SDL 2.28.2**（例如 GoBingTest）：对这只手柄调用 `SDL_JoystickRumbleTriggers` 返回 `-1`（"Controller isn't correlated yet"），而主马达的 `SDL_JoystickRumble` 返回 `0`。
- **Windows 自带 joy.cpl**：只有按键/轴测试，没有震动测试。
- 浏览器 **Gamepad API 的 `trigger-rumble`**（Chrome/Edge 126+）走 Windows.Gaming.Input，可以独立驱动左右扳机马达；本页面用的就是这个接口。

注意：部分较新的 WGI 工具（如 Microsoft Store 的 Game Controller Tester）也能测 impulse trigger；不是所有软件都不行，只是常见的主流网页/桌面测试器没有实现这条路径。

## 使用

1. 用 **Microsoft Edge 或 Chrome 126+** 打开 `index.html`（Windows 下也可以双击 `open-in-edge.cmd`）。
2. 按一下手柄任意键，等待页面显示“已连接”。
3. 测试按键：按手柄上的标准键，对应按键会变蓝；LT/RT 会显示行程。
4. 测试扳机震动：点击“左扳机（trigger-rumble）”或“右扳机（trigger-rumble）”。
   - 日志里显示 `complete` 表示浏览器执行了该效果。
   - 需要浏览器支持 `trigger-rumble`（Edge/Chrome 126+）。
5. 停止：点击“停止”，或等待效果自动结束。

## 按键说明

- 页面显示的是标准 Gamepad API 映射：A/B/X/Y、LB/RB、LT/RT、View/Menu、LS/RS、十字键、Guide。
- **L4/R4/PL/PR** 是手柄固件里的可映射扩展键，需要先在手柄上映射成标准键（如 L3/R3）才会在页面里亮起。映射方法见手柄说明书：按住扩展键 → 按一个标准键 → 按方块键；清除：按住扩展键 + 方块键。
- **Share、Xbox、方块键、星号键**不会被网页 Gamepad API 直接报告，页面里不会亮。

## 与 Steam Input 的关系

- 本页面不经过 Steam Input，直接使用浏览器的 Gamepad API / Windows.Gaming.Input。
- Steam 的全局 Xbox 支持（`SteamController_XBoxSupport`）可能影响 **Steam 游戏**里的原生扳机震动：如果游戏本身支持 Xbox impulse trigger，但通过 Steam Input 运行，震动可能被统一成 XInput 两马达。测试这类游戏时，请在游戏属性 → 控制器里**禁用 Steam Input**。
- 本页面不受此设置影响。

## 已知限制

- 纯前端页面，不能发送键盘/鼠标宏；它的用途是测试，不是按键映射工具。
- 浏览器需要支持 `trigger-rumble`（Edge/Chrome 126+）；Firefox 等浏览器可能不支持。
- 不同手柄/驱动对 `trigger-rumble` 的支持不同；本项目只针对猎户座 3C+ Xbox 有线版测试。
- 页面不会上传任何数据，所有操作都在本地浏览器内完成。

## 许可

MIT License，作者 [chenjk-10](https://github.com/chenjk-10)。
