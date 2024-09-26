GitHub 可能会发布一个带有破坏性变更的版本，这可能会导致在重定向到其他页面后 Gitako 的功能出现问题。

这种情况已经发生过一次，参见 [#239](https://github.com/EnixCoda/Gitako/issues/239)。

为了防止再次遇到这种情况，Gitako 的设置面板中新增了一个 `Native PJAX mode` 字段。

![设置面板](https://user-images.githubusercontent.com/7480839/175646921-dc73576a-975a-47f1-bc62-cc5324bec813.png) 

如果你遇到了 #239 问题中描述的问题，请取消勾选 `Native PJAX mode`，页面将会刷新，然后重定向应该能够正常工作。

如果你仍然遇到任何问题，请提交一个问题报告。谢谢！
