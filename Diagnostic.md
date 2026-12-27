$ logcat -v threadtime *:S StreamNextPlayer:D mpv:V

$ logcat -v threadtime *:S StreamNextPlayer:D mpv:V

$ logcat -v threadtime *:E StreamNextPlayer:D mpv:V
--------- beginning of main
12-27 20:45:14.521   715  2473 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 20:45:16.793 30438 30457 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:45:17.212   715  1698 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 20:45:24.222   715  2473 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
--------- beginning of system
12-27 20:45:24.233   715  2473 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 20:45:25.543 30438 30457 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:45:25.672   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 20:45:25.672   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 20:45:25.672   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 20:45:29.049   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 20:45:29.050   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 20:45:29.197   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:45:29.197   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:45:36.666   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:45:41.357  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 20:45:53.709 30438 30438 E InputEventReceiver: Exception dispatching input event.
12-27 20:45:53.709 30438 30438 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:45:53.734 30438 30438 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
--------- beginning of crash
12-27 20:45:53.752 30438 30438 E AndroidRuntime: FATAL EXCEPTION: main
12-27 20:45:53.752 30438 30438 E AndroidRuntime: Process: com.netflix.ninja, PID: 30438
12-27 20:45:53.752 30438 30438 E AndroidRuntime: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.752 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 20:45:53.990   612 30511 E C2SoftHevcDec: fetchGraphicBlock for Output failed with status 22
12-27 20:45:54.003   612 30511 E Codec2-types: ClientManager::postSend -- returned error: 3.
12-27 20:45:54.003   612 30511 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 20:45:54.003   612 30511 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 20:45:54.003   612 30511 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 20:45:54.003   612 30511 E Codec2-types: Invalid C2Buffer::data.
12-27 20:45:54.003   612 30511 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 20:45:54.003   612 30511 E Codec2-types: Invalid C2Work::input.
12-27 20:45:54.003   612 30511 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 20:45:54.020   602  1134 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 20:45:54.020   602  1134 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 20:45:54.021   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 20:45:54.021   602   653 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 20:45:54.075   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 20:45:54.075   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 20:45:54.150 30712 31804 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.187   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:45:54.187   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:45:54.232 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:45:54.295 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.534   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 20:45:54.534   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 20:45:54.668 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.890 30712 31806 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:58.627  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21389 microseconds, longer than interval 20000 microseconds
12-27 20:45:58.641  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc107bf0 start:1
12-27 20:45:58.649  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21462 microseconds, longer than interval 20000 microseconds
12-27 20:45:58.657  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:45:58.657  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:45:58.667  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:45:58.667  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:45:58.670  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21277 microseconds, longer than interval 20000 microseconds
12-27 20:46:03.670  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 20:46:20.238   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 20:46:22.504 31841 31859 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:46:22.901   715  1961 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 20:46:33.586 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.669 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:38.526   715   748 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 20:46:38.533   715   748 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 20:46:39.961 31841 31859 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:46:40.110   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 20:46:40.110   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 20:46:40.110   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 20:46:43.415   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 20:46:43.415   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 20:46:43.561   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:46:43.561   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:46:50.952   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:46:55.748  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 20:47:09.502   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 20:47:28.338 31841 31841 E InputEventReceiver: Exception dispatching input event.
12-27 20:47:28.339 31841 31841 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:47:28.362 31841 31841 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: FATAL EXCEPTION: main
12-27 20:47:28.381 31841 31841 E AndroidRuntime: Process: com.netflix.ninja, PID: 31841
12-27 20:47:28.381 31841 31841 E AndroidRuntime: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.381 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:47:28.387 31841 31841 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 20:47:28.505   612 31919 E C2SoftHevcDec: fetchGraphicBlock for Output failed with status 22
12-27 20:47:28.506   612 31919 E Codec2-types: ClientManager::postSend -- returned error: 3.
12-27 20:47:28.506   612 31919 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 20:47:28.506   612 31919 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 20:47:28.506   612 31919 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 20:47:28.513   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 20:47:28.514   602   653 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 20:47:28.506   612 31919 E Codec2-types: Invalid C2Buffer::data.
12-27 20:47:28.515   612 31919 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 20:47:28.516   612 31919 E Codec2-types: Invalid C2Work::input.
12-27 20:47:28.516   612 31919 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 20:47:28.667   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 20:47:28.667   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 20:47:28.779   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:47:28.779   413   576 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 20:47:28.827 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 20:47:28.894 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:47:29.126   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 20:47:29.126   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 20:47:29.195 30712  2878 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:47:29.427 30712  2879 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:47:33.182  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21368 microseconds, longer than interval 20000 microseconds
12-27 20:47:33.184  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1062d0 start:1
12-27 20:47:33.192  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:47:33.192  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:47:33.201  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:47:33.201  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 20:47:33.204  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21657 microseconds, longer than interval 20000 microseconds

