# Assists
* 配置`Assists.Config`
```
object Config {
    //默认步骤间隔时间，毫秒
    var defaultStepDelay: Long = 2000

    //日志TAG
    var logTag = "assists_log"
}
```
* `Assists.openAccessibilitySetting()` 打开无障碍服务设置
* `Assists.isAccessibilityServiceEnabled()` 检查无障碍服务是否开启（仅对本框架的AssistsService生效）
* `Assists.packageName()` 获取当前窗口所属包名
* `Assists.ListenerManager` 监听管理器
包括界面发生事件时的回调、无障碍服务启用后的回调、无障碍服务关闭后的回调、步骤监听、手势执行监听，具体可以看simple源码
