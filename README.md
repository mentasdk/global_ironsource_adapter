# ISVlionCustomAdapter

## CocoaPods 源说明

`ISVlionCustomAdapter` 大于 **1.0.03** 的版本只发布在私有 Specs 仓库。安装这些版本时，Podfile 必须引用私有源，否则无法解析：

```ruby
source 'https://github.com/mentasdk/menta-specs.git'
source 'https://cdn.cocoapods.org/'

pod 'ISVlionCustomAdapter', '1.0.04'
```

如果同时使用大于公共库最后版本的 Menta Global 组件，也需要引用上述私有源：`MentaBaseGlobal` > 1.0.38，`MentaMediationGlobal` > 1.0.35，`MentaVlionGlobal` > 1.0.36，`MentaVlionGlobalAdapter` > 1.0.35。
