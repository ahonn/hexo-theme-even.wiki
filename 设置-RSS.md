修改主题配置文件（`_config.yml`）的 theme 中的 rss 字段：
### rss: false

默认选项，关闭 rss。
### rss: default

使用 `hexo-generator-feed` 生成的 Feed(默认生成 atom.xml 文件)。

需要安装 `hexo-generator-feed` 插件：

```
npm install hexo-generator-feed --save
```

可通过 [hexo-generator-feed](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjkrNHz4PjRAhUS5mMKHd4XBpkQFggcMAA&url=https%3A%2F%2Fgithub.com%2Fhexojs%2Fhexo-generator-feed&usg=AFQjCNGDsDvBBfpE4MexMGoK2fcu1yu5sw&sig2=NKwJnNhi8bMS5VcGldYyvg) 插件设置类型及文件名等
### rss: http://your-feed-link

自定义 rss 链接地址
