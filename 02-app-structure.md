# App 目录结构

从上一步中运行后可以在项目目录得到一个 `app` 文件夹， 文件夹中即为项目运行文件内容
结构说明如下：

```
$ tree
.
├── data   数据日志记录
│   ├── extract-module .mod 模块解压目录
│   ├── logs
│   │   ├── dump  项目异常 Dump
│   │   ├── latest.log 项目运行日志
│   │   └── zip 项目运行日志打包
│   └── template 模板缓存目录
├── manifast.json 项目基础配置文件
├── modules 模块文件夹
│   ├── config.json 模块启用属性
│   └── welcome   模块内容文件夹
│       ├── module.json 模块属性配置文件
│       ├── resource  模块资源文件夹
│       │   ├── config   模块配置文件夹
│       │   │   └── route.json 模块运行路由
│       │   ├── locale  模块语言文件
│       │   │   └── zh-cn.json zh-cn 语言
│       │   └── template 模块模板
│       │       └── default 样式 default 模板目录
│       │           ├── helloworld.tpl.html   模板文件
│       │           ├── layout.tpl.html
│       │           ├── simple.tpl.html
│       │           ├── static  模板静态资源目录
│       │           │   └── style.css
│       │           └── welcome.tpl.html
│       ├── share 共享代码文件目录，该目录下的代码可以被其他模块访问
│       └── src 运行代码目录 该模块下代码只能当前模块使用，对其他模块不可见
│           └── SimpleResponse.php  运行的PHP代码文件
└── resource  App全局配置资源
    └── config   全局配置文件
        └── data-source.json  数据源配置文件，用于配置数据库
``` 