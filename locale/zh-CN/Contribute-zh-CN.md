# 参与开发

## 如何参与开发

1. Fork 本仓库
2. 添加功能/修复 BUG
3. 运行`npm test`无报错
4. 提交 PR

## 代码风格

1. [![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)
2. 尽量使用新版 ES 特性

## 目录结构

```shell
auto-task # 根目录
├── auto-task-helper.user.js # 辅助脚本，用于获取Discord auth
├── auto-task-test.user.js # auto-task脚本pre版
├── build.dev.js # 用于处理pre版js文件
├── build.js # 用于处理正式版js文件
├── docs # pre版设置页面网站目录（自动生成）
|  ├── ...
├── gulpfile.js # 用于构建脚本及网站
├── lib # gulp插件目录
|  ├── doSomething.js # js文件处理
|  ├── log.js # 预定义控制台日志样式
|  └── minCss.js # 处理并压缩css文件
├── LICENSE # 许可协议
├── package.json
├── README.md
├── require # 脚本依赖的静态文件目录
|  ├── bootstrap.min.js
|  ├── fuck-task.min.css
|  ├── fuck.cur
|  ├── iconfont.eot
|  ├── iconfont.svg
|  ├── iconfont.ttf
|  ├── iconfont.woff
|  ├── iconfont.woff2
|  └── overhang.min.js
└── src # 源码目录
   ├── helper # 辅助脚本源码目录
   |  └── auto-task-helper.user.js
   ├── page # 设置网站源码目录
   |  ├── img # 图片目录
   |  |  ├── ...
   |  ├── index.html
   |  ├── js
   |  |  ├── lang # 设置页面i18n语言目录
   |  |  |  ├── zh-CN.js # 中文
   |  |  |  ├── en-US.js # 英文
   |  |  ├── i18n.js
   |  |  └── main.js
   |  ├── setting.html # 设置页面
   |  ├── time.html # 倒计时页面(中文)
   |  └── time_en.html # 倒计时页面(英文)
   ├── scripts # 脚本源码目录
   |  ├── config.js # 配置项处理
   |  ├── defaultConf.js # 默认配置
   |  ├── lang # 脚本i18n语言目录
   |  |  ├── zh-CN.js # 中文
   |  |  ├── en-US.js # 英文
   |  ├── function # 功能函数目录
   |  |  ├── getAuth.js # 获取Discord凭证
   |  |  ├── httpRequest.js # http请求函数
   |  |  ├── log.js # 输出任务日志
   |  |  ├── main.js # 加载ui及功能
   |  |  ├── social # 社交相关任务
   |  |  |  ├── discord.js # discord相关任务
   |  |  |  ├── instagram.js # instagram相关任务
   |  |  |  ├── reddit.js # reddit相关任务
   |  |  |  ├── steam.js # steam相关任务
   |  |  |  ├── toggleActions.js # 社交任务整合分配
   |  |  |  ├── twitch.js # twitch相关任务
   |  |  |  ├── twitter.js # twitter相关任务
   |  |  |  ├── vk.js # vk相关任务
   |  |  └── tool.js # 工具库
   |  ├── header # UserScript头部信息
   |  ├── i18n.js # i18n相关
   |  ├── main.js # 功能函数整合
   |  └── website # 各网站相关功能函数目录
   |     ├── main.js # 自动生成，修改无用！
   |     ├── main.template # main.js的模板，用于生成main.js
   |     ├── [website].js # 各网站相关功能函数
   └── style # 样式表目录
      ├── bootstrap.min.css
      ├── iconfont.min.css
      ├── other.css # 新增样式请放到这个文件里，不要修改其他文件
      └── overhang.min.css
```

未完待续...
