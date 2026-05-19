# 2000天纪念网站 💕

## 使用方法

### 1. 改纪念日日期
打开 `index.html`，找到第 375 行左右的这行：
```js
const START_DATE = '2020-11-23'; // 👈 在这里填你们的纪念日！
```
把日期改成你们真正的纪念日。

### 2. 放照片
把你选好的 6 张照片（或更多）放到 `media/` 文件夹：
```
media/photo1.jpg
media/photo2.jpg
media/photo3.jpg
media/photo4.jpg
media/photo5.jpg
media/photo6.jpg
```
如果需要更多或更少，编辑 `index.html` 中第 411 行的 `photos` 数组。

### 3. 放视频
把视频文件放到 `media/video.mp4`，然后取消 `index.html` 中第 429-434 行的注释。

### 4. 放语音
把录音文件（mp3 格式）放到 `media/` 文件夹，然后编辑 `index.html` 中第 437 行的 `voiceMessages` 数组：
```js
const voiceMessages = [
  { title: '想对你说的话', file: 'media/voice1.mp3' },
  { title: '那次旅行后的语音日记', file: 'media/voice2.mp3' },
];
```

### 5. 改时间线和情书
- 情书内容在 `index.html` 第 310 行左右的 `<div class="letter">` 里
- 时间线事件在 `index.html` 第 477 行的 `events` 数组里

### 6. 预览
直接用浏览器打开 `index.html` 就行，无需服务器。

## 发给对方
所有文件在一个文件夹里，直接打包成 zip 发过去。或者如果你有服务器或 GitHub Pages，部署上去给一个链接更浪漫～

## 文件结构
```
2000days/
├── index.html      ← 主页面
├── README.md       ← 这个说明文件
└── media/          ← 放你的照片、视频、语音
    ├── photo1.jpg
    ├── photo2.jpg
    ├── ...
    ├── video.mp4
    ├── voice1.mp3
    └── voice2.mp3
```