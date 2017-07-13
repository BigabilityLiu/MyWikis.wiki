## 教程
[官方文档](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/testing_with_xcode/chapters/04-writing_tests.html#//apple_ref/doc/uid/TP40014132-CH4-SW35)
<br>
[Ray教程](https://www.raywenderlich.com/150073/ios-unit-testing-and-ui-testing-tutorial)

以我的项目(TayoOffice.app)为例
新建测试文件
`File-->New-->Target-->Test-->UnitTest`
然后会生成一个TayoOfficeTests文件包，确认第一句有这个
`@testable import TayoOffice`
### 更新头文件
有的时候会提示错误无法导入头文件，在Target配置，把TayoOfficeTests的large中bridging head中添加与TayoOffice中相同的头文件路径即可
### 更新Podfile
在Pod file头部加上一行`link_with 'TayoOffice','TayoOfficeTests'`
然后执行更新`pod update --no-repo-update`
如果再出现相关错误，首先把target TayoOfficeTests 的相关配置与TayoOffice配置相同即可