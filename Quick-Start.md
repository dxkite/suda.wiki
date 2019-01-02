框架运行要求PHP环境不小于7.2。当前项目安装版本为 2.x

## 框架安装

使用Composer安装稳定版本

```bash
composer global require 'dxkite/suda:2.*'
```

也可以安装开发版本，**推荐**

```bash
composer global require 'dxkite/suda:dev-dev'
```

## 创建项目

使用命令，然后将网站根目录设置在 public 文件夹。

```bash
suda-cli new /path/to/project
```


## 运行项目

将项目打包上传至服务器，并把网站根目录调整到 public