$ logcat -d | grep -E "PlayerStutter|onDroppedVideoFrames|StreamNextPlayer|PlaybackException|MediaCodec|C2|c2\.|Decoder|ready-group|heap-gfx" | tail -80
12-28 18:07:05.357 17091  1840 E MediaCodec: Codec reported err 0xe/14 (Unknown error -14), actionCode 0, while in state 6/STARTED
12-28 18:07:05.357 17091  1840 D MediaCodec: flushMediametrics
12-28 18:07:05.363 17091  1840 E MediaCodec: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.366 17091  1840 E MediaCodec: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.369 17091  1840 E MediaCodec: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer: Video codec error
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:   java.lang.IllegalStateException: queueInputBuffer() is valid only at Executing states; currently at Released state
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:   
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.os.Handler.dispatchMessage(Handler.java:106)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.os.Looper.loopOnce(Looper.java:205)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.os.Looper.loop(Looper.java:294)
12-28 18:07:05.404 17091  1830 E MediaCodecVideoRenderer:       at android.os.HandlerThread.run(HandlerThread.java:67)
12-28 18:07:05.406 17091  1830 D MediaCodecInfo: NoSupport [codec.profileLevel, hvc1.2.4.L120.90, video/hevc] [c2.android.hevc.decoder, video/hevc] [sabrina, Chromecast, Google, 34]
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   androidx.media3.exoplayer.ExoPlaybackException: MediaCodecVideoRenderer error, index=0, format=Format(1, null, null, video/hevc, hvc1.2.4.L120.90, -1, und, [1920, 800, -1.0, null], [-1, -1]), format_supported=NO_EXCEEDS_CAPABILITIES
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:   Caused by: androidx.media3.exoplayer.video.MediaCodecVideoDecoderException: Decoder failed: c2.android.hevc.decoder
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.createDecoderException(MediaCodecVideoRenderer.java:2105)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.render(MediaCodecRenderer.java:899)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.render(MediaCodecVideoRenderer.java:1094)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_queueInputBuffer(Native Method)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.queueInputBuffer(MediaCodec.java:2831)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doQueueInputBuffer(AsynchronousMediaCodecBufferEnqueuer.java:220)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.doHandleMessage(AsynchronousMediaCodecBufferEnqueuer.java:189)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer.access$000(AsynchronousMediaCodecBufferEnqueuer.java:45)
12-28 18:07:05.430 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecBufferEnqueuer$1.handleMessage(AsynchronousMediaCodecBufferEnqueuer.java:91)
12-28 18:07:05.432 17091  1840 E MediaCodec: flush() is valid only at Executing states; currently at Released state
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.native_flush(Native Method)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at android.media.MediaCodec.flush(MediaCodec.java:2504)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.AsynchronousMediaCodecAdapter.flush(AsynchronousMediaCodecAdapter.java:265)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushCodec(MediaCodecRenderer.java:965)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.flushOrReleaseCodec(MediaCodecRenderer.java:958)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.mediacodec.MediaCodecRenderer.onDisabled(MediaCodecRenderer.java:782)
12-28 18:07:05.443 17091  1830 E ExoPlayerImplInternal:       at androidx.media3.exoplayer.video.MediaCodecVideoRenderer.onDisabled(MediaCodecVideoRenderer.java:890)
12-28 18:07:05.447 17091  1840 D CCodecBufferChannel: [c2.android.hevc.decoder#768] MediaCodec discarded an unknown buffer
12-28 18:07:05.447 17091  1840 D CCodecBufferChannel: [c2.android.hevc.decoder#768] MediaCodec discarded an unknown buffer
12-28 18:07:05.447 17091  1840 D CCodecBufferChannel: [c2.android.hevc.decoder#768] MediaCodec discarded an unknown buffer
12-28 18:07:05.450   612  1143 D C2BqBuffer: configuring null producer: igbp_information(0)
12-28 18:07:05.454 17091  1840 D MediaCodec: flushMediametrics
12-28 18:07:05.455 17091  1840 D MediaCodec: flushMediametrics
12-28 18:07:05.455 17091  1840 W MediaCodec: no metrics handle found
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
12-28 18:07:11.474 17091  1873 V mpv     : [vd:v]     hevc_mediacodec (hevc) - H.265 Android MediaCodec decoder
12-28 18:07:11.563 17091  1873 V mpv     : [ffmpeg/video:error] hevc_mediacodec: MediaCodec 0x0 failed to start
12-28 18:07:11.823 17091  1873 V mpv     : [vd:v] Decoder format: 1920x800 yuv420p10 bt.709/bt.709/bt.1886/limited/auto CL=mpeg2/4/h264 crop=1920x800+0+0 A=none
12-28 18:07:12.325   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:07:12.325   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:07:12.325   412   412 W mali_gralloc: libdmabufheap allocation failed for heap-gfx heap, falling back to system heap
12-28 18:07:31.059 26511  1856 I NearbyDiscovery: (REDACTED) [trigger-id=PbftDA02FEC2, feature-id=Bano] FastPairBatteryNotification: Cannot processBatteryAdvertisement due to unsupported scalable seeker handler, batteryAdvertisement=%s
12-28 18:07:49.153 26511 16977 I NearbyDiscovery: (REDACTED) [trigger-id=PbftC270D5C5, feature-id=Bano] FastPairBatteryNotification: Cannot processBatteryAdvertisement due to unsupported scalable seeker handler, batteryAdvertisement=%s
12-28 18:09:32.841 26511  1856 I NearbyDiscovery: (REDACTED) [trigger-id=PbftBAC2E91B, feature-id=Bano] FastPairBatteryNotification: Cannot processBatteryAdvertisement due to unsupported scalable seeker handler, batteryAdvertisement=%s

