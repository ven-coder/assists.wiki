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