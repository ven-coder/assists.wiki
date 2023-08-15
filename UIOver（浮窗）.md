通过构建模式`UIOver.Builder()`快速创建浮窗（前提需要先开启无障碍服务，且仅需开启无障碍服务即可无需开启悬浮窗权限）

示例
```
//传入无障碍服务作为context，以及需要显示的view
UIOver.Builder(Assists.service, view)
       .setModality(false)
       .setMoveAble(true)
       .setAutoAlign(false)
       .isFirstCenterShow(true)
       .build().show()
```