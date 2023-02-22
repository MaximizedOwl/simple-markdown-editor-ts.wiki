# エラー内容
```
jest-haste-map: Watchman crawl failed. Retrying once with node crawler.
  Usually this happens when watchman isn't running. Create an empty `.watchmanconfig` file in your project's root folder or initialize a git or hg repository in your project.
```

# 解決方法
watchman のアクセスを許可することで解決できた。

# 参考文献
https://github.com/facebookarchive/draft-js/issues/2183#issuecomment-556524842