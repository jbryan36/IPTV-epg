$ logcat -d | grep -E "StreamNextPlayer|ExoPlayer|PlaybackException|MesonHwc|DMABUF|ready-group" | tail -80
12-28 16:29:20.549   715  1809 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:29:26.182   715   750 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:34:33.241   715  2911 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:35:06.968   715   922 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:35:16.282   715  1046 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:35:22.102   715  1046 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:36:03.309   715  1046 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:36:52.409   715  2559 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:48:43.669   715   963 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:48:47.152   715   962 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:48:51.015   715  1098 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:48:52.267   715   962 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:49:00.819   715   962 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:49:36.952   715  1961 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:51:12.216   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 16:52:08.477   715  1046 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:07:09.260   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:43:16.251   715  2847 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:43:27.287   715  1717 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:57:07.291   715   962 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:57:07.803   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-28 17:57:07.803   413   481 E MesonHwc: wait for hw vsync error:-1
12-28 17:57:07.900   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 17:57:07.921   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 17:57:07.921   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 17:57:08.463   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:08.463   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:08.463   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:08.534  3188  3188 I ExoPlayerImpl: Release 77c535 [AndroidXMedia3/1.5.1] [sabrina, Chromecast, Google, 34] [media3.common, media3.ui, media3.exoplayer, media3.decoder, media3.datasource.okhttp, media3.datasource, media3.extractor, media3.decoder.ffmpeg]
12-28 17:57:08.673  3188  3188 W ExoPlayerImplInternal: Ignoring messages sent after release.
12-28 17:57:43.941   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:43.941   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:43.941   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:44.441   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:44.441   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:44.441   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:49.758   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:49.758   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:49.758   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:50.348   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:50.348   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:50.348   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:50.349   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:57:50.349   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:57:50.350   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:59:12.027   715  3585 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 17:59:19.021   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 17:59:19.036   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 17:59:19.036   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 17:59:54.839   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 17:59:54.839   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:59:54.839   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 17:59:55.483   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 17:59:55.499   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 17:59:55.500   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:00:03.225   715  1882 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:00:03.546   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:00:03.546   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:03.546   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:05.058   715  2913 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:00:14.289   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:00:14.290   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:14.290   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:14.293   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:00:14.293   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:14.293   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:20.102   715  1030 E Transition: Trying to add a ready-group twice: Display{#0 state=ON size=1920x1080 ROTATION_0}
12-28 18:00:20.867 17091 17091 I ExoPlayerImpl: Init f680b7f [AndroidXMedia3/1.5.1] [sabrina, Chromecast, Google, 34]
12-28 18:00:21.617   412   412 E DMABUFHEAPS: Unable to allocate from DMA-BUF heap: heap-gfx: Out of memory
12-28 18:00:21.617   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:21.617   412   412 E DMABUFHEAPS: No ion heap of name heap-gfx exists
12-28 18:00:24.940   413   481 E MesonHwc: waitVBlank failed crtc[61]ret[-1]
12-28 18:00:24.940   413   481 E MesonHwc: wait for hw vsync error:-1
12-28 18:00:25.073   413   480 D MesonHwc: ERR: PLEASE FIX NON-IMPLEMENT FUN(update).
12-28 18:00:25.093   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:00:25.094   413   563 E MesonHwc:  open file [/sys/class/amhdmitx/amhdmitx0/aud_mute] error:No such file or directory
12-28 18:00:30.663 17091 17205 D C2Store : debug.c2.use_dmabufheaps set, forcing DMABUF Heaps
12-28 18:00:30.663 17091 17205 D C2Store : Using DMABUF Heaps
12-28 18:00:30.664 17091 17205 I DMABUFHEAPS: Using : Non-legacy ION heaps
12-28 18:00:30.677 17091 17205 I DMABUFHEAPS: Using DMA-BUF heap named: system

