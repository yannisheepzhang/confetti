# Confetti · 弹窗彩带调色台

[中文](#中文) · [English](#english) · [Git 操作指南 / Git guide](GIT.md) · [Sites 私有预览 / Private preview](https://confetti-yannisheep-243275.yuewen-desig-8628.chatgpt.site/)

## 中文

在手机竖屏预览里调试弹窗彩带，选好配色和轨迹后，复制可直接嵌入页面的 HTML 和 CSS。整个工具是一个 [index.html](index.html) 文件，无需安装依赖或构建。

### 快速开始

1. 下载并用现代浏览器打开 `index.html`，或访问上方需要权限的 Sites 预览。
2. 点击手机画面中的 **打开弹窗**，弹窗和彩带会同时出现。拖动底部进度条可以逐帧查看位置。
3. 选择动效，输入颜色并调整滑杆。点 **随机重排** 换一组轨迹和颜色分布，点 **再放一次** 重看同一组效果。
4. 点击 **复制 HTML + CSS**。如果浏览器限制剪贴板访问，手动复制已选中的代码。

### 三种动效

| 模式 | 运动方式 | 起点设置 |
| --- | --- | --- |
| 两侧上喷 | 左右两束彩带向中间上方喷出，再落下 | 距各自侧边 0–50%，距底部 0–100% |
| 中心烟花 | 从一点向两侧和上方扇形散开，再落下 | 距左侧和底部均为 0–100% |
| 顶部飘落 | 彩带从屏幕上方分批进入，左右摇摆下落 | 横向分布自动生成，可调左右飘动 |

起点高度从底部算起。填 80% 表示起点在距顶部 20% 的位置。喷射高度控制从起点继续上升的幅度，起点越靠上，可用空间越少。

### 参数与配色

| 参数 | 范围或用法 |
| --- | --- |
| 彩带配色 | 5 套预设，6 个可编辑色值。支持 `#FF4671`、`ff4671` 和 `#FA0`。三位简写在回车或失焦时展开 |
| 彩带数量 / 纸片大小 | 10–200 条，步长 5。基础尺寸 4–20 px，每片大小略有变化 |
| 喷射高度 / 散开范围 | 高度 20–120%，横向幅度 10–150%。顶部飘落只显示左右飘动 |
| 卷带占比 / 动画时长 | 卷带生成概率 0–100%，单次播放 1–7 秒 |
| 随机值 | 相同参数和随机值可重现相同排列。重排保留所选色值和数量 |

想让某种颜色出现得更多，可以在多个色位填入同一色值。独立页面刷新后恢复默认参数，满意的效果请及时复制保存。

### 接入自己的弹窗

将复制内容中的 `<style>` 放入页面头部，把 `.cf-burst` 元素及其全部子元素放入有宽高的弹窗遮罩层。下面是放置示例。

```html
<div id="overlay" hidden style="position:fixed; inset:0">
  <!-- 在这里粘贴完整的 .cf-burst 元素 / Paste the full .cf-burst element here -->
  <section role="dialog" aria-label="奖励 / Reward">+100</section>
</div>
```

打开时设置 `document.getElementById('overlay').hidden = false`，关闭时设回 `true`。重新显示即可重播。仅改变透明度不会重新触发 CSS 动画。

导出内容只包含彩带层，播放一次，不拦截点击。弹窗、手机外框和循环预览属于调试界面。导出的动画遵循系统的减少动态效果设置。建议使用支持 CSS 容器查询单位 `cqw`、`cqh` 的现代浏览器。

## English

Tune confetti for a popup in a portrait phone preview, then copy the result as standalone HTML and CSS. The entire editor lives in [index.html](index.html). There are no dependencies or build steps.

### Quick start

1. Download and open `index.html` in a modern browser, or use the private Sites preview above if you have access.
2. Click **打开弹窗** (Open popup) to start the popup and confetti together. Drag the timeline to inspect a moment in the animation.
3. Choose a motion, edit colors and adjust the sliders. **随机重排** (Shuffle) changes trajectories and color placement. **再放一次** (Replay) repeats the same arrangement.
4. Click **复制 HTML + CSS** (Copy HTML + CSS). If clipboard access is blocked, copy the selected code manually.

### Motion modes

| Mode | Motion | Origin controls |
| --- | --- | --- |
| 两侧上喷 · Side jets | Two jets rise inward and fall | 0–50% from each side, 0–100% from the bottom |
| 中心烟花 · Firework | A single point sends a fan of pieces up and out before they fall | 0–100% from the left and bottom |
| 顶部飘落 · Rain | Staggered pieces enter from above and sway as they fall | Automatic horizontal placement with adjustable sway |

Origin height is measured from the bottom. At 80%, the launch point sits 20% below the top. The rise slider scales the ascent within the space above that point.

### Controls

| Setting | Range or behavior |
| --- | --- |
| Palette | Five presets and six editable colors. Accepts `#FF4671`, `ff4671` and `#FA0`. Short codes expand on Enter or blur |
| Count and size | 10–200 pieces in steps of 5. Base size 4–20 px with slight variation |
| Rise and spread | Rise 20–120%, horizontal spread 10–150%. Rain uses the horizontal control for sway and hides rise |
| Streamers and duration | Streamer probability 0–100%, duration 1–7 seconds per run |
| Seed | The same settings and seed reproduce an arrangement. Shuffle preserves the palette and count |

Repeat a color in multiple slots to increase its share. Reloading the standalone page restores the defaults, so copy any result you want to keep.

### Embed the effect

Place the copied `<style>` in your page head. Insert the complete `.cf-burst` element inside a positioned overlay with a defined size, as in the [example above](#接入自己的弹窗).

Set `document.getElementById('overlay').hidden = false` to show it and set it back to `true` to close it. Showing it again restarts the animation. Changing opacity alone will not restart it.

The exported layer plays once, ignores pointer input and respects reduced-motion preferences. The popup, phone frame and loop controls stay in the editor. Use a modern browser with CSS container units (`cqw` and `cqh`).
