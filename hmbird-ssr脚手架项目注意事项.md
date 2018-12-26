# 使用说明
## 安装
```
npm i -g hmbird-cli
hmbird init testDemo

```

## 客户端项目启动方式

```
npm run dev  or  npm run dev xxx 启动某一个项目
```

## 服务端渲染启动方式
```
npm run build  //服务端渲染时入口文件为编译过后的代码，需要先执行构建命令
npm start
```

## eslint代码校验失败时如何统一处理
```
npm run lint //会自动去fix page目录和component目录下的eslint错误项
```

## 模板部署如何使用CDN
> 在项目webapack.config_build.js中修改如下配置

```
output: {
        publicPath:"https://xxx.cdn.com/path", //生产环境脚本代码则设置cdn地址 
        libraryTarget: 'umd',
        path: __dirname + '/dist/', //打包后的文件存放的地方
        filename:'[name].js' //打包后输出文件的文件名
    }
```

## 导出项目静态资源模板
```
npm run output 或者 npm run output xxx 导出某一个项目静态资源
```

## npm star服务端项目启动时别的项目不支持ssr怎么办？
> 在server文件夹下有一个config_ssr.js,修改过滤属性ssrPageFilter
```
module.exports = {
    ssrPageFilter:['favicon.ico','vendor','images'] // 过滤掉不需要服务端渲染的页面 默认favicon.ico vendor images不要动  
}

```
