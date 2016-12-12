修改主题配置文件（`_config.yml`）中的 rss 字段：
### rss: false

默认选项，关闭 rss。
### rss: default

使用 `hexo-generator-feed` 生成的 Feed(默认生成 atom.xml 文件)。

需要安装 `hexo-generator-feed` 插件：

```
npm install hexo-generator-feed --save
```
### rss: http://your-feed-link

自定义 rss 链接地址
