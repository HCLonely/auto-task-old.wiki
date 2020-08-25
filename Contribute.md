# Contribute

## How to participate in development

1. Fork this repo
2. Add function/fix bug
3. There is no error when running `npm test`
4. Submit PR

## Code Style

1. [![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)
2. Try to use the new ES features

## Directory tree

```shell
auto-task # Root directory
├── auto-task-helper.user.js # Auxiliary script to obtain Discord auth
├── auto-task-test.user.js # auto-task script pre version
├── build.dev.js # Used to process pre version js files
├── build.js # Used to process official version js files
├── docs # Pre-version setting page website directory (automatically generated)
|  ├── ...
├── public # Official version setting page website directory (automatically generated)
|  ├── ...
├── gulpfile.js # Used to build scripts and websites
├── lib # gulp plugin directory
|  ├── doSomething.js # Process js files
|  ├── log.js # Pre-defined console log style
|  └── minCss.js # Process and compress css files
├── LICENSE
├── package.json
├── README.md
├── require # The static file directory the script depends on
|  ├── bootstrap.min.js
|  ├── fuck-task.min.css
|  ├── fuck.cur
|  ├── iconfont.eot
|  ├── iconfont.svg
|  ├── iconfont.ttf
|  ├── iconfont.woff
|  ├── iconfont.woff2
|  └── overhang.min.js
└── src # Source directory
   ├── helper # Auxiliary script source directory
   |  └── auto-task-helper.user.js # Auxiliary script source
   ├── page # Set the website source directory
   |  ├── img # Image directory
   |  |  ├── ...
   |  ├── index.html
   |  ├── js
   |  |  ├── lang # Setting page i18n language directory
   |  |  |  ├── zh-CN.js # Chinese
   |  |  |  ├── en-US.js # English
   |  |  ├── i18n.js
   |  |  └── main.js
   |  ├── setting.html # Settings page
   |  ├── time.html # Countdown page (Chinese)
   |  └── time_en.html # Countdown page (English)
   ├── scripts # Script source directory
   |  ├── config.js # Configuration item handling
   |  ├── defaultConf.js # Default configuration
   |  ├── lang # Script i18n language directory
   |  |  ├── zh-CN.js # Chinese
   |  |  ├── en-US.js # English
   |  ├── function # Function directory
   |  |  ├── getAuth.js # Obtain Discord auth
   |  |  ├── httpRequest.js # http request
   |  |  ├── log.js # Used to output task log
   |  |  ├── main.js # Load ui and functions
   |  |  ├── social # Social-related tasks
   |  |  |  ├── discord.js # Discord related tasks
   |  |  |  ├── instagram.js # Instagram related tasks
   |  |  |  ├── reddit.js # Reddit related tasks
   |  |  |  ├── steam.js # Steam related tasks
   |  |  |  ├── toggleActions.js # Social task integration distribution
   |  |  |  ├── twitch.js # Twitch related tasks
   |  |  |  ├── twitter.js # Twitter related tasks
   |  |  |  ├── vk.js # Vk related tasks
   |  |  └── tool.js # Tool Library
   |  ├── header # UserScript header information
   |  ├── i18n.js # i18n related
   |  ├── main.js # Function integration
   |  └── website # List of functions related to each website
   |     ├── main.js # Automatically generated, please do not modify!
   |     ├── main.template # Template of main.js file, used to generate main.js
   |     ├── banana.js
   |     ├── freegamelottery.js
   |     ├── giveawaysu.js
   |     ├── ... # Functions related to each website
   └── style # Style sheet directory
      ├── bootstrap.min.css
      ├── iconfont.min.css
      ├── other.css # Please add new styles to this file, do not modify other files
      └── overhang.min.css
```

To be continued...
