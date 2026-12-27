$ logcat -v threadtime *:E StreamNextPlayer:D mpv:V
--------- beginning of crash
12-27 09:12:01.540 30291 30291 E AndroidRuntime: FATAL EXCEPTION: main
12-27 09:12:01.540 30291 30291 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 30291
12-27 09:12:01.540 30291 30291 E AndroidRuntime: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at java.lang.String.format(String.java:4017)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:1100)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$33(PlayerActivity.kt:957)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$PNUonP5P24laFYPrkoAJlcqBN7g(Unknown Source:0)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda15.invoke(D8$$SyntheticClass:0)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:01.540 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 09:12:01.545 30291 30291 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: FATAL EXCEPTION: main
12-27 09:12:43.231 31764 31764 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 31764
12-27 09:12:43.231 31764 31764 E AndroidRuntime: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at java.lang.String.format(String.java:4017)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:1100)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$33(PlayerActivity.kt:957)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$PNUonP5P24laFYPrkoAJlcqBN7g(Unknown Source:0)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda15.invoke(D8$$SyntheticClass:0)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:43.231 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 09:12:43.240 31764 31764 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
--------- beginning of system
12-27 09:19:40.363   715  3490 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 09:19:56.717  1484  1484 E AndroidRuntime: FATAL EXCEPTION: main
12-27 09:19:56.717  1484  1484 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 1484
12-27 09:19:56.717  1484  1484 E AndroidRuntime: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at java.lang.String.format(String.java:4017)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:1100)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$33(PlayerActivity.kt:957)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$PNUonP5P24laFYPrkoAJlcqBN7g(Unknown Source:0)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda15.invoke(D8$$SyntheticClass:0)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:19:56.717  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 09:19:56.723  1484  1484 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 09:19:57.049 10092  2362 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 09:20:31.514   715  1717 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 09:27:20.397 10092  3362 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 09:33:32.928 10092  3417 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 09:44:59.277   715   715 E ActivityManager: Cancel pending or running compactions as system is awake
12-27 10:09:24.650 10092  4012 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:24.681 10092  4016 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:24.708 10092  4022 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:25.017   715   883 E ActivityThread: Failed to find provider info for com.android.calendar
12-27 10:09:25.018   715   883 E ActivityThread: Failed to find provider info for com.android.calendar
12-27 10:09:25.134 10092  4013 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:25.314 10092  4019 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:25.875 10092  4019 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:09:26.158 10092  4022 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:10:55.706   715  1809 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:10:55.890 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:10:55.990 10092  4093 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:10:56.040 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:10:56.283 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:10:57.375 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:02.598   715  1809 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:11:02.771 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:04.488 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:10.364 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:11.896   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:11:12.936 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:22.492 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:23.640   715  1809 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:11:24.873 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:11:28.375 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:12:26.738 10092  4011 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:13:46.654 10092  4140 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:13:46.666   715  2559 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:22:16.284 10092  4103 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:47:57.647   715   798 E VerityUtils: Failed to measure fs-verity, errno 95: /mnt/expand/c3dd6d92-ab05-461a-afa7-8d613bd74c3b/app/~~0LBafGHfNCqJHfyehbXzQQ==/com.amazon.amazonvideo.livingroom-GobTK6pw-0ZarcHYoOE7Rg==/base.apk
12-27 10:49:02.844 10092  9846 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:03.020 10092  9849 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:04.194 10092  9875 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:04.219 10092  9875 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:04.605 10092  9875 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:04.859 10092  9875 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:12.413   715   748 E ThermalHalWrapper: Couldn't getCurrentCoolingDevices due to invalid status
12-27 10:49:12.413   715   748 E ThermalHalWrapper: java.lang.IllegalStateException: ThermalHal cannot read any sensor data
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Parcel.createExceptionOrNull(Parcel.java:3086)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Parcel.createException(Parcel.java:3062)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Parcel.readException(Parcel.java:3045)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Parcel.readException(Parcel.java:2987)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.hardware.thermal.IThermal$Stub$Proxy.getCoolingDevices(IThermal.java:296)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at com.android.server.power.ThermalManagerService$ThermalHalAidlWrapper.getCurrentCoolingDevices(ThermalManagerService.java:797)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at com.android.server.power.ThermalManagerService.dumpInternal(ThermalManagerService.java:577)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at com.android.server.power.ThermalManagerService$1.dump(ThermalManagerService.java:510)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Binder.doDump(Binder.java:1004)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Binder.dump(Binder.java:994)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Binder.onTransact(Binder.java:867)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.IThermalService$Stub.onTransact(IThermalService.java:330)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Binder.execTransactInternal(Binder.java:1339)
12-27 10:49:12.413   715   748 E ThermalHalWrapper: 	at android.os.Binder.execTransact(Binder.java:1275)
12-27 10:49:13.118   715  1894 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:49:13.451 10092  9846 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:13.753 10092  9846 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:49:27.642   715  1894 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:52:09.736 10092 11936 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:10.130 10092 11936 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:10.350 10092 11958 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:18.715   715  2454 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 10:52:18.899 10092 11936 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:19.081 10092 11933 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:19.422 10092 11936 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 10:52:31.408   715  2454 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 11:03:53.242   715   715 E ActivityManager: Cancel pending or running compactions as system is awake
12-27 11:04:36.994 10092 13920 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:47.831   715   715 E ActivityManager: Cancel pending or running compactions as system is awake
12-27 11:05:47.877   715   795 E ActivityTaskManager: setVisibility=true while transition is not collecting or finishing ActivityRecord{3e3dce9 u0 com.google.android.apps.tv.launcherx/.coreservices.bootmode.DispatchActivity t44272} caller=com.android.server.wm.ActivityRecord.setVisibility:5336 com.android.server.wm.TaskFragment.resumeTopActivity:1393 com.android.server.wm.Task.resumeTopActivityInnerLocked:5078 com.android.server.wm.Task.resumeTopActivityUncheckedLocked:5008 com.android.server.wm.Task.resumeTopActivityUncheckedLocked:5059 com.android.server.wm.RootWindowContainer.lambda$applySleepTokens$20:2431 com.android.server.wm.RootWindowContainer.$r8$lambda$NhxPh5Vwt0h9VdHWsjHQElBK_mw:0 com.android.server.wm.RootWindowContainer$$ExternalSyntheticLambda6.accept:0 
12-27 11:05:48.605 10092 14003 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:51.281 10092 14062 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:51.363 10092 14004 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:51.570 10092 14004 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:51.842 10092 14004 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:05:52.073 10092 14004 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:06:55.526 10092 14145 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:06:56.088 10092 14147 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:06:56.516 10092 14145 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:09:25.779 10092 14172 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:09:25.851 10092 14173 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:09:26.036 10092 14173 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:09:27.041 10092 14173 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:31.982 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:32.034   715  2847 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 11:10:39.341 10092 14215 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:39.565 10092 14217 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:39.898 10092 14217 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:40.131 10092 14216 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:41.102 10092 14216 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:50.345 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:51.313 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:54.356 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:58.346 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:10:58.359   715  2473 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 11:11:15.732 10092 14187 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:35:49.764 10092 12194 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:36:07.351 10092 12197 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:36:22.769 10092 12194 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:37:51.323 10092 19859 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:38:30.623 10092 19860 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 11:44:18.280 10092 12359 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 12:03:53.414 10092 22555 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 12:19:55.349   715   930 E SyncManager: SYNC_OP_STATE_INVALID: NOT_SYNCABLE
12-27 12:19:55.377   715   930 E SyncManager: SYNC_OP_STATE_INVALID: disallowed by settings/network
12-27 12:19:55.384   715   930 E SyncManager: SYNC_OP_STATE_INVALID: NOT_SYNCABLE
12-27 12:27:38.494 10092 16931 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 12:29:58.740 10092 25745 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 12:56:32.894 10092 30057 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:13:59.851 10092 31969 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:14:08.054 10092 31969 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.061 10092 10983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.177 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.190 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.232 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.252 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.273 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.323 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.520 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:44.539 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:45.069 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:45.335 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:49.376   715  4097 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:33:49.663 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:49.920 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:50.269 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:33:54.693 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:06.656 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:10.803   715  1718 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:34:10.991 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:11.087 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:13.065 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:14.490   715  1718 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:34:14.574 10092 10981 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:14.663 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:15.095 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:19.590 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:23.372 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:23.969 10092 10988 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:26.909   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:34:27.014 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:27.100 10092 10984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:27.660 10092 10993 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:34:37.463   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:35:36.128 10092 13022 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:35:36.869 10092 13016 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:35:37.110 10092 13016 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:35:37.838 10092 13022 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:35:45.365 10092 13022 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:35:45.376   715  1030 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 13:47:50.326 10092 18801 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:54:33.207 10092  7802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:54:52.721 10092  7803 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:55:01.208 10092  7802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:55:29.476 10092  7803 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:55:42.090 10092  7802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:57:26.682 10092 16926 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:57:48.802 10092 16928 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 13:58:38.624 10092 16926 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:14:39.426 10092  5028 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:26:40.753 10092 12503 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:26:51.131 10092 12504 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:28:11.092 10092 17214 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:28:20.934 10092 17215 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
--------- beginning of main
12-27 14:29:25.442 21400 21400 E d.process.media: Not starting debugger since process cannot load the jdwp agent.
12-27 14:29:27.525   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 14:29:27.997 21639 21639 E e.process.gapps: Not starting debugger since process cannot load the jdwp agent.
12-27 14:29:30.486 13836 14060 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:31.120 13836 14060 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:31.128 21185 21556 E Finsky  : [73] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:31.146 21185 21552 E Finsky  : [71] [Counters] attempted to use a non-positive increment for: 4752
12-27 14:29:31.147 21185 21552 E Finsky  : [71] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:31.193 13836 14060 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:31.439 21185 21559 E Finsky  : [74] [Counters] attempted to use a non-positive increment for: 4751
12-27 14:29:31.442 21185 21552 E Finsky  : [71] [Counters] attempted to use a non-positive increment for: 4751
12-27 14:29:31.806 13836 14060 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: Trace Application creation timed out after 3215855 ms. Complete trace: # joo@1b763da3
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: jot: 
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: 	at tk_trace.CronetConfigurationModule#getCronetEngine(Started After:13)
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: 	at tk_trace.FrameworkChannel#getTransportChannel(Started After:13)
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: 	at tk_trace.gRPC:assistant.mobile.robin.RobinService/ReadUserPreferences(Started After:12)
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: 	at tk_trace.onCreate KatnissVoiceInteractionSessionService(Started After:3)
12-27 14:29:39.869 13836 14059 E katniss_search_TraceManagerImpl: 	at tk_trace.Creating KatnissVoiceInteractionSessionService(Started After:3)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: Unable to augment storage stats for UserHandle{10}
12-27 14:29:48.900   715  3884 E AppSearchManagerService: java.lang.IllegalStateException: UserHandle{10} is locked or not running.
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.appsearch.util.ServiceImplHelper.verifyUserUnlocked(ServiceImplHelper.java:96)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.appsearch.AppSearchManagerService$AppSearchStorageStatsAugmenter.augmentStatsForUser(AppSearchManagerService.java:2407)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService.lambda$queryStatsForUser$3(StorageStatsService.java:478)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService.$r8$lambda$26ynPRtYS3Uj_Y-_AG7k_MFaOcA(StorageStatsService.java:0)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService$$ExternalSyntheticLambda0.accept(R8$$SyntheticClass:0)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService.forEachStorageStatsAugmenter(StorageStatsService.java:857)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService.queryStatsForUser(StorageStatsService.java:477)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.usage.StorageStatsService.getCacheBytes(StorageStatsService.java:309)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.app.usage.StorageStatsManager.getCacheBytes(StorageStatsManager.java:164)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.app.usage.StorageStatsManager.getCacheBytes(StorageStatsManager.java:176)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.StorageManagerService.getAllocatableBytes(StorageManagerService.java:4001)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.storage.StorageManager.getAllocatableBytes(StorageManager.java:2237)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.internal.content.InstallLocationUtils.resolveInstallVolume(InstallLocationUtils.java:278)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.internal.content.InstallLocationUtils.resolveInstallVolume(InstallLocationUtils.java:153)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.internal.content.InstallLocationUtils.resolveInstallVolume(InstallLocationUtils.java:168)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageInstallerService.createSessionInternal(PackageInstallerService.java:892)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageInstallerService.createSession(PackageInstallerService.java:627)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerShellCommand.doCreateSession(PackageManagerShellCommand.java:3691)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerShellCommand.doRunInstall(PackageManagerShellCommand.java:1561)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerShellCommand.runInstall(PackageManagerShellCommand.java:1523)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerShellCommand.onCommand(PackageManagerShellCommand.java:236)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.modules.utils.BasicShellCommandHandler.exec(BasicShellCommandHandler.java:97)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.ShellCommand.exec(ShellCommand.java:38)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerService$IPackageManagerImpl.onShellCommand(PackageManagerService.java:6396)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.Binder.shellCommand(Binder.java:1068)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.Binder.onTransact(Binder.java:888)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.content.pm.IPackageManager$Stub.onTransact(IPackageManager.java:4357)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at com.android.server.pm.PackageManagerService$IPackageManagerImpl.onTransact(PackageManagerService.java:6380)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.Binder.execTransactInternal(Binder.java:1344)
12-27 14:29:48.900   715  3884 E AppSearchManagerService: 	at android.os.Binder.execTransact(Binder.java:1275)
12-27 14:29:50.050 10092 21190 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:29:52.293 21185 21593 E AbstractLogEventBuilder: The provided ProductIdOrigin 3 is not one of the process-level expected values: 1 or 2
12-27 14:29:54.237 21185 21559 E AbstractLogEventBuilder: The provided ProductIdOrigin 3 is not one of the process-level expected values: 1 or 2
12-27 14:29:54.683 21185 21185 E AbstractLogEventBuilder: The provided ProductIdOrigin 3 is not one of the process-level expected values: 1 or 2
12-27 14:29:54.735 21185 21593 E AbstractLogEventBuilder: The provided ProductIdOrigin 3 is not one of the process-level expected values: 1 or 2
12-27 14:29:55.450 10092 21190 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:29:55.850 23310 23310 E ackageinstaller: Not starting debugger since process cannot load the jdwp agent.
12-27 14:29:56.478 21185 21556 E Finsky  : [73] [Counters] attempted to use a non-positive increment for: 4752
12-27 14:29:56.478 21185 21556 E Finsky  : [73] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:56.559 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4752
12-27 14:29:56.749 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:56.914   715   824 E RoleControllerManager: Error calling grantDefaultRoles()
12-27 14:29:56.914   715   824 E RoleControllerManager: java.lang.IllegalStateException: Failed to bind to service Intent { act=android.app.role.RoleControllerService cmp=com.google.android.permissioncontroller/com.android.permissioncontroller.role.service.RoleControllerServiceImpl }
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.permission.jarjar.com.android.internal.infra.ServiceConnector$Impl.enqueueJobThread(ServiceConnector.java:465)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.permission.jarjar.com.android.internal.infra.ServiceConnector$Impl.lambda$enqueue$1(ServiceConnector.java:445)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.permission.jarjar.com.android.internal.infra.ServiceConnector$Impl.$r8$lambda$a6Ras_mPUQ9aORUOgc3stzOcpKY(Unknown Source:0)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.permission.jarjar.com.android.internal.infra.ServiceConnector$Impl$$ExternalSyntheticLambda0.run(D8$$SyntheticClass:0)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.os.Handler.handleCallback(Handler.java:958)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.os.Looper.loopOnce(Looper.java:205)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.os.Looper.loop(Looper.java:294)
12-27 14:29:56.914   715   824 E RoleControllerManager: 	at android.os.HandlerThread.run(HandlerThread.java:67)
12-27 14:29:56.940   715   798 E VerityUtils: Failed to measure fs-verity, errno 95: /mnt/expand/c3dd6d92-ab05-461a-afa7-8d613bd74c3b/app/~~taFuhG5DkwDrxCdJTLw4Pw==/com.amazon.amazonvideo.livingroom-zxVNI12a8OJfE17j3wKoVA==/base.apk
12-27 14:29:56.959 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4752
12-27 14:29:56.960 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:56.960 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4752
12-27 14:29:56.961 21185 21498 E Finsky  : [69] [Counters] attempted to use a non-positive increment for: 4753
12-27 14:29:56.990   715   928 E PermissionControllerManager: Error updating user_sensitive flags for uid 1010501
12-27 14:29:56.990   715   928 E PermissionControllerManager: java.lang.IllegalStateException: Failed to bind to service Intent { act=android.permission.PermissionControllerService cmp=com.google.android.permissioncontroller/com.android.permissioncontroller.permission.service.PermissionControllerServiceImpl }
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at com.android.internal.infra.ServiceConnector$Impl.enqueueJobThread(ServiceConnector.java:465)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at com.android.internal.infra.ServiceConnector$Impl.lambda$enqueue$1(ServiceConnector.java:445)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at com.android.internal.infra.ServiceConnector$Impl.$r8$lambda$lLAZkr-jbvFVCtuzKDExBq3avbQ(Unknown Source:0)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at com.android.internal.infra.ServiceConnector$Impl$$ExternalSyntheticLambda2.run(D8$$SyntheticClass:0)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at android.os.Handler.handleCallback(Handler.java:958)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at android.os.Looper.loopOnce(Looper.java:205)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at android.os.Looper.loop(Looper.java:294)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at android.os.HandlerThread.run(HandlerThread.java:67)
12-27 14:29:56.990   715   928 E PermissionControllerManager: 	at com.android.server.ServiceThread.run(ServiceThread.java:46)
12-27 14:29:58.995 13836 14059 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:59.308 13836 14059 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:59.367 13836 14059 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:29:59.929 13836 14059 E .katniss:search: Invalid resource ID 0x00000000.
12-27 14:30:01.982   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 14:30:08.040   715   769 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:08.180   419   419 E IPCThreadState: binder thread pool (1 threads) starved for 128 ms
12-27 14:30:08.261   271   667 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup9 (../../devices/platform/usb-power-monitor/power_supply/bc12-psy-usb-power-monitor/wakeup9): Permission denied
12-27 14:30:08.264   271   667 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup7 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-source-psy-4-004e/wakeup7): Permission denied
12-27 14:30:08.281   271   667 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup8 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-max-source-psy-4-004e/wakeup8): Permission denied
12-27 14:30:08.288   419   419 E IPCThreadState: binder thread pool (1 threads) starved for 107 ms
12-27 14:30:08.342 24107 24107 E .android.videos: Not starting debugger since process cannot load the jdwp agent.
12-27 14:30:08.368 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:08.416 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:08.428 24123 24123 E etube.tv:legacy: Not starting debugger since process cannot load the jdwp agent.
12-27 14:30:08.451 10092 21190 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:08.527   715  3884 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:08.554 24139 24139 E marttube.beacon: Not starting debugger since process cannot load the jdwp agent.
12-27 14:30:08.605   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 131 ms
12-27 14:30:08.620 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:30:08.712   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 106 ms
12-27 14:30:09.217 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:09.308 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:09.626 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:10.112 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:10.407 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:30:10.760 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:30:11.426 24107 24222 E PlayMovies: gfl.a:1 SyncWatchNextTask failed gjd: Not Found
12-27 14:30:11.426 24107 24222 E PlayMovies: 
12-27 14:30:11.901  1217  1362 E bt_stack: [ERROR:device.cc(691)] xx:xx:xx:xx:fa:60 : No match for media ID found
12-27 14:30:11.957  1217  1362 E bt_stack: [ERROR:device.cc(691)] xx:xx:xx:xx:fa:60 : No match for media ID found
12-27 14:30:12.610 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:30:13.272   208   215 E lowmemorykiller: process_mrelease 21639 failed: No such process
12-27 14:30:13.918 24123 24274 E YouTubeSignInService: Access token is null!
12-27 14:30:14.819 24139 24288 E Firebase-Installations: Firebase Installations can not communicate with Firebase server APIs due to invalid configuration. Please update your Firebase initialization process and set valid Firebase options (API key, Project ID, Application ID) when initializing Firebase.
12-27 14:30:16.518 32400 23259 E cobalt  : [32400:23259:1227/143016.518371:ERROR:gpu/command_buffer/service/raster_decoder.cc:1222]   RasterDecoderImpl: Context lost during MakeCurrent.
12-27 14:30:16.519 32400 23259 E cobalt  : [32400:23259:1227/143016.518924:ERROR:gpu/command_buffer/service/gles2_cmd_decoder_passthrough.cc:1373]   GLES2DecoderPassthroughImpl: Trying to make lost context current.
12-27 14:30:16.526 32400 23259 E cobalt  : [32400:23259:1227/143016.526140:ERROR:gpu/command_buffer/service/raster_decoder.cc:1222]   RasterDecoderImpl: Context lost during MakeCurrent.
12-27 14:30:16.526 32400 23259 E cobalt  : [32400:23259:1227/143016.526535:ERROR:gpu/command_buffer/service/raster_decoder.cc:1222]   RasterDecoderImpl: Context lost during MakeCurrent.
12-27 14:30:16.526 32400 23259 E cobalt  : [32400:23259:1227/143016.526936:ERROR:gpu/command_buffer/service/raster_decoder.cc:1222]   RasterDecoderImpl: Context lost during MakeCurrent.
12-27 14:30:18.511   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:18.520   715  1882 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 14:30:18.909  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 38838 microseconds, longer than interval 20000 microseconds
12-27 14:30:18.934  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 23884 microseconds, longer than interval 20000 microseconds
12-27 14:30:18.935  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1062d0 start:1
12-27 14:30:18.941 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:30:18.957  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 23009 microseconds, longer than interval 20000 microseconds
12-27 14:30:18.980  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22639 microseconds, longer than interval 20000 microseconds
12-27 14:30:18.984  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:30:18.984  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:30:18.994  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:30:18.994  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:30:19.005  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 24750 microseconds, longer than interval 20000 microseconds
12-27 14:30:19.638 10092 22965 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:30:20.512 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 2127798 ms. Complete trace: # wpq@60848e41
12-27 14:30:20.512 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.512 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:1)
12-27 14:30:20.512 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.513 10092 10145 E TraceManagerImpl: Trace Fetching entity user states timed out after 2091044 ms. Complete trace: # wpq@a5d84020
12-27 14:30:20.513 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.513 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.513 10092 10145 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.513 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 2550258 ms. Complete trace: # wpq@87769c4e
12-27 14:30:20.513 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.513 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.513 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.514 10092 10145 E TraceManagerImpl: Trace Fetching entity user states timed out after 1973836 ms. Complete trace: # wpq@6c4af47b
12-27 14:30:20.514 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.514 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.514 10092 10145 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.514 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 1951725 ms. Complete trace: # wpq@377e5108
12-27 14:30:20.514 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.514 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.514 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.516 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 941098 ms. Complete trace: # wpq@bf9a3c02
12-27 14:30:20.516 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.516 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:1)
12-27 14:30:20.516 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.516 10092 10145 E TraceManagerImpl: Trace Fetching entity user states timed out after 3385826 ms. Complete trace: # wpq@b84edc07
12-27 14:30:20.516 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.516 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.516 10092 10145 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: Trace stream ttl refresh timed out after 2796180 ms. Complete trace: # wpq@f7d6c9e1
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:2784)
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:2784)
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: 	at tk_trace.stream refresh(Started After:0)
12-27 14:30:20.517 10092 10145 E TraceManagerImpl: 	at tk_trace.stream ttl refresh(Started After:0)
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: Trace stream ttl refresh timed out after 2796110 ms. Complete trace: # wpq@4930fc
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:2784)
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:2784)
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: 	at tk_trace.stream refresh(Started After:0)
12-27 14:30:20.517 10092 10143 E TraceManagerImpl: 	at tk_trace.stream ttl refresh(Started After:0)
12-27 14:30:20.518 10092 10145 E TraceManagerImpl: Trace Fetching entity user states timed out after 2119317 ms. Complete trace: # wpq@c605f29a
12-27 14:30:20.518 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.518 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:1)
12-27 14:30:20.518 10092 10145 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.518 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 1901899 ms. Complete trace: # wpq@89cd4f99
12-27 14:30:20.518 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.518 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.518 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.519 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 2078435 ms. Complete trace: # wpq@5dec06a4
12-27 14:30:20.519 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.519 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.519 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.520 10092 10145 E TraceManagerImpl: Trace Fetching entity user states timed out after 2147320 ms. Complete trace: # wpq@131c5cae
12-27 14:30:20.520 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.520 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.520 10092 10145 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.521 10092 10143 E TraceManagerImpl: Trace Fetching entity user states timed out after 3360934 ms. Complete trace: # wpq@be8070c4
12-27 14:30:20.521 10092 10143 E TraceManagerImpl: wpv: 
12-27 14:30:20.521 10092 10143 E TraceManagerImpl: 	at tk_trace.upsert prefetches(Started After:0)
12-27 14:30:20.521 10092 10143 E TraceManagerImpl: 	at tk_trace.Fetching entity user states(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: Trace OnClickProp timed out after 3353634 ms. Complete trace: # wpq@a622a349
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: wpv: 
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:2)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.stream read(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.stream read(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.onAccountReady(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.Lifecycle.Started PageActivity(Started After:0)
12-27 14:30:20.522 10092 10145 E TraceManagerImpl: 	at tk_trace.OnClickProp(Started After:0)
12-27 14:30:23.259   715  1030 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:23.993  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:30:27.063 24314 24333 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:30:27.499   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:27.728 24314 24336 E SurfaceSyncGroup: Failed to receive transaction ready in 1000ms. Marking SurfaceSyncGroup(wmsSync-VRI[OverlayActivity]#0) as ready
12-27 14:30:27.732 24314 24336 E SurfaceSyncGroup: Failed to receive transaction ready in 1000ms. Marking SurfaceSyncGroup(VRI[OverlayActivity]#1) as ready
12-27 14:30:31.814 24123 24275 E YouTubeSignInService: Access token is null!
12-27 14:30:35.455   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:30:35.460   715  1882 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 14:30:37.212 24314 24333 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:30:43.323 24123 24275 E YouTubeSignInService: Access token is null!
12-27 14:30:45.542  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:30:51.669   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 14:30:59.512 24139 24304 E ChannelsProvider: Clip doesn't contain url. Skipping...
12-27 14:31:01.020 24314 24314 D StreamNextPlayer: Reproducción iniciada con MPV
12-27 14:31:01.024 24314 25060 V mpv     : [cplayer:v] mpv v0.41.0-174-g76a5eba99 Copyright © 2000-2026 mpv/MPlayer/mplayer2 projects
12-27 14:31:01.027 24314 25060 V mpv     : [cplayer:v]  built on Feb 13 2026 22:22:01
12-27 14:31:01.028 24314 25060 V mpv     : [cplayer:v] libplacebo version: v7.360.0 (v7.360.0)
12-27 14:31:01.029 24314 25060 V mpv     : [cplayer:v] FFmpeg version: N-122742-ga7522f3fef
12-27 14:31:01.029 24314 25060 V mpv     : [cplayer:v] FFmpeg library versions:
12-27 14:31:01.039 24314 25060 V mpv     : [cplayer:v]    libavcodec      62.23.103
12-27 14:31:01.039 24314 25060 V mpv     : [cplayer:v]    libavdevice     62.2.100
12-27 14:31:01.040 24314 25060 V mpv     : [cplayer:v]    libavfilter     11.12.100
12-27 14:31:01.041 24314 25060 V mpv     : [cplayer:v]    libavformat     62.9.101
12-27 14:31:01.041 24314 25060 V mpv     : [cplayer:v]    libavutil       60.25.100
12-27 14:31:01.047 24314 25060 V mpv     : [cplayer:v]    libswresample   6.2.100
12-27 14:31:01.048 24314 25060 V mpv     : [cplayer:v]    libswscale      9.3.100
12-27 14:31:01.048 24314 25060 V mpv     : [cplayer:v] Configuration: -Diconv=disabled -Dlua=enabled -Dlibmpv=true -Dcplayer=false -Dmanpage-build=disabled -Ddefault_library=shared --cross-file=/home/runner/work/mpv-android/mpv-android/buildscripts/prefix/armv7l/crossfile.txt
12-27 14:31:01.049 24314 25060 V mpv     : [cplayer:v] List of enabled features: aaudio android android-media-ndk audiotrack build-date cplugins dvbin egl-android ffmpeg gl glibc-thread-name gpl libass libavdevice libdl libplacebo linux-fstatfs lua memrchr opensles posix ppoll pthread-condattr-setclock vector vt.h zlib
12-27 14:31:01.062 24314 25060 V mpv     : [clipboard:v] Initialized vo clipboard backend.
12-27 14:31:01.063 24314 25060 V mpv     : [cplayer:v] Waiting for scripts...
12-27 14:31:01.078 24314 25060 V mpv     : [cplayer:v] Done loading scripts.
12-27 14:31:01.079 24314 25060 V mpv     : event: idle
12-27 14:31:01.378 24314 24314 W mpv     : attaching surface
12-27 14:31:01.381 24314 25060 V mpv     : [vo/gpu/opengl:v] Initializing GPU context 'android'
12-27 14:31:01.384 24314 25060 V mpv     : [vo/gpu/opengl:v] EGL_VERSION=1.5 Android META-EGL
12-27 14:31:01.385 24314 25060 V mpv     : [vo/gpu/opengl:v] EGL_VENDOR=Android
12-27 14:31:01.386 24314 25060 V mpv     : [vo/gpu/opengl:v] EGL_CLIENT_APIS=OpenGL_ES
12-27 14:31:01.386 24314 25060 V mpv     : [vo/gpu/opengl:v] Trying to create GLES 2.x + context.
12-27 14:31:01.387 24314 25060 V mpv     : [vo/gpu/opengl:v] GL_VERSION='OpenGL ES 3.2 v1.r47p0-01eac0.d11afc3fbb435b14fc71a93974557794'
12-27 14:31:01.388 24314 25060 V mpv     : [vo/gpu/opengl:v] Detected GLES 3.2.
12-27 14:31:01.389 24314 25060 V mpv     : [vo/gpu/opengl:v] GL_VENDOR='ARM'
12-27 14:31:01.390 24314 25060 V mpv     : [vo/gpu/opengl:v] GL_RENDERER='Mali-G31'
12-27 14:31:01.394 24314 25060 V mpv     : [vo/gpu/opengl:v] GL_SHADING_LANGUAGE_VERSION='OpenGL ES GLSL ES 3.20'
12-27 14:31:01.395 24314 25060 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_disjoint_timer_query.
12-27 14:31:01.396 24314 25060 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_buffer_storage.
12-27 14:31:01.398 24314 25060 V mpv     : [vo/gpu/opengl:v] 16 bit UNORM textures not available.
12-27 14:31:01.400 24314 25060 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:01.401 24314 25060 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:01.403 24314 25060 V mpv     : [vo/gpu:v] Disabling HDR peak computation (one or more of the following is not supported: compute shaders=0, SSBO=1).
12-27 14:31:01.404 24314 25060 V mpv     : event: video-reconfig
12-27 14:31:01.405 24314 25060 V mpv     : [vo/gpu:v] reconfig to 960x540 rgba rgb/bt.709/srgb/full/display CL=mpeg1/jpeg
12-27 14:31:01.407 24314 25060 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:01.408 24314 25060 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:01.409 24314 25060 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:31:01.410 24314 25060 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:31:01.411 24314 25060 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:31:01.412 24314 25060 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:31:01.413 24314 25060 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:31:01.416 24314 25060 V mpv     : [vo/gpu:v] Reported display depth: 8
12-27 14:31:01.417 24314 25060 V mpv     : [vo/gpu:v] Texture for plane 0: 960x540
12-27 14:31:01.418 24314 25060 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:01.418 24314 25060 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:01.428 24314 25060 V mpv     : [osd/libass:v] libass API version: 0x1704000
12-27 14:31:01.429 24314 25060 V mpv     : [osd/libass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
12-27 14:31:01.459 24314 25060 V mpv     : [osd/libass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
12-27 14:31:01.460 24314 25060 V mpv     : [osd/libass:v] Setting up fonts...
12-27 14:31:01.467 24314 25060 V mpv     : [osd/libass:info] can't find selected font provider
12-27 14:31:01.468 24314 25060 V mpv     : [osd/libass:v] Done.
12-27 14:31:01.470 24314 25060 V mpv     : event: start-file
12-27 14:31:01.471 24314 25060 V mpv     : [cplayer:v] Running hook: auto_profiles/on_before_start_file
12-27 14:31:01.472 24314 25060 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_before_start_file. Removing hook.
12-27 14:31:01.473 24314 25060 V mpv     : [cplayer:v] Running hook: auto_profiles/on_load
12-27 14:31:01.474 24314 25060 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_load. Removing hook.
12-27 14:31:01.475 24314 25060 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:31:01.477 24314 25060 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:31:01.478 24314 25060 V mpv     : [ytdl_hook:v] playlist hook
12-27 14:31:01.479 24314 25060 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:01.480 24314 25060 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:01.481 24314 25060 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:31:01.482 24314 25060 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:31:01.483 24314 25060 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:31:01.483 24314 25060 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:31:01.484 24314 25060 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:31:01.485 24314 25060 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:31:01.486 24314 25060 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:01.487 24314 25060 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:01.488 24314 25060 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:31:01.489 24314 25060 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:31:01.489 24314 25060 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:31:01.491 24314 25060 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:31:01.492 24314 25060 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:31:01.492 24314 25060 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:31:01.494 24314 25060 V mpv     : [cplayer:v] Set property: android-surface-size="1123x888" -> 1
12-27 14:31:01.495 24314 25060 V mpv     : [stream_callback:v] Opening https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=alhzkQjKzCCe6h7Fn22Nv5kl_6TZOOdDhehqA2C1Ddk&exp=1798371030&uid=86d64e83e23d7038
12-27 14:31:01.531 24314 25060 V mpv     : [ffmpeg:v] Opening https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=alhzkQjKzCCe6h7Fn22Nv5kl_6TZOOdDhehqA2C1Ddk&exp=1798371030&uid=86d64e83e23d7038
12-27 14:31:01.566 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:01.566 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:02.067 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:02.068 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:02.569 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:02.569 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:02.928 24314 25060 V mpv     : [ffmpeg:v] Mime-type: 'video/x-matroska'
12-27 14:31:02.929 24314 25060 V mpv     : [demux:v] Trying demuxers for level=normal.
12-27 14:31:02.947 24314 25060 V mpv     : [ffmpeg:v] stream level seek from 12072 to 1415324
12-27 14:31:03.070 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:03.070 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:03.571 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:03.572 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:04.073 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:04.073 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:04.159 24314 25060 V mpv     : [mkv:v] New edition 0
12-27 14:31:04.160 24314 25060 V mpv     : [mkv:v] Default edition flag: 0
12-27 14:31:04.160 24314 25060 V mpv     : [mkv:v] Deferring reading cues.
12-27 14:31:04.161 24314 25060 V mpv     : [mkv:v] All headers are parsed!
12-27 14:31:04.574 24314 24314 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:04.574 24314 24314 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:04.726 24314 25060 V mpv     : [demux:v] Detected file format: Matroska
12-27 14:31:04.727 24314 25060 V mpv     : [cplayer:v] Opening done: https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=alhzkQjKzCCe6h7Fn22Nv5kl_6TZOOdDhehqA2C1Ddk&exp=1798371030&uid=86d64e83e23d7038
12-27 14:31:04.728 24314 25060 V mpv     : [cplayer:v] Running hook: auto_profiles/on_preloaded
12-27 14:31:04.729 24314 25060 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_preloaded. Removing hook.
12-27 14:31:04.730 24314 25060 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_preloaded
12-27 14:31:04.731 24314 25060 V mpv     : [mkv:v] select track 0
12-27 14:31:04.732 24314 25060 V mpv     : [mkv:v] select track 1
12-27 14:31:04.733 24314 25060 V mpv     : [mkv:v] select track 3
12-27 14:31:04.734 24314 25060 V mpv     : [cplayer:info] ● Video  --vid=1               '' (h264 1920x800 23.976 fps) [default]
12-27 14:31:04.735 24314 25060 V mpv     : [cplayer:info] ● Audio  --aid=1  --alang=spa  'Latino' (ac3 6ch 48000 Hz) [default forced]
12-27 14:31:04.736 24314 25060 V mpv     : [cplayer:info] ○ Audio  --aid=2  --alang=eng  'Ingles' (dts 6ch 48000 Hz)
12-27 14:31:04.738 24314 25060 V mpv     : [cplayer:info] ● Subs   --sid=1  --slang=spa  'Forzados' (subrip) [default forced]
12-27 14:31:04.739 24314 25060 V mpv     : [cplayer:info] ○ Subs   --sid=2  --slang=spa  'Completos' (subrip)
12-27 14:31:04.740 24314 25060 V mpv     : [display-tags:info] File tags:
12-27 14:31:04.740 24314 25060 V mpv     : [display-tags:info]  Title: 
12-27 14:31:04.744 24314 25060 V mpv     : [vd:v] Container reported FPS: 23.976024
12-27 14:31:04.744 24314 25060 V mpv     : [vd:v] Codec list:
12-27 14:31:04.745 24314 25060 V mpv     : [vd:v]     h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
12-27 14:31:04.747 24314 25060 V mpv     : [vd:v]     h264_v4l2m2m (h264) - V4L2 mem2mem H.264 decoder wrapper
12-27 14:31:04.748 24314 25060 V mpv     : [vd:v]     h264_mediacodec (h264) - H.264 Android MediaCodec decoder
12-27 14:31:04.748 24314 25060 V mpv     : [vd:v] Opening decoder h264
12-27 14:31:04.785 24314 25060 V mpv     : [vd:v] Looking at hwdec h264_mediacodec-mediacodec-copy...
12-27 14:31:04.786 24314 25060 V mpv     : [vd:v] Trying hardware decoding via h264_mediacodec-mediacodec-copy.
12-27 14:31:04.787 24314 25060 V mpv     : [vd:v] Using underlying hw-decoder 'h264_mediacodec'
12-27 14:31:04.788 24314 25060 V mpv     : [vd:v] Requesting 4 threads for decoding.
12-27 14:31:04.820 24314 25060 V mpv     : [vd:v] Pixel formats supported by decoder: mediacodec
12-27 14:31:04.821 24314 25060 V mpv     : [vd:v] Codec profile: High (0x64)
12-27 14:31:04.822 24314 25060 V mpv     : [vd:v] Requesting pixfmt 'mediacodec' from decoder.
12-27 14:31:04.823 24314 25060 V mpv     : [ffmpeg/video:error] h264_mediacodec: Both surface and native_window are NULL
12-27 14:31:04.824 24314 25060 V mpv     : [ffmpeg/video:v] h264_mediacodec: Using surface 0x0
12-27 14:31:04.827 24314 25060 V mpv     : [ffmpeg/video:error] h264_mediacodec: MediaCodec 0x0 failed to start
12-27 14:31:04.828 24314 25060 V mpv     : [vd:error] Could not open codec.
12-27 14:31:04.829 24314 25060 V mpv     : [vd:v] Attempting next decoding method after failure of h264_mediacodec-mediacodec-copy.
12-27 14:31:04.830 24314 25060 V mpv     : [vd:v] Using software decoding.
12-27 14:31:04.831 24314 25060 V mpv     : [vd:v] Detected 4 logical cores.
12-27 14:31:04.832 24314 25060 V mpv     : [vd:v] Requesting 5 threads for decoding.
12-27 14:31:04.862 24314 25060 V mpv     : [vo/gpu:v] DR path suspected slow/uncached, disabling.
12-27 14:31:04.863 24314 25060 V mpv     : [vd:v] DR failed - disabling.
12-27 14:31:04.888 24314 25060 V mpv     : [vd:v] Selected decoder: h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
12-27 14:31:04.889 24314 25060 V mpv     : event: audio-reconfig
12-27 14:31:04.891 24314 25060 V mpv     : [vf:v] User filter list:
12-27 14:31:04.892 24314 25060 V mpv     : [vf:v]   (empty)
12-27 14:31:04.893 24314 25060 V mpv     : [ad:v] Codec list:
12-27 14:31:04.894 24314 25060 V mpv     : [ad:v]     ac3 - ATSC A/52A (AC-3)
12-27 14:31:04.895 24314 25060 V mpv     : [ad:v]     ac3_fixed (ac3) - ATSC A/52A (AC-3)
12-27 14:31:04.896 24314 25060 V mpv     : [ad:v] Opening decoder ac3
12-27 14:31:04.897 24314 25060 V mpv     : [ad:v] Requesting 1 threads for decoding.
12-27 14:31:04.907 24314 25060 V mpv     : [ad:v] Selected decoder: ac3 - ATSC A/52A (AC-3)
12-27 14:31:04.908 24314 25060 V mpv     : event: audio-reconfig
12-27 14:31:04.909 24314 25060 V mpv     : [af:v] User filter list:
12-27 14:31:04.910 24314 25060 V mpv     : [af:v]   (empty)
12-27 14:31:04.911 24314 25060 V mpv     : [sub/ass:v] Using subtitle decoder srt
12-27 14:31:04.912 24314 25060 V mpv     : [sub/ass:v] libass API version: 0x1704000
12-27 14:31:04.913 24314 25060 V mpv     : [sub/ass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
12-27 14:31:04.916 24314 25060 V mpv     : event: file-loaded
12-27 14:31:04.920 24314 25060 V mpv     : [sub/ass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
12-27 14:31:04.920 24314 25060 V mpv     : [sub/ass:v] Setting up fonts...
12-27 14:31:04.923 24314 25060 V mpv     : [sub/ass:info] can't find selected font provider
12-27 14:31:04.924 24314 25060 V mpv     : [sub/ass:v] Done.
12-27 14:31:04.926 24314 25060 V mpv     : [cplayer:v] Starting playback...
12-27 14:31:04.928 24314 25060 V mpv     : [af:v] [in] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:04.929 24314 25060 V mpv     : [af:v] [userspeed] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:04.930 24314 25060 V mpv     : [af:v] [userspeed] (disabled)
12-27 14:31:04.932 24314 25060 V mpv     : [af:v] [convert] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:04.953 24123 24275 E YouTubeSignInService: Access token is null!
12-27 14:31:04.963 24314 25060 V mpv     : [ao:v] Trying audio driver 'audiotrack'
12-27 14:31:04.964 24314 25060 V mpv     : [ao/audiotrack:v] requested format: 48000 Hz, 5.1(side) channels, floatp
12-27 14:31:04.970 24314 25060 V mpv     : [ao/audiotrack:v] AudioTrack.nativeOutputSampleRate = 48000
12-27 14:31:04.971 24314 25060 V mpv     : [ao/audiotrack:v] Channel layouts:
12-27 14:31:04.972 24314 25060 V mpv     : [ao/audiotrack:v]  - mono
12-27 14:31:04.973 24314 25060 V mpv     : [ao/audiotrack:v]  - stereo
12-27 14:31:04.973 24314 25060 V mpv     : [ao/audiotrack:v]  - 3.0
12-27 14:31:04.974 24314 25060 V mpv     : [ao/audiotrack:v]  - quad
12-27 14:31:04.975 24314 25060 V mpv     : [ao/audiotrack:v]  - 5.0
12-27 14:31:04.976 24314 25060 V mpv     : [ao/audiotrack:v]  - 5.1
12-27 14:31:04.977 24314 25060 V mpv     : [ao/audiotrack:v]  - 6.1(back)
12-27 14:31:04.977 24314 25060 V mpv     : [ao/audiotrack:v]  - 7.1
12-27 14:31:04.985 24314 25060 V mpv     : [ao/audiotrack:v] result: 5.1
12-27 14:31:04.986 24314 25060 V mpv     : [ao/audiotrack:v] Setting bufferSize = 172800 (driver=98400, min=86400, max=172800)
12-27 14:31:04.987 24314 25060 V mpv     : [ao/audiotrack:v] Using NIO ByteBuffer
12-27 14:31:04.988 24314 25060 V mpv     : [ao/audiotrack:v] Using API21 initializer
12-27 14:31:05.005 24314 25060 V mpv     : [ao/audiotrack:v] AudioTrack.getBufferSizeInFrames = 7200
12-27 14:31:05.006 24314 25060 V mpv     : event: audio-reconfig
12-27 14:31:05.008 24314 25060 V mpv     : [ao/audiotrack:v] device buffer: 7200 samples.
12-27 14:31:05.009 24314 25060 V mpv     : [ao/audiotrack:v] using soft-buffer of 9600 samples.
12-27 14:31:05.010 24314 25060 V mpv     : [cplayer:info] AO: [audiotrack] 48000Hz 5.1 6ch float
12-27 14:31:05.011 24314 25060 V mpv     : [cplayer:v] AO: Description: Android AudioTrack audio output
12-27 14:31:05.011 24314 25060 V mpv     : [autoconvert:v] inserting resampler
12-27 14:31:05.012 24314 25060 V mpv     : [swresample:v] format change, reinitializing resampler
12-27 14:31:05.013 24314 25060 V mpv     : [swresample:v] 48000Hz 5.1(side) floatp -> 48000Hz 5.1 float
12-27 14:31:05.015 24314 25060 V mpv     : [swresample:v] Remix: 5.1(side) -> 5.1
12-27 14:31:05.016 24314 25060 V mpv     : [swresample:v] Fudge: sl-sr -> bl-br
12-27 14:31:05.017 24314 25060 V mpv     : [af:v] [out] 48000Hz 5.1 6ch float
12-27 14:31:05.018 24314 25060 V mpv     : event: video-reconfig
12-27 14:31:05.018 24314 25060 V mpv     : [vd:v] Using software decoding.
12-27 14:31:05.020 24314 25060 V mpv     : [vd:v] Decoder format: 1920x800 yuv420p auto/auto/auto/auto/auto CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.022 24314 25060 V mpv     : [vd:v] Using container aspect ratio.
12-27 14:31:05.023 24314 25060 V mpv     : [vf:v] [in] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.024 24314 25060 V mpv     : [vf:v] [userdeint] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.025 24314 25060 V mpv     : [vf:v] [userdeint] (disabled)
12-27 14:31:05.027 24314 25060 V mpv     : [vf:v] [autovflip] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.028 24314 25060 V mpv     : [vf:v] [autovflip] (disabled)
12-27 14:31:05.029 24314 25060 V mpv     : [vf:v] [autorotate] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.031 24314 25060 V mpv     : [vf:v] [autorotate] (disabled)
12-27 14:31:05.032 24314 25060 V mpv     : [vf:v] [convert] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.033 24314 25060 V mpv     : [vf:v] [convert] (disabled)
12-27 14:31:05.035 24314 25060 V mpv     : [vf:v] [out] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.036 24314 25060 V mpv     : [cplayer:info] VO: [gpu] 1920x800 yuv420p
12-27 14:31:05.036 24314 25060 V mpv     : [cplayer:v] VO: Description: Shader-based GPU Renderer
12-27 14:31:05.037 24314 25060 V mpv     : [vo/gpu:v] reconfig to 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:05.038 24314 25060 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:05.038 24314 25060 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:05.039 24314 25060 V mpv     : [vo/gpu:v] Video source: 1920x800 (1:1)
12-27 14:31:05.040 24314 25060 V mpv     : [vo/gpu:v] Video display: (0, 0) 1920x800 -> (0, 210) 1123x467
12-27 14:31:05.041 24314 25060 V mpv     : [vo/gpu:v] Video scale: 0.584896/0.583750
12-27 14:31:05.042 24314 25060 V mpv     : [vo/gpu:v] OSD borders: l=0 t=210 r=0 b=211
12-27 14:31:05.042 24314 25060 V mpv     : [vo/gpu:v] Video borders: l=0 t=210 r=0 b=211
12-27 14:31:05.043 24314 25060 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:31:05.044 24314 25060 V mpv     : event: video-reconfig
12-27 14:31:05.045 24314 25060 V mpv     : [vo/gpu:v] Texture for plane 0: 1920x800
12-27 14:31:05.046 24314 25060 V mpv     : [vo/gpu:v] Texture for plane 1: 960x400
12-27 14:31:05.048 24314 25060 V mpv     : [vo/gpu:v] Texture for plane 2: 960x400
12-27 14:31:05.049 24314 25060 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:05.050 24314 25060 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:05.262  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21702 microseconds, longer than interval 20000 microseconds
12-27 14:31:05.266  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc106cb0 start:1
12-27 14:31:05.273  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:05.273  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:05.281  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:05.281  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:05.285  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22715 microseconds, longer than interval 20000 microseconds
12-27 14:31:05.305 24314 25060 V mpv     : [vo/gpu:v] Dither to 10.
12-27 14:31:05.523 24314 25060 V mpv     : [cplayer:v] first video frame after restart shown
12-27 14:31:05.536 24314 24314 E AndroidRuntime: FATAL EXCEPTION: main
12-27 14:31:05.536 24314 24314 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 24314
12-27 14:31:05.536 24314 24314 E AndroidRuntime: java.lang.IllegalArgumentException: Unsupported property type: class java.lang.Number (Kotlin reflection is not available)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at com.streamnext.tv.ui.MpvPlayerEngine.getSpeed(MpvPlayerEngine.kt:199)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at com.streamnext.tv.ui.MpvFunctions.tickUi(MpvFuntions.kt:92)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$uiTicker$1.run(PlayerActivity.kt:182)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at android.os.Handler.handleCallback(Handler.java:958)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 14:31:05.536 24314 24314 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 14:31:05.540 24314 25060 V mpv     : [cplayer:v] audio ready
12-27 14:31:05.541 24314 25060 V mpv     : [cplayer:v] starting audio playback
12-27 14:31:05.562 24314 25060 V mpv     : event: playback-restart
12-27 14:31:05.565 24314 25060 V mpv     : [cplayer:v] playback restart complete @ 0.000000, audio=playing, video=playing
12-27 14:31:05.567 24314 25060 V mpv     : [cplayer:warn] Audio device underrun detected.
12-27 14:31:05.573 24314 25060 V mpv     : [cplayer:v] restarting audio after underrun
12-27 14:31:06.077 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:31:06.286 10092 24126 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:31:06.464   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:06.464   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:06.465   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:08.811   715  1698 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:31:10.520  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21956 microseconds, longer than interval 20000 microseconds
12-27 14:31:10.526  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1062d0 start:1
12-27 14:31:10.542  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21972 microseconds, longer than interval 20000 microseconds
12-27 14:31:10.554  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:10.554  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:10.559  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:10.559  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:10.564  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21926 microseconds, longer than interval 20000 microseconds
12-27 14:31:11.408 25093 25114 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:31:11.953   715  1030 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:31:14.020 10985 11088 E JavaBinder: *** Uncaught remote exception! Exceptions are not yet supported across processes. Client PID 10092 UID 10043.
12-27 14:31:14.020 10985 11088 E JavaBinder: android.database.StaleDataException: Attempted to access a cursor after it has been closed.
12-27 14:31:14.020 10985 11088 E JavaBinder: 	at android.database.CursorToBulkCursorAdaptor.throwIfCursorIsClosed(CursorToBulkCursorAdaptor.java:137)
12-27 14:31:14.020 10985 11088 E JavaBinder: 	at android.database.CursorToBulkCursorAdaptor.getWindow(CursorToBulkCursorAdaptor.java:175)
12-27 14:31:14.020 10985 11088 E JavaBinder: 	at android.database.BulkCursorNative.onTransact(BulkCursorNative.java:65)
12-27 14:31:14.020 10985 11088 E JavaBinder: 	at android.os.Binder.execTransactInternal(Binder.java:1339)
12-27 14:31:14.020 10985 11088 E JavaBinder: 	at android.os.Binder.execTransact(Binder.java:1275)
12-27 14:31:14.579 10092 24126 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:31:15.560  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:31:17.590   715  1698 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:31:17.598   715  1698 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 14:31:19.134 25093 25114 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:31:19.329   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 14:31:19.329   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:31:19.332   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:31:27.585  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:31:27.727   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:31:32.231  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc106430 start:1
12-27 14:31:32.234  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22940 microseconds, longer than interval 20000 microseconds
12-27 14:31:32.255  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:32.255  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:32.257  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22983 microseconds, longer than interval 20000 microseconds
12-27 14:31:32.266  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:32.266  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:32.280  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22756 microseconds, longer than interval 20000 microseconds
12-27 14:31:32.531   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 14:31:37.265  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:31:39.348  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:31:44.272 25093 25885 V mpv     : [cplayer:v] mpv v0.41.0-174-g76a5eba99 Copyright © 2000-2026 mpv/MPlayer/mplayer2 projects
12-27 14:31:44.273 25093 25093 D StreamNextPlayer: Reproducción iniciada con MPV
12-27 14:31:44.275 25093 25885 V mpv     : [cplayer:v]  built on Feb 13 2026 22:22:01
12-27 14:31:44.276 25093 25885 V mpv     : [cplayer:v] libplacebo version: v7.360.0 (v7.360.0)
12-27 14:31:44.277 25093 25885 V mpv     : [cplayer:v] FFmpeg version: N-122742-ga7522f3fef
12-27 14:31:44.278 25093 25885 V mpv     : [cplayer:v] FFmpeg library versions:
12-27 14:31:44.279 25093 25885 V mpv     : [cplayer:v]    libavcodec      62.23.103
12-27 14:31:44.279 25093 25885 V mpv     : [cplayer:v]    libavdevice     62.2.100
12-27 14:31:44.281 25093 25885 V mpv     : [cplayer:v]    libavfilter     11.12.100
12-27 14:31:44.282 25093 25885 V mpv     : [cplayer:v]    libavformat     62.9.101
12-27 14:31:44.283 25093 25885 V mpv     : [cplayer:v]    libavutil       60.25.100
12-27 14:31:44.284 25093 25885 V mpv     : [cplayer:v]    libswresample   6.2.100
12-27 14:31:44.284 25093 25885 V mpv     : [cplayer:v]    libswscale      9.3.100
12-27 14:31:44.286 25093 25885 V mpv     : [cplayer:v] Configuration: -Diconv=disabled -Dlua=enabled -Dlibmpv=true -Dcplayer=false -Dmanpage-build=disabled -Ddefault_library=shared --cross-file=/home/runner/work/mpv-android/mpv-android/buildscripts/prefix/armv7l/crossfile.txt
12-27 14:31:44.287 25093 25885 V mpv     : [cplayer:v] List of enabled features: aaudio android android-media-ndk audiotrack build-date cplugins dvbin egl-android ffmpeg gl glibc-thread-name gpl libass libavdevice libdl libplacebo linux-fstatfs lua memrchr opensles posix ppoll pthread-condattr-setclock vector vt.h zlib
12-27 14:31:44.288 25093 25885 V mpv     : [clipboard:v] Initialized vo clipboard backend.
12-27 14:31:44.289 25093 25885 V mpv     : [cplayer:v] Waiting for scripts...
12-27 14:31:44.329 25093 25885 V mpv     : [cplayer:v] Done loading scripts.
12-27 14:31:44.330 25093 25885 V mpv     : event: idle
12-27 14:31:44.532 25093 25093 W mpv     : attaching surface
12-27 14:31:44.537 25093 25885 V mpv     : [cplayer:v] Set property: android-surface-size="1123x888" -> 1
12-27 14:31:44.539 25093 25885 V mpv     : [vo/gpu/opengl:v] Initializing GPU context 'android'
12-27 14:31:44.541 25093 25885 V mpv     : [vo/gpu/opengl:v] EGL_VERSION=1.5 Android META-EGL
12-27 14:31:44.543 25093 25885 V mpv     : [vo/gpu/opengl:v] EGL_VENDOR=Android
12-27 14:31:44.544 25093 25885 V mpv     : [vo/gpu/opengl:v] EGL_CLIENT_APIS=OpenGL_ES
12-27 14:31:44.545 25093 25885 V mpv     : [vo/gpu/opengl:v] Trying to create GLES 2.x + context.
12-27 14:31:44.546 25093 25885 V mpv     : [vo/gpu/opengl:v] GL_VERSION='OpenGL ES 3.2 v1.r47p0-01eac0.d11afc3fbb435b14fc71a93974557794'
12-27 14:31:44.547 25093 25885 V mpv     : [vo/gpu/opengl:v] Detected GLES 3.2.
12-27 14:31:44.548 25093 25885 V mpv     : [vo/gpu/opengl:v] GL_VENDOR='ARM'
12-27 14:31:44.548 25093 25885 V mpv     : [vo/gpu/opengl:v] GL_RENDERER='Mali-G31'
12-27 14:31:44.550 25093 25885 V mpv     : [vo/gpu/opengl:v] GL_SHADING_LANGUAGE_VERSION='OpenGL ES GLSL ES 3.20'
12-27 14:31:44.555 25093 25885 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_disjoint_timer_query.
12-27 14:31:44.556 25093 25885 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_buffer_storage.
12-27 14:31:44.558 25093 25885 V mpv     : [vo/gpu/opengl:v] 16 bit UNORM textures not available.
12-27 14:31:44.559 25093 25885 V mpv     : event: video-reconfig
12-27 14:31:44.560 25093 25885 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:44.561 25093 25885 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:44.562 25093 25885 V mpv     : [vo/gpu:v] Disabling HDR peak computation (one or more of the following is not supported: compute shaders=0, SSBO=1).
12-27 14:31:44.563 25093 25885 V mpv     : [vo/gpu:v] reconfig to 960x540 rgba rgb/bt.709/srgb/full/display CL=mpeg1/jpeg
12-27 14:31:44.569 25093 25885 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:44.574 25093 25885 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:44.575 25093 25885 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:31:44.577 25093 25885 V mpv     : event: start-file
12-27 14:31:44.582 25093 25885 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:31:44.582 25093 25885 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:31:44.584 25093 25885 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:31:44.585 25093 25885 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:31:44.586 25093 25885 V mpv     : [vo/gpu:v] Reported display depth: 8
12-27 14:31:44.586 25093 25885 V mpv     : [vo/gpu:v] Texture for plane 0: 960x540
12-27 14:31:44.587 25093 25885 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:44.588 25093 25885 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:44.590 25093 25885 V mpv     : [cplayer:v] Running hook: auto_profiles/on_before_start_file
12-27 14:31:44.590 25093 25885 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_before_start_file. Removing hook.
12-27 14:31:44.591 25093 25885 V mpv     : [cplayer:v] Running hook: auto_profiles/on_load
12-27 14:31:44.592 25093 25885 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_load. Removing hook.
12-27 14:31:44.592 25093 25885 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:31:44.602 25093 25885 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:31:44.603 25093 25885 V mpv     : [ytdl_hook:v] playlist hook
12-27 14:31:44.604 25093 25885 V mpv     : [osd/libass:v] libass API version: 0x1704000
12-27 14:31:44.605 25093 25885 V mpv     : [osd/libass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
12-27 14:31:44.606 25093 25885 V mpv     : [osd/libass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
12-27 14:31:44.607 25093 25885 V mpv     : [osd/libass:v] Setting up fonts...
12-27 14:31:44.608 25093 25885 V mpv     : [osd/libass:info] can't find selected font provider
12-27 14:31:44.608 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:44.608 25093 25885 V mpv     : [osd/libass:v] Done.
12-27 14:31:44.609 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:44.610 25093 25885 V mpv     : [stream_callback:v] Opening https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=vnYf1LPPGH18on8BLWsIp9K5Qxg7dDqhYHYPATMImOE&exp=1798371074&uid=86d64e83e23d7038
12-27 14:31:44.611 25093 25885 V mpv     : [ffmpeg:v] Opening https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=vnYf1LPPGH18on8BLWsIp9K5Qxg7dDqhYHYPATMImOE&exp=1798371074&uid=86d64e83e23d7038
12-27 14:31:45.111 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:45.111 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:45.612 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:45.613 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:46.029 25093 25885 V mpv     : [ffmpeg:v] Mime-type: 'video/x-matroska'
12-27 14:31:46.033 25093 25885 V mpv     : [demux:v] Trying demuxers for level=normal.
12-27 14:31:46.036 25093 25885 V mpv     : [ffmpeg:v] stream level seek from 12072 to 1415324
12-27 14:31:46.114 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:46.114 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:46.616 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:46.616 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:47.117 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:47.117 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:47.218 25093 25885 V mpv     : [mkv:v] New edition 0
12-27 14:31:47.219 25093 25885 V mpv     : [mkv:v] Default edition flag: 0
12-27 14:31:47.220 25093 25885 V mpv     : [mkv:v] Deferring reading cues.
12-27 14:31:47.221 25093 25885 V mpv     : [mkv:v] All headers are parsed!
12-27 14:31:47.618 25093 25093 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:31:47.619 25093 25093 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:31:47.755 25093 25885 V mpv     : [demux:v] Detected file format: Matroska
12-27 14:31:47.757 25093 25885 V mpv     : [cplayer:v] Opening done: https://node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=vnYf1LPPGH18on8BLWsIp9K5Qxg7dDqhYHYPATMImOE&exp=1798371074&uid=86d64e83e23d7038
12-27 14:31:47.758 25093 25885 V mpv     : [cplayer:v] Running hook: auto_profiles/on_preloaded
12-27 14:31:47.760 25093 25885 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_preloaded. Removing hook.
12-27 14:31:47.761 25093 25885 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_preloaded
12-27 14:31:47.762 25093 25885 V mpv     : [mkv:v] select track 0
12-27 14:31:47.762 25093 25885 V mpv     : [mkv:v] select track 1
12-27 14:31:47.763 25093 25885 V mpv     : [mkv:v] select track 3
12-27 14:31:47.764 25093 25885 V mpv     : [cplayer:info] ● Video  --vid=1               '' (h264 1920x800 23.976 fps) [default]
12-27 14:31:47.765 25093 25885 V mpv     : [cplayer:info] ● Audio  --aid=1  --alang=spa  'Latino' (ac3 6ch 48000 Hz) [default forced]
12-27 14:31:47.766 25093 25885 V mpv     : [cplayer:info] ○ Audio  --aid=2  --alang=eng  'Ingles' (dts 6ch 48000 Hz)
12-27 14:31:47.767 25093 25885 V mpv     : [cplayer:info] ● Subs   --sid=1  --slang=spa  'Forzados' (subrip) [default forced]
12-27 14:31:47.767 25093 25885 V mpv     : [cplayer:info] ○ Subs   --sid=2  --slang=spa  'Completos' (subrip)
12-27 14:31:47.768 25093 25885 V mpv     : [display-tags:info] File tags:
12-27 14:31:47.769 25093 25885 V mpv     : [display-tags:info]  Title: 
12-27 14:31:47.769 25093 25885 V mpv     : [vd:v] Container reported FPS: 23.976024
12-27 14:31:47.770 25093 25885 V mpv     : [vd:v] Codec list:
12-27 14:31:47.770 25093 25885 V mpv     : [vd:v]     h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
12-27 14:31:47.771 25093 25885 V mpv     : [vd:v]     h264_v4l2m2m (h264) - V4L2 mem2mem H.264 decoder wrapper
12-27 14:31:47.772 25093 25885 V mpv     : [vd:v]     h264_mediacodec (h264) - H.264 Android MediaCodec decoder
12-27 14:31:47.774 25093 25885 V mpv     : [vd:v] Opening decoder h264
12-27 14:31:47.774 25093 25885 V mpv     : [vd:v] Looking at hwdec h264_mediacodec-mediacodec-copy...
12-27 14:31:47.775 25093 25885 V mpv     : [vd:v] Trying hardware decoding via h264_mediacodec-mediacodec-copy.
12-27 14:31:47.776 25093 25885 V mpv     : [vd:v] Using underlying hw-decoder 'h264_mediacodec'
12-27 14:31:47.777 25093 25885 V mpv     : [vd:v] Requesting 4 threads for decoding.
12-27 14:31:47.778 25093 25885 V mpv     : [vd:v] Pixel formats supported by decoder: mediacodec
12-27 14:31:47.779 25093 25885 V mpv     : [vd:v] Codec profile: High (0x64)
12-27 14:31:47.780 25093 25885 V mpv     : [vd:v] Requesting pixfmt 'mediacodec' from decoder.
12-27 14:31:47.780 25093 25885 V mpv     : [ffmpeg/video:error] h264_mediacodec: Both surface and native_window are NULL
12-27 14:31:47.781 25093 25885 V mpv     : [ffmpeg/video:v] h264_mediacodec: Using surface 0x0
12-27 14:31:47.782 25093 25885 V mpv     : [ffmpeg/video:error] h264_mediacodec: MediaCodec 0x0 failed to start
12-27 14:31:47.783 25093 25885 V mpv     : [vd:error] Could not open codec.
12-27 14:31:47.784 25093 25885 V mpv     : [vd:v] Attempting next decoding method after failure of h264_mediacodec-mediacodec-copy.
12-27 14:31:47.785 25093 25885 V mpv     : [vd:v] Using software decoding.
12-27 14:31:47.785 25093 25885 V mpv     : [vd:v] Detected 4 logical cores.
12-27 14:31:47.786 25093 25885 V mpv     : [vd:v] Requesting 5 threads for decoding.
12-27 14:31:47.787 25093 25885 V mpv     : [vo/gpu:v] DR path suspected slow/uncached, disabling.
12-27 14:31:47.788 25093 25885 V mpv     : [vd:v] DR failed - disabling.
12-27 14:31:47.789 25093 25885 V mpv     : [vd:v] Selected decoder: h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
12-27 14:31:47.790 25093 25885 V mpv     : event: audio-reconfig
12-27 14:31:47.791 25093 25885 V mpv     : [vf:v] User filter list:
12-27 14:31:47.792 25093 25885 V mpv     : [vf:v]   (empty)
12-27 14:31:47.793 25093 25885 V mpv     : [ad:v] Codec list:
12-27 14:31:47.793 25093 25885 V mpv     : event: audio-reconfig
12-27 14:31:47.794 25093 25885 V mpv     : [ad:v]     ac3 - ATSC A/52A (AC-3)
12-27 14:31:47.795 25093 25885 V mpv     : [ad:v]     ac3_fixed (ac3) - ATSC A/52A (AC-3)
12-27 14:31:47.796 25093 25885 V mpv     : [ad:v] Opening decoder ac3
12-27 14:31:47.796 25093 25885 V mpv     : [ad:v] Requesting 1 threads for decoding.
12-27 14:31:47.797 25093 25885 V mpv     : [ad:v] Selected decoder: ac3 - ATSC A/52A (AC-3)
12-27 14:31:47.798 25093 25885 V mpv     : [af:v] User filter list:
12-27 14:31:47.799 25093 25885 V mpv     : [af:v]   (empty)
12-27 14:31:47.800 25093 25885 V mpv     : event: file-loaded
12-27 14:31:47.800 25093 25885 V mpv     : [sub/ass:v] Using subtitle decoder srt
12-27 14:31:47.801 25093 25885 V mpv     : [sub/ass:v] libass API version: 0x1704000
12-27 14:31:47.802 25093 25885 V mpv     : [sub/ass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
12-27 14:31:47.803 25093 25885 V mpv     : [sub/ass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
12-27 14:31:47.805 25093 25885 V mpv     : [sub/ass:v] Setting up fonts...
12-27 14:31:47.806 25093 25885 V mpv     : [sub/ass:info] can't find selected font provider
12-27 14:31:47.807 25093 25885 V mpv     : [sub/ass:v] Done.
12-27 14:31:47.807 25093 25885 V mpv     : [cplayer:v] Starting playback...
12-27 14:31:47.808 25093 25885 V mpv     : [af:v] [in] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:47.809 25093 25885 V mpv     : [af:v] [userspeed] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:47.809 25093 25885 V mpv     : [af:v] [userspeed] (disabled)
12-27 14:31:47.811 25093 25885 V mpv     : [af:v] [convert] 48000Hz 5.1(side) 6ch floatp
12-27 14:31:47.831 25093 25885 V mpv     : [ao:v] Trying audio driver 'audiotrack'
12-27 14:31:47.832 25093 25885 V mpv     : [ao/audiotrack:v] requested format: 48000 Hz, 5.1(side) channels, floatp
12-27 14:31:47.837 25093 25885 V mpv     : [ao/audiotrack:v] AudioTrack.nativeOutputSampleRate = 48000
12-27 14:31:47.838 25093 25885 V mpv     : [ao/audiotrack:v] Channel layouts:
12-27 14:31:47.839 25093 25885 V mpv     : [ao/audiotrack:v]  - mono
12-27 14:31:47.840 25093 25885 V mpv     : [ao/audiotrack:v]  - stereo
12-27 14:31:47.841 25093 25885 V mpv     : [ao/audiotrack:v]  - 3.0
12-27 14:31:47.842 25093 25885 V mpv     : [ao/audiotrack:v]  - quad
12-27 14:31:47.843 25093 25885 V mpv     : [ao/audiotrack:v]  - 5.0
12-27 14:31:47.847 25093 25885 V mpv     : [ao/audiotrack:v]  - 5.1
12-27 14:31:47.849 25093 25885 V mpv     : [ao/audiotrack:v]  - 6.1(back)
12-27 14:31:47.850 25093 25885 V mpv     : [ao/audiotrack:v]  - 7.1
12-27 14:31:47.852 25093 25885 V mpv     : [ao/audiotrack:v] result: 5.1
12-27 14:31:47.854 25093 25885 V mpv     : [ao/audiotrack:v] Setting bufferSize = 172800 (driver=98400, min=86400, max=172800)
12-27 14:31:47.855 25093 25885 V mpv     : [ao/audiotrack:v] Using NIO ByteBuffer
12-27 14:31:47.858 25093 25885 V mpv     : [ao/audiotrack:v] Using API21 initializer
12-27 14:31:47.862 25093 25885 V mpv     : [ao/audiotrack:v] AudioTrack.getBufferSizeInFrames = 7200
12-27 14:31:47.863 25093 25885 V mpv     : event: audio-reconfig
12-27 14:31:47.864 25093 25885 V mpv     : [ao/audiotrack:v] device buffer: 7200 samples.
12-27 14:31:47.865 25093 25885 V mpv     : [ao/audiotrack:v] using soft-buffer of 9600 samples.
12-27 14:31:47.865 25093 25885 V mpv     : [cplayer:info] AO: [audiotrack] 48000Hz 5.1 6ch float
12-27 14:31:47.867 25093 25885 V mpv     : [cplayer:v] AO: Description: Android AudioTrack audio output
12-27 14:31:47.868 25093 25885 V mpv     : [autoconvert:v] inserting resampler
12-27 14:31:47.868 25093 25885 V mpv     : [swresample:v] format change, reinitializing resampler
12-27 14:31:47.869 25093 25885 V mpv     : [swresample:v] 48000Hz 5.1(side) floatp -> 48000Hz 5.1 float
12-27 14:31:47.870 25093 25885 V mpv     : [swresample:v] Remix: 5.1(side) -> 5.1
12-27 14:31:47.870 25093 25885 V mpv     : [swresample:v] Fudge: sl-sr -> bl-br
12-27 14:31:47.871 25093 25885 V mpv     : [af:v] [out] 48000Hz 5.1 6ch float
12-27 14:31:48.012 25093 25885 V mpv     : [vd:v] Using software decoding.
12-27 14:31:48.014 25093 25885 V mpv     : event: video-reconfig
12-27 14:31:48.015 25093 25885 V mpv     : [vd:v] Decoder format: 1920x800 yuv420p auto/auto/auto/auto/auto CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.016 25093 25885 V mpv     : [vd:v] Using container aspect ratio.
12-27 14:31:48.022 25093 25885 V mpv     : [vf:v] [in] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.025 25093 25885 V mpv     : event: video-reconfig
12-27 14:31:48.027 25093 25885 V mpv     : [vf:v] [userdeint] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.031 25093 25885 V mpv     : [vf:v] [userdeint] (disabled)
12-27 14:31:48.032 25093 25885 V mpv     : [vf:v] [autovflip] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.037 25093 25885 V mpv     : [vf:v] [autovflip] (disabled)
12-27 14:31:48.039 25093 25885 V mpv     : [vf:v] [autorotate] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.041 25093 25885 V mpv     : [vf:v] [autorotate] (disabled)
12-27 14:31:48.042 25093 25885 V mpv     : [vf:v] [convert] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.043 25093 25885 V mpv     : [vf:v] [convert] (disabled)
12-27 14:31:48.044 25093 25885 V mpv     : [vf:v] [out] 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.047 25093 25885 V mpv     : [cplayer:info] VO: [gpu] 1920x800 yuv420p
12-27 14:31:48.048 25093 25885 V mpv     : [cplayer:v] VO: Description: Shader-based GPU Renderer
12-27 14:31:48.049 25093 25885 V mpv     : [vo/gpu:v] reconfig to 1920x800 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-27 14:31:48.050 25093 25885 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:31:48.051 25093 25885 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:31:48.052 25093 25885 V mpv     : [vo/gpu:v] Video source: 1920x800 (1:1)
12-27 14:31:48.053 25093 25885 V mpv     : [vo/gpu:v] Video display: (0, 0) 1920x800 -> (0, 210) 1123x467
12-27 14:31:48.054 25093 25885 V mpv     : [vo/gpu:v] Video scale: 0.584896/0.583750
12-27 14:31:48.055 25093 25885 V mpv     : [vo/gpu:v] OSD borders: l=0 t=210 r=0 b=211
12-27 14:31:48.056 25093 25885 V mpv     : [vo/gpu:v] Video borders: l=0 t=210 r=0 b=211
12-27 14:31:48.057 25093 25885 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:31:48.059 25093 25885 V mpv     : [vo/gpu:v] Texture for plane 0: 1920x800
12-27 14:31:48.060 25093 25885 V mpv     : [vo/gpu:v] Texture for plane 1: 960x400
12-27 14:31:48.061 25093 25885 V mpv     : [vo/gpu:v] Texture for plane 2: 960x400
12-27 14:31:48.061 25093 25885 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:31:48.062 25093 25885 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:31:48.130 25093 25885 V mpv     : [vo/gpu:v] Dither to 10.
12-27 14:31:48.298 25093 25885 V mpv     : [cplayer:v] first video frame after restart shown
12-27 14:31:48.333 25093 25093 E AndroidRuntime: FATAL EXCEPTION: main
12-27 14:31:48.333 25093 25093 E AndroidRuntime: Process: com.amazon.amazonvideo.livingroom, PID: 25093
12-27 14:31:48.333 25093 25093 E AndroidRuntime: java.lang.IllegalArgumentException: Unsupported property type: class java.lang.Number (Kotlin reflection is not available)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at com.streamnext.tv.ui.MpvPlayerEngine.getSpeed(MpvPlayerEngine.kt:199)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at com.streamnext.tv.ui.MpvFunctions.tickUi(MpvFuntions.kt:92)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$uiTicker$1.run(PlayerActivity.kt:182)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at android.os.Handler.handleCallback(Handler.java:958)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 14:31:48.333 25093 25093 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 14:31:48.337 25093 25885 V mpv     : [cplayer:v] audio ready
12-27 14:31:48.338 25093 25885 V mpv     : [cplayer:v] starting audio playback
12-27 14:31:48.349 25093 25885 V mpv     : event: playback-restart
12-27 14:31:48.351 25093 25885 V mpv     : [cplayer:v] playback restart complete @ 0.000000, audio=playing, video=playing
12-27 14:31:48.364 25093 25885 V mpv     : [cplayer:warn] Audio device underrun detected.
12-27 14:31:48.365 25093 25885 V mpv     : [cplayer:v] restarting audio after underrun
12-27 14:31:48.640 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:31:48.831 10092 25140 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:31:48.970   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:48.970   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:48.971   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 14:31:49.150 10092 25140 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:31:49.371 10092 25140 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:31:53.154  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21457 microseconds, longer than interval 20000 microseconds
12-27 14:31:53.166  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xe0954190 start:1
12-27 14:31:53.176  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21589 microseconds, longer than interval 20000 microseconds
12-27 14:31:53.188  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:53.188  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:53.197  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:53.197  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:31:53.197  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21772 microseconds, longer than interval 20000 microseconds
12-27 14:31:58.201  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:32:45.007  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x30 that should not be handled here
12-27 14:32:45.709  1232  1232 E Atv.BtDeviceService: startRemoteDfu: not eligible for upgrade XX:XX:XX:XX:CC:CD
12-27 14:33:44.562 10092 25941 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:33:44.641 10092 25943 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:33:44.780 10092 25943 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:33:44.990 10092 25942 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:33:46.062 10092 25942 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:34:45.884  9269 25956 E adbd    : Invalid base64 key 
12-27 14:34:45.922  9269 25956 E adbd    : Invalid base64 key 
12-27 14:34:45.922  9269 25956 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:34:50.847   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 112 ms
12-27 14:34:57.703 10092 25958 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:35:00.202  9269 25965 E adbd    : Invalid base64 key 
12-27 14:35:00.227  9269 25965 E adbd    : Invalid base64 key 
12-27 14:35:00.228  9269 25965 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:35:09.929  9269 25970 E adbd    : Invalid base64 key 
12-27 14:35:09.952  9269 25970 E adbd    : Invalid base64 key 
12-27 14:35:09.952  9269 25970 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:35:42.185  9269 25976 E adbd    : Invalid base64 key 
12-27 14:35:42.216  9269 25976 E adbd    : Invalid base64 key 
12-27 14:35:42.216  9269 25976 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:35:50.932   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 197 ms
12-27 14:35:56.939  9269 25981 E adbd    : Invalid base64 key 
12-27 14:35:56.975  9269 25981 E adbd    : Invalid base64 key 
12-27 14:35:56.976  9269 25981 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:36:01.176 10092 25983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:36:09.025 10092 25984 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:36:09.932  9269 25992 E adbd    : Invalid base64 key 
12-27 14:36:09.975  9269 25992 E adbd    : Invalid base64 key 
12-27 14:36:09.975  9269 25992 E adbd    : [server]: Handshake failed in SSL_accept/SSL_connect [CERTIFICATE_VERIFY_FAILED]
12-27 14:36:50.875   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 139 ms
12-27 14:37:02.713 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:02.788 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:03.794 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:37:04.199 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:37:04.311 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:37:05.148 10092 25983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:05.157 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:05.196 10092 26042 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:06.718   715  1809 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:06.994 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:07.101 26058 26058 E reamx:smarthome: Not starting debugger since process cannot load the jdwp agent.
12-27 14:37:08.115 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:08.308 26110 26110 E .apps.tv.dreamx: Not starting debugger since process cannot load the jdwp agent.
12-27 14:37:08.877 26140 26140 E ten.setupwraith: Not starting debugger since process cannot load the jdwp agent.
12-27 14:37:10.484   715   922 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:10.587 26110 26224 E .apps.tv.dreamx: No package ID 77 found for resource ID 0x770b0013.
12-27 14:37:10.608 26110 26224 E FA      : Missing google_app_id. Firebase Analytics disabled. See https://goo.gl/NAOOOI
12-27 14:37:10.609 26110 26224 E FA      : Uploading is not possible. App measurement disabled
12-27 14:37:10.703 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.782   715  1030 E WifiService: Attempt to retrieve passpoint with invalid scanResult List
12-27 14:37:10.821 32266 32551 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:10.824 32266 26231 E WifiScanner: listener does not exist
12-27 14:37:10.848   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 14:37:10.848   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:37:10.848   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:37:10.861 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.861 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.925 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.926 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.935 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.935 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.940 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:10.940 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:11.272 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:11.274 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.465 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.466 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.479 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.480 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.491 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:12.492 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:13.036 10092 26042 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:13.059 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:13.152 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:13.565 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:13.941 10092 25985 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:14.533   715  1046 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:14.685 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:19.806   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:19.864   715  1030 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:19.916 32266 32551 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:20.070 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.079 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.080 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.169 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.170 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.183 10092 25983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:20.189 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.190 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.200 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.203 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.211 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.212 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.222 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.223 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.264 10092 25983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:20.638 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.639 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.648 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.649 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.659 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.660 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.669 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.670 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.678 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:20.679 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:21.382 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:21.383 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:21.384 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:22.659 10092 25983 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:22.677 10092 26042 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:37:22.682 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:24.194   715  1030 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:24.350 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:30.487   715  2454 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: No service published for: oem_lock
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: android.os.ServiceManager$ServiceNotFoundException: No service published for: oem_lock
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.os.ServiceManager.getServiceOrThrow(ServiceManager.java:166)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.SystemServiceRegistry$81.createService(SystemServiceRegistry.java:1029)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.SystemServiceRegistry$81.createService(SystemServiceRegistry.java:1026)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.SystemServiceRegistry$StaticServiceFetcher.getService(SystemServiceRegistry.java:2030)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.SystemServiceRegistry.getSystemService(SystemServiceRegistry.java:1647)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.ContextImpl.getSystemService(ContextImpl.java:2212)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.view.ContextThemeWrapper.getSystemService(ContextThemeWrapper.java:188)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.Activity.getSystemService(Activity.java:7365)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.settings.system.development.OemUnlockPreferenceController.<init>(OemUnlockPreferenceController.java:44)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.settings.system.development.DevelopmentFragment.onCreatePreferences(DevelopmentFragment.java:383)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.preference.PreferenceFragmentCompat.onCreate(PreferenceFragmentCompat.java:161)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.settings.SettingsPreferenceFragment.onCreate(SettingsPreferenceFragment.java:97)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.settings.system.development.DevelopmentFragment.onCreate(DevelopmentFragment.java:328)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.Fragment.performCreate(Fragment.java:3084)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentStateManager.create(FragmentStateManager.java:504)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentStateManager.moveToExpectedState(FragmentStateManager.java:268)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.executeOpsTogether(FragmentManager.java:1938)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.removeRedundantOperationsAndExecute(FragmentManager.java:1835)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.execSingleAction(FragmentManager.java:1747)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.BackStackRecord.commitNowAllowingStateLoss(BackStackRecord.java:323)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.twopanelsettings.TwoPanelSettingsFragment.startPreferenceFragment(TwoPanelSettingsFragment.java:429)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.settings.overlay.FeatureFactoryImplTwoPanel$SettingsFragment.onPreferenceStartInitialScreen(FeatureFactoryImplTwoPanel.java:154)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.tv.twopanelsettings.TwoPanelSettingsFragment.onViewCreated(TwoPanelSettingsFragment.java:228)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.Fragment.performViewCreated(Fragment.java:3133)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentStateManager.createView(FragmentStateManager.java:585)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentStateManager.moveToExpectedState(FragmentStateManager.java:272)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentStore.moveToExpectedState(FragmentStore.java:114)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.moveToState(FragmentManager.java:1451)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.dispatchStateChange(FragmentManager.java:3029)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentManager.dispatchActivityCreated(FragmentManager.java:2947)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentController.dispatchActivityCreated(FragmentController.java:263)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at androidx.fragment.app.FragmentActivity.onStart(FragmentActivity.java:350)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.Instrumentation.callActivityOnStart(Instrumentation.java:1582)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.Activity.performStart(Activity.java:8628)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.ActivityThread.handleStartActivity(ActivityThread.java:3807)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.servertransaction.TransactionExecutor.performLifecycleSequence(TransactionExecutor.java:225)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.servertransaction.TransactionExecutor.cycleToPath(TransactionExecutor.java:205)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.servertransaction.TransactionExecutor.executeLifecycleState(TransactionExecutor.java:177)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:98)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2443)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.os.Looper.loopOnce(Looper.java:205)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.os.Looper.loop(Looper.java:294)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 14:37:30.661 32266 32266 E SystemServiceRegistry: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 14:37:30.695 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.790 32266 32551 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:30.807 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.807 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.828 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.829 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.838 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.839 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.843 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.844 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.860 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:30.861 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.217 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.218 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.316 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.317 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.417 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.418 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.501 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.502 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.750 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:32.752 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:34.120 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:34.122 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:34.973 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:34.975 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.426 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.427 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.483 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.485 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.493 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.494 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.500 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.501 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.507 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.507 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.511 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.512 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.516 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.517 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.589 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:35.590 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:36.170 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:36.172 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:36.212   271   280 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup9 (../../devices/platform/usb-power-monitor/power_supply/bc12-psy-usb-power-monitor/wakeup9): Permission denied
12-27 14:37:36.215   271   280 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup7 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-source-psy-4-004e/wakeup7): Permission denied
12-27 14:37:36.229   271   280 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup8 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-max-source-psy-4-004e/wakeup8): Permission denied
12-27 14:37:41.406 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.682 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.683 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.703 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.704 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.712 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.713 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.718 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.719 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.725 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:41.726 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:37:42.074 32266 32551 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:37:42.084 32266 32551 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:37:45.890  1232  1232 E Atv.BtDeviceService: startRemoteDfu: not eligible for upgrade XX:XX:XX:XX:CC:CD
12-27 14:37:52.048   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 170 ms
12-27 14:37:57.840  9269 26273 E adbd    : Invalid base64 key 
12-27 14:37:58.436 10108 10559 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:37:58.528 10108 10559 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:38:51.667   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 367 ms
12-27 14:38:52.516   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 346 ms
12-27 14:39:34.828 23612 26317 E AdservicesUtils: Encountered NoClassDefFoundError to Update Adservices Ad ID: 
12-27 14:39:34.828 23612 26317 E AdservicesUtils: java.lang.NoClassDefFoundError: Failed resolution of: Landroid/adservices/common/UpdateAdIdRequest$Builder;
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	at com.google.android.gms.ads.identifier.util.d.e(:com.google.android.gms@265031115@26.50.31 (180300-1043742057):29)
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	at com.google.android.gms.ads.identifier.util.a.run(:com.google.android.gms@265031115@26.50.31 (180300-1043742057):9)
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:644)
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	at java.lang.Thread.run(Thread.java:1012)
12-27 14:39:34.828 23612 26317 E AdservicesUtils: Caused by: java.lang.ClassNotFoundException: android.adservices.common.UpdateAdIdRequest$Builder
12-27 14:39:34.828 23612 26317 E AdservicesUtils: 	... 5 more
12-27 14:39:51.643   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 341 ms
12-27 14:39:52.900   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 167 ms
12-27 14:39:57.068 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.103 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.104 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.115 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.117 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.122 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.123 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.134 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.135 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.144 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.145 32266 32266 E ThemeUtils: View class com.android.tv.twopanelsettings.SmoothScalingTextView is an AppCompat widget that can only be used with a Theme.AppCompat theme (or descendant).
12-27 14:39:57.164 32266 32551 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:39:57.183 32266 32551 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:39:57.195 32266 32551 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:40:00.313   715   769 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:40:00.440 10092 26330 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:00.445 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:40:00.504   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 131 ms
12-27 14:40:00.600 10092 26330 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:00.612   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 106 ms
12-27 14:40:00.923 10092 26330 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:00.928   419   450 E IPCThreadState: binder thread pool (1 threads) starved for 129 ms
12-27 14:40:01.036   419   450 E IPCThreadState: binder thread pool (1 threads) starved for 105 ms
12-27 14:40:01.192 10092 26330 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:04.689 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:40:04.907 10092 10441 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 14:40:07.715   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 14:40:07.716   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 14:40:08.567 10092 26351 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:08.734 10092 26351 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:08.914   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:40:08.918   715  2913 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 14:40:09.032 10092 10441 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:40:09.382 10092 26329 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 14:40:13.995   715  2454 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:40:16.382 26359 26377 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:40:17.060   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:40:25.231   715  1882 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 14:40:25.245   715  1882 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 14:40:26.656 26359 26377 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:40:26.768   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 14:40:26.769   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:40:26.769   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:40:26.813   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 14:40:26.813   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:40:26.813   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 14:40:33.592  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 14:40:33.607   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 14:40:38.263  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21927 microseconds, longer than interval 20000 microseconds
12-27 14:40:38.278  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xe097dff0 start:1
12-27 14:40:38.285  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21846 microseconds, longer than interval 20000 microseconds
12-27 14:40:38.299  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:40:38.299  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:40:38.307  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22278 microseconds, longer than interval 20000 microseconds
12-27 14:40:38.309  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:40:38.309  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 14:40:52.052   419   450 E IPCThreadState: binder thread pool (1 threads) starved for 195 ms
12-27 14:40:53.383   419   450 E IPCThreadState: binder thread pool (1 threads) starved for 239 ms
12-27 14:41:00.619 26359 27445 V mpv     : [cplayer:v] mpv v0.41.0-174-g76a5eba99 Copyright © 2000-2026 mpv/MPlayer/mplayer2 projects
12-27 14:41:00.621 26359 27445 V mpv     : [cplayer:v]  built on Feb 13 2026 22:22:01
12-27 14:41:00.622 26359 26359 D StreamNextPlayer: Reproducción iniciada con MPV
12-27 14:41:00.623 26359 27445 V mpv     : [cplayer:v] libplacebo version: v7.360.0 (v7.360.0)
12-27 14:41:00.624 26359 27445 V mpv     : [cplayer:v] FFmpeg version: N-122742-ga7522f3fef
12-27 14:41:00.624 26359 27445 V mpv     : [cplayer:v] FFmpeg library versions:
12-27 14:41:00.625 26359 27445 V mpv     : [cplayer:v]    libavcodec      62.23.103
12-27 14:41:00.628 26359 27445 V mpv     : [cplayer:v]    libavdevice     62.2.100
12-27 14:41:00.629 26359 27445 V mpv     : [cplayer:v]    libavfilter     11.12.100
12-27 14:41:00.630 26359 27445 V mpv     : [cplayer:v]    libavformat     62.9.101
12-27 14:41:00.631 26359 27445 V mpv     : [cplayer:v]    libavutil       60.25.100
12-27 14:41:00.632 26359 27445 V mpv     : [cplayer:v]    libswresample   6.2.100
12-27 14:41:00.633 26359 27445 V mpv     : [cplayer:v]    libswscale      9.3.100
12-27 14:41:00.633 26359 27445 V mpv     : [cplayer:v] Configuration: -Diconv=disabled -Dlua=enabled -Dlibmpv=true -Dcplayer=false -Dmanpage-build=disabled -Ddefault_library=shared --cross-file=/home/runner/work/mpv-android/mpv-android/buildscripts/prefix/armv7l/crossfile.txt
12-27 14:41:00.634 26359 27445 V mpv     : [cplayer:v] List of enabled features: aaudio android android-media-ndk audiotrack build-date cplugins dvbin egl-android ffmpeg gl glibc-thread-name gpl libass libavdevice libdl libplacebo linux-fstatfs lua memrchr opensles posix ppoll pthread-condattr-setclock vector vt.h zlib
12-27 14:41:00.635 26359 27445 V mpv     : [clipboard:v] Initialized vo clipboard backend.
12-27 14:41:00.635 26359 27445 V mpv     : [cplayer:v] Waiting for scripts...
12-27 14:41:00.691 26359 27445 V mpv     : [cplayer:v] Done loading scripts.
12-27 14:41:00.692 26359 27445 V mpv     : event: idle
12-27 14:41:00.819 26359 26359 W mpv     : attaching surface
12-27 14:41:00.825 26359 27445 V mpv     : [vo/gpu/opengl:v] Initializing GPU context 'android'
12-27 14:41:00.828 26359 27445 V mpv     : [vo/gpu/opengl:v] EGL_VERSION=1.5 Android META-EGL
12-27 14:41:00.830 26359 27445 V mpv     : [vo/gpu/opengl:v] EGL_VENDOR=Android
12-27 14:41:00.831 26359 27445 V mpv     : [vo/gpu/opengl:v] EGL_CLIENT_APIS=OpenGL_ES
12-27 14:41:00.831 26359 27445 V mpv     : [vo/gpu/opengl:v] Trying to create GLES 2.x + context.
12-27 14:41:00.832 26359 27445 V mpv     : [vo/gpu/opengl:v] GL_VERSION='OpenGL ES 3.2 v1.r47p0-01eac0.d11afc3fbb435b14fc71a93974557794'
12-27 14:41:00.833 26359 27445 V mpv     : [vo/gpu/opengl:v] Detected GLES 3.2.
12-27 14:41:00.834 26359 27445 V mpv     : [vo/gpu/opengl:v] GL_VENDOR='ARM'
12-27 14:41:00.835 26359 27445 V mpv     : [vo/gpu/opengl:v] GL_RENDERER='Mali-G31'
12-27 14:41:00.835 26359 27445 V mpv     : [vo/gpu/opengl:v] GL_SHADING_LANGUAGE_VERSION='OpenGL ES GLSL ES 3.20'
12-27 14:41:00.839 26359 27445 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_disjoint_timer_query.
12-27 14:41:00.842 26359 27445 V mpv     : [vo/gpu/opengl:v] Loaded extension GL_EXT_buffer_storage.
12-27 14:41:00.845 26359 27445 V mpv     : [vo/gpu/opengl:v] 16 bit UNORM textures not available.
12-27 14:41:00.846 26359 27445 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:41:00.847 26359 27445 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:41:00.849 26359 27445 V mpv     : [vo/gpu:v] Disabling HDR peak computation (one or more of the following is not supported: compute shaders=0, SSBO=1).
12-27 14:41:00.850 26359 27445 V mpv     : [vo/gpu:v] reconfig to 960x540 rgba rgb/bt.709/srgb/full/display CL=mpeg1/jpeg
12-27 14:41:00.851 26359 27445 V mpv     : event: video-reconfig
12-27 14:41:00.852 26359 27445 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:41:00.853 26359 27445 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:41:00.855 26359 27445 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:41:00.860 26359 27445 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:41:00.861 26359 27445 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:41:00.862 26359 27445 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:41:00.863 26359 27445 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:41:00.863 26359 27445 V mpv     : [vo/gpu:v] Reported display depth: 8
12-27 14:41:00.864 26359 27445 V mpv     : [vo/gpu:v] Texture for plane 0: 960x540
12-27 14:41:00.867 26359 27445 V mpv     : [vo/gpu:v] Testing FBO format rgba16f
12-27 14:41:00.868 26359 27445 V mpv     : [vo/gpu:v] Using FBO format rgba16f.
12-27 14:41:00.876 26359 27445 V mpv     : [cplayer:v] Running hook: auto_profiles/on_before_start_file
12-27 14:41:00.878 26359 27445 V mpv     : event: start-file
12-27 14:41:00.880 26359 27445 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_before_start_file. Removing hook.
12-27 14:41:00.880 26359 27445 V mpv     : [cplayer:v] Running hook: auto_profiles/on_load
12-27 14:41:00.881 26359 27445 V mpv     : [cplayer:v] Failed sending hook command auto_profiles/on_load. Removing hook.
12-27 14:41:00.882 26359 27445 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:41:00.883 26359 27445 V mpv     : [osd/libass:v] libass API version: 0x1704000
12-27 14:41:00.884 26359 27445 V mpv     : [osd/libass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
12-27 14:41:00.912 26359 27445 V mpv     : [osd/libass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
12-27 14:41:00.914 26359 27445 V mpv     : [osd/libass:v] Setting up fonts...
12-27 14:41:00.921 26359 27445 V mpv     : [osd/libass:info] can't find selected font provider
12-27 14:41:00.922 26359 27445 V mpv     : [osd/libass:v] Done.
12-27 14:41:00.924 26359 27445 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:41:00.925 26359 27445 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:41:00.927 26359 27445 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:41:00.928 26359 27445 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:41:00.929 26359 27445 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:41:00.930 26359 27445 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:41:00.932 26359 27445 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:41:00.933 26359 27445 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:41:00.934 26359 27445 V mpv     : [vo/gpu:v] Resize: 1123x888
12-27 14:41:00.935 26359 27445 V mpv     : [vo/gpu:v] Window size: 1123x888 (Borders: l=0 t=0 r=0 b=0)
12-27 14:41:00.936 26359 27445 V mpv     : [vo/gpu:v] Video source: 960x540 (1:1)
12-27 14:41:00.937 26359 27445 V mpv     : [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 128) 1123x631
12-27 14:41:00.938 26359 27445 V mpv     : [vo/gpu:v] Video scale: 1.169792/1.168519
12-27 14:41:00.939 26359 27445 V mpv     : [vo/gpu:v] OSD borders: l=0 t=128 r=0 b=129
12-27 14:41:00.940 26359 27445 V mpv     : [vo/gpu:v] Video borders: l=0 t=128 r=0 b=129
12-27 14:41:00.941 26359 27445 V mpv     : [vo/gpu:v] Reported display depth: 10
12-27 14:41:00.942 26359 27445 V mpv     : [cplayer:v] Set property: android-surface-size="1123x888" -> 1
12-27 14:41:00.943 26359 27445 V mpv     : [cplayer:v] Running hook: ytdl_hook/on_load
12-27 14:41:00.945 26359 27445 V mpv     : [ytdl_hook:v] playlist hook
12-27 14:41:00.945 26359 27445 V mpv     : [stream_callback:v] Opening https://relay1.lat-add.com/node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=LNM0ku1ZWB_x3JbEah5ZGtiJNPD4tWBExyxRkXu2xPs&exp=1798371619&uid=86d64e83e23d7038
12-27 14:41:00.954 26359 27445 V mpv     : [ffmpeg:v] Opening https://relay1.lat-add.com/node1.lat-add.com/media/ngmovfile_THRkRVClYGRcWg7J/video.mkv?sig=LNM0ku1ZWB_x3JbEah5ZGtiJNPD4tWBExyxRkXu2xPs&exp=1798371619&uid=86d64e83e23d7038
12-27 14:41:01.013 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:01.013 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:01.514 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:01.514 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:02.017 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:02.018 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:02.251 26359 27445 V mpv     : [ffmpeg:v] Mime-type: 'video/x-matroska'
12-27 14:41:02.256 26359 27445 V mpv     : [demux:v] Trying demuxers for level=normal.
12-27 14:41:02.274 26359 27445 V mpv     : [ffmpeg:v] stream level seek from 12072 to 1415324
12-27 14:41:02.519 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:02.519 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:03.022 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:03.024 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:03.495 26359 27445 V mpv     : [mkv:v] New edition 0
12-27 14:41:03.496 26359 27445 V mpv     : [mkv:v] Default edition flag: 0
12-27 14:41:03.497 26359 27445 V mpv     : [mkv:v] Deferring reading cues.
12-27 14:41:03.499 26359 27445 V mpv     : [mkv:v] All headers are parsed!
12-27 14:41:03.525 26359 26359 V mpv     : mpv_get_property(time-pos) format 5 was unavailable
12-27 14:41:03.526 26359 26359 V mpv     : mpv_get_property(duration) format 5 was unavailable
12-27 14:41:03.872 26359 27445 V mpv     : [demux:v] Detected file format: Matroska

