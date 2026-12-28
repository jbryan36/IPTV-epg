$ logcat -d | grep -E "StreamNextPlayer|ActivityTaskManager.*PlayerActivity|MpvActivity|AndroidRuntime|FATAL" | tail -40
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: Caused by: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.onCreate(PlayerActivity.kt:254)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8595)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8573)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1456)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3764)
12-28 20:13:36.405 19999 19999 E AndroidRuntime: 	... 12 more
12-28 20:13:36.467   715   922 W ActivityTaskManager:   Force finishing activity com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity
12-28 20:13:36.970   715   771 W ActivityTaskManager: Activity top resumed state loss timeout for ActivityRecord{ecfa2de u0 com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity t-1 f}}
12-28 20:15:01.072   715  1717 I ActivityTaskManager: START u0 {flg=0x24000000 cmp=com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity (has extras)} with LAUNCH_MULTIPLE from uid 10514 (BAL_ALLOW_VISIBLE_WINDOW) result code=0
12-28 20:15:01.175 20068 20068 D AndroidRuntime: Shutting down VM
12-28 20:15:01.185 20068 20068 E AndroidRuntime: FATAL EXCEPTION: main
12-28 20:15:01.185 20068 20068 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 20068
12-28 20:15:01.185 20068 20068 E AndroidRuntime: java.lang.RuntimeException: Unable to start activity ComponentInfo{com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity}: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3782)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3922)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:103)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:139)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:96)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2443)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: Caused by: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.onCreate(PlayerActivity.kt:254)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8595)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8573)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1456)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3764)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	... 12 more
12-28 20:15:01.201   715  1882 W ActivityTaskManager:   Force finishing activity com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity
12-28 20:15:01.704   715   771 W ActivityTaskManager: Activity top resumed state loss timeout for ActivityRecord{d71884c u0 com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity t-1 f}}

$ logcat -d | grep -E "StreamNextPlayer|ActivityTaskManager.*PlayerActivity|MpvActivity|AndroidRuntime|FATAL" | tail -40
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: Caused by: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.onCreate(PlayerActivity.kt:254)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8595)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8573)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1456)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3764)
12-28 20:15:01.185 20068 20068 E AndroidRuntime: 	... 12 more
12-28 20:15:01.201   715  1882 W ActivityTaskManager:   Force finishing activity com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity
12-28 20:15:01.704   715   771 W ActivityTaskManager: Activity top resumed state loss timeout for ActivityRecord{d71884c u0 com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity t-1 f}}
12-28 20:15:23.075   715  1717 I ActivityTaskManager: START u0 {flg=0x24000000 cmp=com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity (has extras)} with LAUNCH_MULTIPLE from uid 10514 (BAL_ALLOW_VISIBLE_WINDOW) result code=0
12-28 20:15:23.187 20129 20129 D AndroidRuntime: Shutting down VM
12-28 20:15:23.197 20129 20129 E AndroidRuntime: FATAL EXCEPTION: main
12-28 20:15:23.197 20129 20129 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 20129
12-28 20:15:23.197 20129 20129 E AndroidRuntime: java.lang.RuntimeException: Unable to start activity ComponentInfo{com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity}: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3782)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3922)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:103)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:139)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:96)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2443)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: Caused by: kotlin.UninitializedPropertyAccessException: lateinit property settingsDrawer has not been initialized
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.onCreate(PlayerActivity.kt:254)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8595)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:8573)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1456)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3764)
12-28 20:15:23.197 20129 20129 E AndroidRuntime: 	... 12 more
12-28 20:15:23.213   715  1717 W ActivityTaskManager:   Force finishing activity com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity
12-28 20:15:23.714   715   771 W ActivityTaskManager: Activity top resumed state loss timeout for ActivityRecord{78954d3 u0 com.amazon.amazonvideo.livingroom/com.streamnext.tv.ui.PlayerActivity t-1 f}}

