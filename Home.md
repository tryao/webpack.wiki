# 安装 webpack
我们通过 npm 全局安装 webpack：

npm install webpack -g
安装完成后，我们可以使用 webpack 命令，执行

webpack --help
能够查看 webpack 提供的所有命令。

不过，_通常建议在项目目录中安装一份本地的 webpack_：

npm install webpack --save-dev
如果觉得 npm 安装太慢，可以尝试 npm 的替代工具 ied – 我的使用经历，它的速度比 npm 快太多了。
# 初始化项目
安装好 webpack 后，我们要怎么开始一个项目？

如果你用过 grunt.js、gulpjs 一类工具，它们可以借助 yeoman 来初始化项目。webpack 的情况不太一样，我们可以把它当作 node.js 项目来初始化。当然，借用一些模板会更省事，比如 react transform boilerplate。

但这里还是聊聊如何手动初始化一个 webpack 项目。

创建一个 package.json 文件，用于保存项目版本、依赖关系等

npm init
在当前目录下安装 webpack

npm install webpack --save-dev
之后，我们的项目下有两个内容：

package.json 文件
node_modules 文件夹
我们还需要一个 index.html 文件，示例如下：

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>webpack 教程</title>
</head>
<body>
</body>
</html>
现在，我们可以通过 live-server 等访问到 index.html 页面。

目前页面上还是一片空白，除了一个标题。

# webpack 配置
在单页面应用里，项目通常会有一个入口（entry）文件，假设是 main.js，我们通过配置 webpack 来指明它的位置。

首先，在项目根目录新建一个 webpack.config.js，这是 webpack 默认的配置文件名称，添加以下内容：

module.exports = {
  entry: './main.js'
};
这时在项目根目录执行 webpack，会提示我们，

Output filename not configured.

因为我们只是设定了入口（entry），还没有设定一个输出文件的路径与名称。

在 webpack.config.js 中添加一个 output：

module.exports = {
    entry: './main.js',
    output: {
        path: __dirname, // 输出文件的保存路径
        filename: 'bundle.js' // 输出文件的名称
    }
}
现在在项目里执行 webpack 命令，我们的根目录下会多出一个 bundle.js 文件：

webpack build

接下来，在 index.html 中引用 bundle.js 文件：

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>webpack 教程</title>
</head>
<body>
  <script src="./bundle.js"></script> <!-- 在 index.html 文件中添加这一行代码 -->
</body>
</html>
大功告成。