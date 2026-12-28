$ logcat -d | grep -E "StreamNextPlayer|ExoPlayer|PlaybackException|MesonHwc|DMABUF|ready-group" | tail -80
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal: Playback error
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 4 more
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 3 more
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal: Disable failed.
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   java.lang.IllegalStateException: flush() is valid only at Executing states; currently at Released state
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_flush(Native Method)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.flush(MediaCodec.java:2504)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecAdapter.flush(AsynchronousMediaCodecAdapter.java:265)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushCodec(MediaCodecRenderer.java:965)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushOrReleaseCodec(MediaCodecRenderer.java:958)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.onDisabled(MediaCodecRenderer.java:782)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.onDisabled(MediaCodecVideoRenderer.java:890)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.BaseRenderer.disable(BaseRenderer.java:244)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.disableRenderer(ExoPlayerImplInternal.java:1859)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.resetInternal(ExoPlayerImplInternal.java:1577)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.stopInternal(ExoPlayerImplInternal.java:1536)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:687)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Error (ERROR_CODE_DECODING_FAILED): MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 4 more
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 3 more
12-28 18:07:05.526   715   750 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:07:05.848   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-28 18:07:05.848   413   481 E MesonHwc: wait for hw vsync error:-1
12-28 18:07:05.947   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:06.506 17091 17091 I ExoPlayerImpl: Release 6873582 [AndroidXMedia3/1.5.1] [sabrina, Chromecast, Google, 34] [media3.common, media3.ui, media3.exoplayer, media3.decoder, media3.datasource.okhttp, media3.datasource, media3.extractor, media3.decoder.ffmpeg]
12-28 18:07:06.509 17091 17091 W ExoPlayerImplInternal: Ignoring messages sent after release.
12-28 18:07:12.325   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists

$ logcat -d | grep -E "StreamNextPlayer|ExoPlayer|PlaybackException|MesonHwc|DMABUF|ready-group" | tail -80
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal: Playback error
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 4 more
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 3 more
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal: Disable failed.
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   java.lang.IllegalStateException: flush() is valid only at Executing states; currently at Released state
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_flush(Native Method)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.flush(MediaCodec.java:2504)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecAdapter.flush(AsynchronousMediaCodecAdapter.java:265)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushCodec(MediaCodecRenderer.java:965)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushOrReleaseCodec(MediaCodecRenderer.java:958)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.onDisabled(MediaCodecRenderer.java:782)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.onDisabled(MediaCodecVideoRenderer.java:890)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.BaseRenderer.disable(BaseRenderer.java:244)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.disableRenderer(ExoPlayerImplInternal.java:1859)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.resetInternal(ExoPlayerImplInternal.java:1577)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.stopInternal(ExoPlayerImplInternal.java:1536)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:687)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Error (ERROR_CODE_DECODING_FAILED): MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 4 more
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 3 more
12-28 18:07:05.526   715   750 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:07:05.848   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-28 18:07:05.848   413   481 E MesonHwc: wait for hw vsync error:-1
12-28 18:07:05.947   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:06.506 17091 17091 I ExoPlayerImpl: Release 6873582 [AndroidXMedia3/1.5.1] [sabrina, Chromecast, Google, 34] [media3.common, media3.ui, media3.exoplayer, media3.decoder, media3.datasource.okhttp, media3.datasource, media3.extractor, media3.decoder.ffmpeg]
12-28 18:07:06.509 17091 17091 W ExoPlayerImplInternal: Ignoring messages sent after release.
12-28 18:07:12.325   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists

$ logcat -d | grep -E "StreamNextPlayer|ExoPlayer|PlaybackException|MesonHwc|DMABUF|ready-group" | tail -80
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:01.075   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal: Playback error
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 4 more
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       ... 3 more
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal: Disable failed.
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   java.lang.IllegalStateException: flush() is valid only at Executing states; currently at Released state
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:   
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_flush(Native Method)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.flush(MediaCodec.java:2504)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecAdapter.flush(AsynchronousMediaCodecAdapter.java:265)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushCodec(MediaCodecRenderer.java:965)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushOrReleaseCodec(MediaCodecRenderer.java:958)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.onDisabled(MediaCodecRenderer.java:782)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.onDisabled(MediaCodecVideoRenderer.java:890)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.BaseRenderer.disable(BaseRenderer.java:244)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.disableRenderer(ExoPlayerImplInternal.java:1859)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.resetInternal(ExoPlayerImplInternal.java:1577)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.stopInternal(ExoPlayerImplInternal.java:1536)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:687)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Error (ERROR_CODE_DECODING_FAILED): MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:641)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:102)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.doSomeWork(ExoPlayerImplInternal.java:1138)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.ExoPlayerImplInternal.handleMessage(ExoPlayerImplInternal.java:562)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 4 more
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: Caused by: java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.489 17091 17091 E StreamNextPlayer: 	... 3 more
12-28 18:07:05.526   715   750 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:07:05.848   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-28 18:07:05.848   413   481 E MesonHwc: wait for hw vsync error:-1
12-28 18:07:05.947   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:05.964   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:07:06.506 17091 17091 I ExoPlayerImpl: Release 6873582 [AndroidXMedia3/1.5.1] [sabrina, Chromecast, Google, 34] [media3.common, media3.ui, media3.exoplayer, media3.decoder, media3.datasource.okhttp, media3.datasource, media3.extractor, media3.decoder.ffmpeg]
12-28 18:07:06.509 17091 17091 W ExoPlayerImplInternal: Ignoring messages sent after release.
12-28 18:07:12.325   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists

