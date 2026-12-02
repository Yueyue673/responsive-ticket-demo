# 商品卡窄屏排版

同一盏台灯，两种排版。把窗口拉窄，点 **Before**，960px 宽的商品卡就会把说明和按钮挤出预览框。切到 **After**，当窗口宽度降到 760px 或更窄时，说明和按钮会排到图片下面。

**[打开在线对比页](https://yueyue673.github.io/responsive-ticket-demo/)**

下载后直接用浏览器打开 `index.html`，就能在本地试。

![改后的桌面排版](evidence/desktop-after.jpg)

## 怎么对比

页面默认显示 **After**。切到 **Before** 时，只有装不下卡片的预览框会横向滚动，切换按钮始终在原处。

1. 把浏览器视口调到约 390px 宽，点 Before。状态会提示横向溢出。左右滑动预览，才能看到商品说明。
2. 再点 After。图片和说明上下排，按钮也能看见，状态提示内容已放下。预览会回到最左边。
3. 再试试 320px、760px、768px 和桌面宽度。After 不应让页面或预览横向溢出。桌面宽度下是两列。
4. 用 Tab、Enter、空格操作切换按钮和商品按钮。焦点有 3px 的可见描边；选中的对比按钮带 `aria-pressed`。页头有跳到对比的链接。
5. 点 **Preview this item**，页面会提示没有下单。这里没有结账。

## 实际量过的结果

曾在 Codex 内置浏览器里，用临时本地服务打开这一页。390px 视口时，Before 在 333px 的预览里出现一张 960px 宽的卡片；After 能放下，没有横向溢出。After 在 320、760、768、1280px 视口也能放下。

Enter 和空格可以切换对比，Tab 能看到 3px 焦点描边，商品按钮会显示并未下单的提示。

- [测量数据和源文件指纹](evidence/browser-check.json)
- [手机改前](evidence/mobile-before.jpg) / [手机改后](evidence/mobile-after.jpg)

以上是在一个浏览器引擎里核对的。没有接到 WordPress 或 Shopify 上试过，其他浏览器也还没测。

## 改了什么

样式里用带 `minmax(0, …)` 的弹性网格，子项加 `min-width: 0`。视口宽度不超过 760px 时改成单列，插画随容器缩放。

样式和脚本都写在 `index.html` 里。没有外部字体、图片或库，也不会发网络请求。卡片里的灯、价格和尺寸是示例。

<details>
<summary>English</summary>

This page compares the same product card before and after a layout fix. Before, the card is a fixed 960px wide and overflows a narrow preview. The revised card uses a fluid grid. At viewport widths of 760px or less, the details sit below the image.

Open the [live comparison](https://yueyue673.github.io/responsive-ticket-demo/) or the local `index.html`. No install or server is needed. Use the Before / After buttons, then try 320, 390, 760, 768 and 1280px widths. At a 390px viewport, Before produced a 960px-wide card inside a 333px preview; After fit without horizontal overflow.

</details>
