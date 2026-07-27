# 桌面截屏文字识别项目

## 说明
这是一个基于 Vue 3 和 Tesseract.js 的桌面截屏文字识别页面。可以截取屏幕内容、预览截图、框选识别区域，并将识别结果显示在可编辑文本框中。

## 安装依赖
在项目根目录执行：

```bash
npm install
```

## 启动开发服务

```bash
npm run dev
```

然后在浏览器中打开 Vite 提供的本地地址（通常是 `http://localhost:5173`）。

## 使用步骤

1. 点击“开始截屏”按钮。
![alt text](image.png)
2. 在浏览器弹出的屏幕共享对话框中选择要截取的屏幕或窗口。
![alt text](image-1.png)![alt text](image-2.png)
3. 点击“拍摄截图”按钮生成截图预览。
![alt text](image-3.png)
4. 如果需要识别全部截图内容，点击“识别全部”。
![alt text](image-4.png)
5. 如果只想识别某个区域，在截图预览上拖动框选区域，然后点击“识别选中区域”。
![alt text](image-5.png)
6. 识别结果会显示在下方文本框中，并支持编辑保存。
![alt text](image-6.png)

## 注意事项

- 需要在支持 `getDisplayMedia` 的浏览器中运行，如 Chrome、Edge 或 Firefox。
- 本地开发时建议使用 Vite 的本地服务器，不要直接通过 `file://` 打开页面。
- 如果页面提示不支持屏幕截取，请确认浏览器版本和页面协议（HTTP/HTTPS）。
