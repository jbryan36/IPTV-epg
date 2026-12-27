$ logcat -v threadtime *:E StreamNextPlayer:D mpv:V
--------- beginning of system
12-27 20:45:24.233   715  2473 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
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
12-27 20:45:54.150 30712 31804 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.295 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.668 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.890 30712 31806 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.586 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.669 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:38.533   715   748 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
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
12-27 20:47:28.387 31841 31841 E Ae: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 20:45:54.150 30712 31804 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.295 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.668 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.890 30712 31806 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.586 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.669 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:38.533   715   748 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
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
12-27 20:47:28.387 31841 31841 E Ae: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 20:45:53.760 30438 30438 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 20:45:54.150 30712 31804 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.295 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.668 30712 31805 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:45:54.890 30712 31806 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.586 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:33.669 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:46:38.533   715   748 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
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
12-27 20:47:28.894 30712 31802 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:47:29.195 30712  2878 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:47:29.427 30712  2879 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:53:34.497 30712  2941 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:53:46.433 30712  2941 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 20:53:46.459   715  2559 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:21:30.604 30712 32315 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:33.654   715   798 E VerityUtils: Failed to measure fs-verity, errno 95: /mnt/expand/c3dd6d92-ab05-461a-afa7-8d613bd74c3b/app/~~vNFkRASzJ1cfA70FHrSjgg==/com.amazon.amazonvideo.livingroom-ctD8m2CWWrPq9Z5EfymrnA==/base.apk
12-27 21:21:43.394 30712  1088 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:43.500 30712  1088 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:44.162 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:45.184 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:48.110 30712  1088 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:50.307 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:50.326 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:50.351 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:50.814 30712  1103 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:21:51.202 30712  1103 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
--------- beginning of main
12-27 21:21:54.050  1604  1604 E e.process.gapps: Not starting debugger since process cannot load the jdwp agent.
12-27 21:21:54.404  1401  1600 E .apps.tv.dreamx: No package ID 77 found for resource ID 0x770b0013.
12-27 21:21:54.559  1401  1600 E FA      : Missing google_app_id. Firebase Analytics disabled. See https://goo.gl/NAOOOI
12-27 21:21:54.562  1401  1600 E FA      : Uploading is not possible. App measurement disabled
12-27 21:21:55.184  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 36986 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.206  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21885 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.229  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 23024 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.245   403   647 E audio_virtual_buf: mixer_16bit_thread underrun happens read=5573397805699 write=5573392000000 diff=5805699
12-27 21:21:55.252  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22228 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.257  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1054d0 start:1
12-27 21:21:55.274  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22341 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.297  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22766 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.308  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:21:55.308  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:21:55.319  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22181 microseconds, longer than interval 20000 microseconds
12-27 21:21:55.332  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:21:55.332  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:21:55.342  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22995 microseconds, longer than interval 20000 microseconds
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: Trace stream ttl refresh timed out after 1522526 ms. Complete trace: # wpq@5d6c2e46
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: wpv: 
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:1509)
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:1509)
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: 	at tk_trace.stream refresh(Started After:0)
12-27 21:21:56.460 30712 30740 E TraceManagerImpl: 	at tk_trace.stream ttl refresh(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: Trace Back pressed timed out after 1702056 ms. Complete trace: # wpq@723b626b
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: wpv: 
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.GIL:ClearcutTransmitter(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.GIL:NVLGraftHandler(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.GIL:AutoProcessBatch(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.onStart HomeActivity(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.finish(Started After:0)
12-27 21:21:56.460 30712 30739 E TraceManagerImpl: 	at tk_trace.Back pressed(Started After:0)
12-27 21:21:56.461 30712 30740 E TraceManagerImpl: Trace ExpirationTimeRefresher timed out after 2250100 ms. Complete trace: # wpq@673726f0
12-27 21:21:56.461 30712 30740 E TraceManagerImpl: wpv: 
12-27 21:21:56.461 30712 30740 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:1)
12-27 21:21:56.461 30712 30740 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:0)
12-27 21:21:56.461 30712 30740 E TraceManagerImpl: 	at tk_trace.ExpirationTimeRefresher(Started After:0)
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: Trace stream ttl refresh timed out after 1522656 ms. Complete trace: # wpq@8329e376
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: wpv: 
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:1509)
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:1509)
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: 	at tk_trace.stream refresh(Started After:0)
12-27 21:21:56.461 30712 30739 E TraceManagerImpl: 	at tk_trace.stream ttl refresh(Started After:0)
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: Trace stream ttl refresh timed out after 2190117 ms. Complete trace: # wpq@5091c43c
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: wpv: 
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: 	at tk_trace.upsert stream(Started After:29)
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: 	at tk_trace.fetch stream(Started After:27)
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: 	at tk_trace.stream refresh(Started After:0)
12-27 21:21:56.462 30712 30739 E TraceManagerImpl: 	at tk_trace.stream ttl refresh(Started After:0)
12-27 21:21:58.594  1712  1712 E ding:background: Not starting debugger since process cannot load the jdwp agent.
12-27 21:21:59.955   715  1098 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:21:59.971   715  1098 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:22:00.283 30712  1088 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:00.334  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:22:00.342 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:00.477 30712  1088 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:00.843 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:04.774   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:05.306 30712  1106 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:07.420  1802  1823 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:08.204   715  1098 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:14.683 30712 30743 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 21:22:15.534 30712 32315 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:15.555 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:23.444   715  1883 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:23.451   715  1883 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:22:23.547 30712 32315 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:23.562 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:23.574   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:22:23.574   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:22:23.574   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:22:23.576   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:22:23.576   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:22:23.576   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:22:23.615 30712 32315 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:24.119 30712  1106 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:24.970   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:25.281  1802  1823 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:25.865   715  1894 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:28.553 30712  1107 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:22:34.439   715  1894 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:22:34.454   715  1894 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:22:35.774  1802  1823 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:22:39.103   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:22:39.103   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:22:39.249   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:22:39.249   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:22:46.814  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:22:49.700   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 21:23:03.618  1232  1232 E Atv.BtDeviceService: startRemoteDfu: not eligible for upgrade XX:XX:XX:XX:CC:CD
12-27 21:23:06.845  1712  1832 E JavaBinder: !!! FAILED BINDER TRANSACTION !!!  (parcel size = 416)
12-27 21:23:07.080  2861  2861 E ocess.gservices: Not starting debugger since process cannot load the jdwp agent.
12-27 21:23:07.153   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:07.671  2861  2894 E GmsClient: unable to connect to service: com.google.android.gms.gservices.START on com.google.android.gms
12-27 21:23:07.791  1473  1568 E AbstractLogEventBuilder: The provided ProductIdOrigin 3 is not one of the process-level expected values: 1 or 2
12-27 21:23:11.039   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:25.213  1802  1802 E InputEventReceiver: Exception dispatching input event.
12-27 21:23:25.214  1802  1802 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.lang.String.format(String.java:4017)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:951)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$29(PlayerActivity.kt:814)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$0srptFjI9w6-vNvUsWk8E1Sj-_0(Unknown Source:0)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda9.invoke(D8$$SyntheticClass:0)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:23:25.253  1802  1802 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: FATAL EXCEPTION: main
12-27 21:23:25.282  1802  1802 E AndroidRuntime: Process: com.netflix.ninja, PID: 1802
12-27 21:23:25.282  1802  1802 E AndroidRuntime: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at java.lang.String.format(String.java:4017)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:951)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$29(PlayerActivity.kt:814)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$0srptFjI9w6-vNvUsWk8E1Sj-_0(Unknown Source:0)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda9.invoke(D8$$SyntheticClass:0)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.282  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:23:25.289  1802  1802 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:23:25.450   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:23:25.450   602   653 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 21:23:25.454   612  1941 E C2SoftAvcDec: fetchGraphicBlock for Output failed with status 22
12-27 21:23:25.457   612  1941 E Codec2-types: ClientManager::postSend -- returned error: 3.
12-27 21:23:25.457   612  1941 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 21:23:25.457   612  1941 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 21:23:25.457   612  1941 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 21:23:25.457   612  1941 E Codec2-types: Invalid C2Buffer::data.
12-27 21:23:25.457   612  1941 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 21:23:25.457   612  1941 E Codec2-types: Invalid C2Work::input.
12-27 21:23:25.457   612  1941 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 21:23:25.457   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:23:25.457   602   653 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 21:23:25.607   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:23:25.607   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:23:25.719   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:23:25.719   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:23:25.760 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:25.800 30712  3730 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:23:26.068   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:23:26.068   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:23:26.131 30712  3730 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:23:26.406 30712  3729 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:23:27.802   715   922 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:23:30.103  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1076b0 start:1
12-27 21:23:30.111  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21998 microseconds, longer than interval 20000 microseconds
12-27 21:23:30.129  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:30.129  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:30.133  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22137 microseconds, longer than interval 20000 microseconds
12-27 21:23:30.139  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:30.139  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:30.155  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22333 microseconds, longer than interval 20000 microseconds
12-27 21:23:30.259  3755  3773 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:30.679   715   963 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:23:35.140  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:23:35.955   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:23:35.963   715  2913 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:23:37.201  3755  3773 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:37.325   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:23:37.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:23:37.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:23:40.746   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:23:40.746   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:23:40.893   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:23:40.893   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:23:48.475  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:23:48.645   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:23:53.166  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1072d0 start:1
12-27 21:23:53.170  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22641 microseconds, longer than interval 20000 microseconds
12-27 21:23:53.190  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:53.190  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:53.193  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22782 microseconds, longer than interval 20000 microseconds
12-27 21:23:53.205  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:53.206  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:23:53.216  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 23175 microseconds, longer than interval 20000 microseconds
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: Trace onReady KatnissVoiceInteractionService timed out after 8057125 ms. Complete trace: # joo@727aa833
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: jot: 
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: 	at tk_trace.Read AccountData(Started After:1)
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: 	at tk_trace.Get AccountData(Started After:1)
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: 	at tk_trace.onReady KatnissVoiceInteractionService(Started After:0)
12-27 21:24:08.254 24814 24864 E katniss_interactor_TraceManagerImpl: 	at tk_trace.onReady KatnissVoiceInteractionService(Started After:0)
12-27 21:24:13.682   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:24:18.721  3755  3755 E InputEventReceiver: Exception dispatching input event.
12-27 21:24:18.721  3755  3755 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:24:18.761  3755  3755 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: FATAL EXCEPTION: main
12-27 21:24:18.783  3755  3755 E AndroidRuntime: Process: com.netflix.ninja, PID: 3755
12-27 21:24:18.783  3755  3755 E AndroidRuntime: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.783  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:24:18.790  3755  3755 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:24:18.943   612  3820 E C2SoftAvcDec: fetchGraphicBlock for Output failed with status 22
12-27 21:24:18.952   602  1133 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:24:18.952   602  1133 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 21:24:18.952   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:24:18.952   602   653 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 21:24:18.975   612  3820 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 21:24:18.975   612  3820 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 21:24:18.975   612  3820 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 21:24:18.975   612  3820 E Codec2-types: Invalid C2Buffer::data.
12-27 21:24:18.975   612  3820 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 21:24:18.975   612  3820 E Codec2-types: Invalid C2Work::input.
12-27 21:24:18.975   612  3820 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 21:24:19.039 30712  1106 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:24:19.118   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:24:19.118   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:24:19.232   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:24:19.232   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:24:19.278 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:24:19.578   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:24:19.578   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:24:23.570  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21438 microseconds, longer than interval 20000 microseconds
12-27 21:24:23.582  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1055f0 start:1
12-27 21:24:23.592  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21628 microseconds, longer than interval 20000 microseconds
12-27 21:24:23.594  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:24:23.594  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:24:23.602  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:24:23.603  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:24:23.614  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22018 microseconds, longer than interval 20000 microseconds
12-27 21:24:25.241   715  1894 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:24:27.472  5024  5045 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:24:27.877   715   922 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:24:28.604  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:24:33.576   715  1894 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:24:33.581   715  1894 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:24:34.953  5024  5045 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:24:35.091   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:24:35.091   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:24:35.091   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:24:37.097   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 21:24:37.098   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 21:24:37.813   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:24:37.813   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:24:37.961   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:24:37.961   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:24:45.042  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:24:45.212   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:24:49.403   271 13891 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup9 (../../devices/platform/usb-power-monitor/power_supply/bc12-psy-usb-power-monitor/wakeup9): Permission denied
12-27 21:24:49.410   271 13891 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup7 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-source-psy-4-004e/wakeup7): Permission denied
12-27 21:24:49.442   271 13891 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup8 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-max-source-psy-4-004e/wakeup8): Permission denied
12-27 21:24:53.942   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 21:24:53.942   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 3E
12-27 21:24:59.551   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 21:25:01.249  1217  1369 E bluetooth: packages/modules/Bluetooth/system/gd/os/linux_generic/files.cc:221 FileCreatedTime: unable to read '/data/misc/bluetooth/logs/btsnooz_hci.log' file metadata, error: No such file or directory
12-27 21:25:10.309  5024  5024 E InputEventReceiver: Exception dispatching input event.
12-27 21:25:10.309  5024  5024 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.343  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:25:10.344  5024  5024 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: FATAL EXCEPTION: main
12-27 21:25:10.353  5024  5024 E AndroidRuntime: Process: com.netflix.ninja, PID: 5024
12-27 21:25:10.353  5024  5024 E AndroidRuntime: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.353  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:25:10.357  5024  5024 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:25:10.493   612  5092 E C2SoftAvcDec: fetchGraphicBlock for Output failed with status 22
12-27 21:25:10.499   602  1133 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:25:10.499   602  1133 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 21:25:10.500   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:25:10.500   602   653 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 21:25:10.513   612  5092 E Codec2-types: ClientManager::postSend -- returned error: 3.
12-27 21:25:10.513   612  5092 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 21:25:10.513   612  5092 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 21:25:10.513   612  5092 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 21:25:10.513   612  5092 E Codec2-types: Invalid C2Buffer::data.
12-27 21:25:10.513   612  5092 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 21:25:10.513   612  5092 E Codec2-types: Invalid C2Work::input.
12-27 21:25:10.513   612  5092 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 21:25:10.638   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:25:10.638   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:25:10.751   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:25:10.751   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:25:10.832 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:25:10.899 30712  3730 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:25:11.148   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:25:11.148   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:25:11.325 30712  3730 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:25:11.551 30712  3730 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:25:15.156  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22040 microseconds, longer than interval 20000 microseconds
12-27 21:25:15.159  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc1043f0 start:1
12-27 21:25:15.179  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22007 microseconds, longer than interval 20000 microseconds
12-27 21:25:15.182  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:25:15.183  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:25:15.192  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:25:15.192  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:25:15.201  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21792 microseconds, longer than interval 20000 microseconds
12-27 21:25:20.196  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:25:53.016   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:25:55.173  6182  6200 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:25:55.581   715  2473 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:26:02.036   715  2473 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:26:02.042   715  2473 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:26:03.079   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 196 ms
12-27 21:26:03.353  6182  6200 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:26:03.510   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:26:03.510   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:26:03.510   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:26:06.271   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:26:06.271   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:26:06.417   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:26:06.417   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:26:13.534  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:26:13.634   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:26:18.247  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc102230 start:1
12-27 21:26:18.253  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22809 microseconds, longer than interval 20000 microseconds
12-27 21:26:18.255  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:18.255  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:18.264  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:18.264  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:18.275  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22150 microseconds, longer than interval 20000 microseconds
12-27 21:26:27.780   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 21:26:37.130  6182  6182 E InputEventReceiver: Exception dispatching input event.
12-27 21:26:37.130  6182  6182 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at java.lang.String.format(String.java:4017)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:951)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$29(PlayerActivity.kt:814)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$0srptFjI9w6-vNvUsWk8E1Sj-_0(Unknown Source:0)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda9.invoke(D8$$SyntheticClass:0)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.164  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:26:37.165  6182  6182 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: FATAL EXCEPTION: main
12-27 21:26:37.180  6182  6182 E AndroidRuntime: Process: com.netflix.ninja, PID: 6182
12-27 21:26:37.180  6182  6182 E AndroidRuntime: java.util.IllegalFormatConversionException: f != java.lang.Integer
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4539)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.printFloat(Formatter.java:3058)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.util.Formatter$FormatSpecifier.print(Formatter.java:3005)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2678)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at java.lang.String.format(String.java:4017)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openStreamInfoSubmenu(PlayerActivity.kt:951)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$29(PlayerActivity.kt:814)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$0srptFjI9w6-vNvUsWk8E1Sj-_0(Unknown Source:0)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda9.invoke(D8$$SyntheticClass:0)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.180  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:26:37.186  6182  6182 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:26:37.315   612  6251 E C2SoftAvcDec: fetchGraphicBlock for Output failed with status 22
12-27 21:26:37.327   612  6251 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 21:26:37.327   612  6251 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 21:26:37.327   612  6251 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 21:26:37.327   612  6251 E Codec2-types: Invalid C2Buffer::data.
12-27 21:26:37.327   612  6251 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 21:26:37.327   612  6251 E Codec2-types: Invalid C2Work::input.
12-27 21:26:37.327   612  6251 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 21:26:37.328   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:26:37.334   602   653 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 21:26:37.348   602  1133 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:26:37.348   602  1133 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 21:26:37.509   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:26:37.509   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:26:37.623   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:26:37.623   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:26:37.655 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:26:37.729 30712  7250 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:26:37.937   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:26:37.937   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:26:38.125 30712  7250 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:26:38.354 30712  7250 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:26:39.799   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 13
12-27 21:26:41.576 30712 30743 E FrameEvents: updateAcquireFence: Did not find frame.
12-27 21:26:41.935  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc102550 start:1
12-27 21:26:41.947  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 23457 microseconds, longer than interval 20000 microseconds
12-27 21:26:41.952  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:41.952  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:41.963  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:41.963  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:26:41.970  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 22929 microseconds, longer than interval 20000 microseconds
12-27 21:26:42.900   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:26:45.247  7285  7303 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:26:45.665   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:26:46.963  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:26:47.008   404  1426 E android.hardware.bluetooth@1.0-impl: internal_command_event_match: Unhandled event type 14
12-27 21:26:54.783   715  2913 E CellBroadcastUtils: getDefaultCellBroadcastReceiverPackageName: no package found
12-27 21:26:54.794   715  2913 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-27 21:26:56.116  7285  7303 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:26:56.281   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-27 21:26:56.281   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:26:56.281   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-27 21:26:59.023   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:26:59.023   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:26:59.173   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:26:59.173   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:27:01.515   271  1097 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup9 (../../devices/platform/usb-power-monitor/power_supply/bc12-psy-usb-power-monitor/wakeup9): Permission denied
12-27 21:27:01.519   271  1097 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup7 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-source-psy-4-004e/wakeup7): Permission denied
12-27 21:27:01.547   271  1097 E android.system.suspend-service: Error opening kernel wakelock stats for: wakeup8 (../../devices/platform/soc/ff800000.aobus/ff805000.i2c/i2c-4/4-004e/power_supply/tcpm-max-source-psy-4-004e/wakeup8): Permission denied
12-27 21:27:02.999   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 115 ms
12-27 21:27:03.647   419   452 E IPCThreadState: binder thread pool (1 threads) starved for 147 ms
12-27 21:27:06.154  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5
12-27 21:27:06.230   945  1049 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:27:16.976  7285  7285 E InputEventReceiver: Exception dispatching input event.
12-27 21:27:16.977  7285  7285 E MessageQueue-JNI: Exception in MessageQueue callback: handleReceiveCallback
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.View.performClick(View.java:7659)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:27:17.024  7285  7285 E MessageQueue-JNI: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: FATAL EXCEPTION: main
12-27 21:27:17.035  7285  7285 E AndroidRuntime: Process: com.netflix.ninja, PID: 7285
12-27 21:27:17.035  7285  7285 E AndroidRuntime: android.content.ActivityNotFoundException: Unable to find explicit activity class {com.netflix.ninja/com.streamnext.tv.ui.MpvActivity}; have you declared this activity in your AndroidManifest.xml, or does your intent not match its declared <intent-filter>?
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Instrumentation.checkStartActivityResult(Instrumentation.java:2236)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Instrumentation.execStartActivity(Instrumentation.java:1878)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5589)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:780)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Activity.startActivityForResult(Activity.java:5547)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at androidx.activity.ComponentActivity.startActivityForResult(ComponentActivity.java:761)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6045)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Activity.startActivity(Activity.java:6012)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.launchMpvActivity(PlayerActivity.kt:724)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.openMainSettingsMenu$lambda$30(PlayerActivity.kt:824)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity.$r8$lambda$FlzXWtCEU9fUDHc-aiRwcWq3vv8(Unknown Source:0)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerActivity$$ExternalSyntheticLambda10.invoke(D8$$SyntheticClass:0)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.createSettingCard$lambda$15$lambda$13(PlayerSettingsDrawer.kt:181)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer.$r8$lambda$ydUT-RODRB1yynzFxWO58156OaE(Unknown Source:0)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.streamnext.tv.ui.PlayerSettingsDrawer$$ExternalSyntheticLambda1.onClick(D8$$SyntheticClass:0)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.View.onKeyUp(View.java:16403)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.KeyEvent.dispatch(KeyEvent.java:2952)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.View.dispatchKeyEvent(View.java:15591)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1961)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.widget.ScrollView.dispatchKeyEvent(ScrollView.java:505)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewGroup.dispatchKeyEvent(ViewGroup.java:1966)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.android.internal.policy.DecorView.superDispatchKeyEvent(DecorView.java:478)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.android.internal.policy.PhoneWindow.superDispatchKeyEvent(PhoneWindow.java:1894)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.app.Activity.dispatchKeyEvent(Activity.java:4335)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.superDispatchKeyEvent(ComponentActivity.kt:96)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at androidx.core.view.KeyEventDispatcher.dispatchKeyEvent(KeyEventDispatcher.java:86)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at androidx.core.app.ComponentActivity.dispatchKeyEvent(ComponentActivity.kt:110)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at com.android.internal.policy.DecorView.dispatchKeyEvent(DecorView.java:392)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.processKeyEvent(ViewRootImpl.java:6945)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$ViewPostImeInputStage.onProcess(ViewRootImpl.java:6811)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6229)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.035  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.onDeliverToNext(ViewRootImpl.java:6286)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.forward(ViewRootImpl.java:6252)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.forward(ViewRootImpl.java:6417)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.apply(ViewRootImpl.java:6260)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$AsyncInputStage.apply(ViewRootImpl.java:6474)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$InputStage.deliver(ViewRootImpl.java:6233)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl.deliverInputEvent(ViewRootImpl.java:9211)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl.doProcessInputEvents(ViewRootImpl.java:9162)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl.enqueueInputEvent(ViewRootImpl.java:9131)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.ViewRootImpl$WindowInputEventReceiver.onInputEvent(ViewRootImpl.java:9337)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.view.InputEventReceiver.dispatchInputEvent(InputEventReceiver.java:267)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.os.MessageQueue.nativePollOnce(Native Method)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.os.MessageQueue.next(MessageQueue.java:335)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:162)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-27 21:27:17.040  7285  7285 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-27 21:27:17.210   612  7356 E C2SoftAvcDec: fetchGraphicBlock for Output failed with status 22
12-27 21:27:17.217   602  1133 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:27:17.217   602  1133 E IPCThreadState: attemptIncStrongHandle(2): Not supported
12-27 21:27:17.217   612  7356 E Codec2-types: ClientManager::postSend -- returned error: 3.
12-27 21:27:17.219   612  7356 E Codec2-types: Failed to send buffer with BufferPool. Error: 3.
12-27 21:27:17.219   612  7356 E Codec2-types: Invalid block data in C2ConstLinearBlock.
12-27 21:27:17.219   612  7356 E Codec2-types: Invalid C2BufferData::linearBlocks. (Destination index = 0.)
12-27 21:27:17.219   612  7356 E Codec2-types: Invalid C2Buffer::data.
12-27 21:27:17.219   612  7356 E Codec2-types: Invalid C2FrameData::buffers[0].
12-27 21:27:17.219   612  7356 E Codec2-types: Invalid C2Work::input.
12-27 21:27:17.219   612  7356 E Codec2-Component@1.2: Component::Listener::onWorkDone_nb -- received corrupted work items.
12-27 21:27:17.222   602   653 E mediaserver: unlinkToDeath: removed reference to death recipient but unlink failed: DEAD_OBJECT
12-27 21:27:17.222   602   653 E IPCThreadState: attemptIncStrongHandle(4): Not supported
12-27 21:27:17.303 30712  7266 E ActivityThread: Failed to find provider info for com.google.android.apps.youtube.tvunplugged.client.provider
12-27 21:27:17.373   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-27 21:27:17.374   413   481 E MesonHwc: wait for hw vsync error:-1
12-27 21:27:17.488   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:27:17.488   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-27 21:27:17.569 30712 30743 E OpenGLRenderer: Unable to match the desired swap behavior.
12-27 21:27:17.867   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:27:17.868   459   459 E BpTransactionCompletedListener: Failed to transact (-32)
12-27 21:27:21.836  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21365 microseconds, longer than interval 20000 microseconds
12-27 21:27:21.847  1217  1362 E bt_btif : packages/modules/Bluetooth/system/main/bte_logmsg.cc:105 LogMsg: bta_av_str_stopped: peer xx:xx:xx:xx:fa:60 bta_handle:0x41 audio_open_cnt:1, p_data 0xdc106010 start:1
12-27 21:27:21.856  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:27:21.856  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:27:21.857  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21595 microseconds, longer than interval 20000 microseconds
12-27 21:27:21.864  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:182 btu_hcif_log_event_metrics: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:27:21.864  1217  1362 E bt_btu_hcif: packages/modules/Bluetooth/system/stack/btu/btu_hcif.cc:407 btu_hcif_process_event: Unexpectedly received event_code:0x39 that should not be handled here
12-27 21:27:21.879  1217  1509 E bt_stack: [ERROR:repeating_timer.cc(172)] RunTask: Periodic task execution took 21586 microseconds, longer than interval 20000 microseconds
12-27 21:27:26.873  1217  1362 E bluetooth: packages/modules/Bluetooth/system/bta/dm/bta_dm_pm.cc:1087 bta_dm_pm_btm_status: Received unknown power mode status event:5

