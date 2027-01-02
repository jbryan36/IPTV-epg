$ logcat -c && adb logcat -v time | grep -E "mpv|StreamNextPlayer|AndroidRuntime|libc|DEBUG|MediaCodec"
/system/bin/sh: adb: inaccessible or not found

$ logcat -c

$ logcat -v time | grep -E "mpv|StreamNextPlayer|AndroidRuntime|libc|DEBUG|MediaCodec"
01-02 18:34:34.285 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:34:43.519 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:34:47.414 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:34:53.064 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:34:57.648 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:35:04.128 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:35:13.077 W/libc    (  413): Access denied finding property "persist.sys.open.deepcolor"
01-02 18:35:13.077 W/libc    (  413): Access denied finding property "persist.sys.open.pixfmt"
01-02 18:35:13.519 V/mpv     (29053): [cplayer:v] mpv v0.41.0-174-g76a5eba99 Copyright © 2000-2026 mpv/MPlayer/mplayer2 projects
01-02 18:35:13.524 V/mpv     (29053): [cplayer:v]  built on Feb 13 2026 22:22:01
01-02 18:35:13.525 V/mpv     (29053): [cplayer:v] libplacebo version: v7.360.0 (v7.360.0)
01-02 18:35:13.525 V/mpv     (29053): [cplayer:v] FFmpeg version: N-122742-ga7522f3fef
01-02 18:35:13.526 V/mpv     (29053): [cplayer:v] FFmpeg library versions:
01-02 18:35:13.527 V/mpv     (29053): [cplayer:v]    libavcodec      62.23.103
01-02 18:35:13.528 V/mpv     (29053): [cplayer:v]    libavdevice     62.2.100
01-02 18:35:13.529 V/mpv     (29053): [cplayer:v]    libavfilter     11.12.100
01-02 18:35:13.530 V/mpv     (29053): [cplayer:v]    libavformat     62.9.101
01-02 18:35:13.530 V/mpv     (29053): [cplayer:v]    libavutil       60.25.100
01-02 18:35:13.531 V/mpv     (29053): [cplayer:v]    libswresample   6.2.100
01-02 18:35:13.558 V/mpv     (29053): [cplayer:v]    libswscale      9.3.100
01-02 18:35:13.559 V/mpv     (29053): [cplayer:v] Configuration: -Diconv=disabled -Dlua=enabled -Dlibmpv=true -Dcplayer=false -Dmanpage-build=disabled -Ddefault_library=shared --cross-file=/home/runner/work/mpv-android/mpv-android/buildscripts/prefix/armv7l/crossfile.txt
01-02 18:35:13.559 V/mpv     (29053): [cplayer:v] List of enabled features: aaudio android android-media-ndk audiotrack build-date cplugins dvbin egl-android ffmpeg gl glibc-thread-name gpl libass libavdevice libdl libplacebo linux-fstatfs lua memrchr opensles posix ppoll pthread-condattr-setclock vector vt.h zlib
01-02 18:35:13.560 V/mpv     (29053): [clipboard:v] Initialized vo clipboard backend.
01-02 18:35:13.562 V/mpv     (29053): [cplayer:v] Waiting for scripts...
01-02 18:35:13.589 V/mpv     (29053): mpv_get_property(time-pos) format 5 was unavailable
01-02 18:35:13.591 V/mpv     (29053): [cplayer:v] Done loading scripts.
01-02 18:35:13.592 V/mpv     (29053): event: idle
01-02 18:35:13.764 W/mpv     (29053): attaching surface
01-02 18:35:13.768 V/mpv     (29053): [vo/gpu/opengl:v] Initializing GPU context 'android'
01-02 18:35:13.774 V/mpv     (29053): [vo/gpu/opengl:v] EGL_VERSION=1.5 Android META-EGL
01-02 18:35:13.775 V/mpv     (29053): [vo/gpu/opengl:v] EGL_VENDOR=Android
01-02 18:35:13.776 V/mpv     (29053): [vo/gpu/opengl:v] EGL_CLIENT_APIS=OpenGL_ES
01-02 18:35:13.777 V/mpv     (29053): [vo/gpu/opengl:v] Trying to create GLES 2.x + context.
01-02 18:35:13.814 V/mpv     (29053): [vo/gpu/opengl:v] GL_VERSION='OpenGL ES 3.2 v1.r47p0-01eac0.d11afc3fbb435b14fc71a93974557794'
01-02 18:35:13.815 V/mpv     (29053): [vo/gpu/opengl:v] Detected GLES 3.2.
01-02 18:35:13.815 V/mpv     (29053): [vo/gpu/opengl:v] GL_VENDOR='ARM'
01-02 18:35:13.816 V/mpv     (29053): [vo/gpu/opengl:v] GL_RENDERER='Mali-G31'
01-02 18:35:13.817 V/mpv     (29053): [vo/gpu/opengl:v] GL_SHADING_LANGUAGE_VERSION='OpenGL ES GLSL ES 3.20'
01-02 18:35:13.823 V/mpv     (29053): [vo/gpu/opengl:v] Loaded extension GL_EXT_disjoint_timer_query.
01-02 18:35:13.823 V/mpv     (29053): [vo/gpu/opengl:v] Loaded extension GL_EXT_buffer_storage.
01-02 18:35:13.824 V/mpv     (29053): [vo/gpu/opengl:v] 16 bit UNORM textures not available.
01-02 18:35:13.825 V/mpv     (29053): [vo/gpu:v] Testing FBO format rgba16f
01-02 18:35:13.826 V/mpv     (29053): [vo/gpu:v] Using FBO format rgba16f.
01-02 18:35:13.827 V/mpv     (29053): [vo/gpu:v] Disabling HDR peak computation (one or more of the following is not supported: compute shaders=0, SSBO=1).
01-02 18:35:13.828 V/mpv     (29053): [vo/gpu:v] reconfig to 960x540 rgba rgb/bt.709/srgb/full/display CL=mpeg1/jpeg
01-02 18:35:13.829 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:13.833 V/mpv     (29053): event: video-reconfig
01-02 18:35:13.834 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:13.835 V/mpv     (29053): [vo/gpu:v] Video source: 960x540 (1:1)
01-02 18:35:13.836 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-02 18:35:13.836 V/mpv     (29053): [vo/gpu:v] Video scale: 2.000000/2.000000
01-02 18:35:13.837 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-02 18:35:13.838 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-02 18:35:13.838 V/mpv     (29053): [vo/gpu:v] Reported display depth: 8
01-02 18:35:13.839 V/mpv     (29053): [vo/gpu:v] Texture for plane 0: 960x540
01-02 18:35:13.840 V/mpv     (29053): [vo/gpu:v] Testing FBO format rgba16f
01-02 18:35:13.841 V/mpv     (29053): [vo/gpu:v] Using FBO format rgba16f.
01-02 18:35:13.891 V/mpv     (29053): [osd/libass:v] libass API version: 0x1704000
01-02 18:35:13.892 V/mpv     (29053): [osd/libass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
01-02 18:35:13.928 V/mpv     (29053): [osd/libass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
01-02 18:35:13.929 V/mpv     (29053): [osd/libass:v] Setting up fonts...
01-02 18:35:13.933 V/mpv     (29053): [osd/libass:info] can't find selected font provider
01-02 18:35:13.934 V/mpv     (29053): [osd/libass:v] Done.
01-02 18:35:13.941 V/mpv     (29053): event: start-file
01-02 18:35:13.942 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:13.943 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:13.944 V/mpv     (29053): [vo/gpu:v] Video source: 960x540 (1:1)
01-02 18:35:13.945 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-02 18:35:13.946 V/mpv     (29053): [vo/gpu:v] Video scale: 2.000000/2.000000
01-02 18:35:13.947 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-02 18:35:13.947 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-02 18:35:13.948 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:13.948 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:13.950 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:13.951 V/mpv     (29053): [vo/gpu:v] Video source: 960x540 (1:1)
01-02 18:35:13.951 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-02 18:35:13.954 V/mpv     (29053): [vo/gpu:v] Video scale: 2.000000/2.000000
01-02 18:35:13.954 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-02 18:35:13.955 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-02 18:35:13.956 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:13.956 V/mpv     (29053): [cplayer:v] Set property: android-surface-size="1920x1080" -> 1
01-02 18:35:13.957 V/mpv     (29053): [cplayer:v] Running hook: auto_profiles/on_before_start_file
01-02 18:35:13.959 V/mpv     (29053): [cplayer:v] Failed sending hook command auto_profiles/on_before_start_file. Removing hook.
01-02 18:35:13.960 V/mpv     (29053): [cplayer:v] Running hook: auto_profiles/on_load
01-02 18:35:13.960 V/mpv     (29053): [cplayer:v] Failed sending hook command auto_profiles/on_load. Removing hook.
01-02 18:35:13.961 V/mpv     (29053): [cplayer:v] Running hook: ytdl_hook/on_load
01-02 18:35:13.962 V/mpv     (29053): [cplayer:v] Running hook: ytdl_hook/on_load
01-02 18:35:13.965 V/mpv     (29053): [ytdl_hook:v] playlist hook
01-02 18:35:13.966 V/mpv     (29053): [stream_callback:v] Opening https://node1.lat-add.com/media/ngmovfile_zu-EennagcRvRlhA/video.mkv?sig=4LID2VWSioCGey1M3cfm-HN_tDqOZloVd7ge3Sm1axA&exp=1798903885&uid=86d64e83e23d7038
01-02 18:35:13.974 V/mpv     (29053): [ffmpeg:v] Opening https://node1.lat-add.com/media/ngmovfile_zu-EennagcRvRlhA/video.mkv?sig=4LID2VWSioCGey1M3cfm-HN_tDqOZloVd7ge3Sm1axA&exp=1798903885&uid=86d64e83e23d7038
01-02 18:35:13.991 V/mpv     (29053): mpv_get_property(time-pos) format 5 was unavailable
01-02 18:35:13.991 V/mpv     (29053): mpv_get_property(duration) format 5 was unavailable
01-02 18:35:14.244 D/MediaCodec(29053): keep callback message for reclaim
01-02 18:35:14.270 I/MediaCodec(29053): [c2.android.avc.decoder] setting surface generation to 29750274
01-02 18:35:14.314 D/CCodecBufferChannel(29053): [c2.android.avc.decoder#556] MediaCodec discarded an unknown buffer
01-02 18:35:14.314 D/CCodecBufferChannel(29053): [c2.android.avc.decoder#556] MediaCodec discarded an unknown buffer
01-02 18:35:14.314 D/CCodecBufferChannel(29053): [c2.android.avc.decoder#556] MediaCodec discarded an unknown buffer
01-02 18:35:14.314 D/CCodecBufferChannel(29053): [c2.android.avc.decoder#556] MediaCodec discarded an unknown buffer
01-02 18:35:14.412 D/MediaCodec(29053): flushMediametrics
01-02 18:35:14.423 D/MediaCodec(29053): flushMediametrics
01-02 18:35:14.423 W/MediaCodec(29053): no metrics handle found
01-02 18:35:14.503 V/mpv     (29053): mpv_get_property(time-pos) format 5 was unavailable
01-02 18:35:14.504 V/mpv     (29053): mpv_get_property(duration) format 5 was unavailable
01-02 18:35:15.005 V/mpv     (29053): mpv_get_property(time-pos) format 5 was unavailable
01-02 18:35:15.006 V/mpv     (29053): mpv_get_property(duration) format 5 was unavailable
01-02 18:35:15.195 V/mpv     (29053): [ffmpeg:v] Mime-type: 'video/x-matroska'
01-02 18:35:15.196 V/mpv     (29053): [demux:v] Trying demuxers for level=normal.
01-02 18:35:15.214 V/mpv     (29053): [mkv:v] Default edition: 0
01-02 18:35:15.216 V/mpv     (29053): [mkv:v] New edition 0
01-02 18:35:15.217 V/mpv     (29053): [mkv:v] Default edition flag: 1
01-02 18:35:15.218 V/mpv     (29053): [mkv:v] Deferring reading cues.
01-02 18:35:15.219 V/mpv     (29053): [mkv:v] All headers are parsed!
01-02 18:35:15.508 V/mpv     (29053): mpv_get_property(time-pos) format 5 was unavailable
01-02 18:35:15.510 V/mpv     (29053): mpv_get_property(duration) format 5 was unavailable
01-02 18:35:15.758 V/mpv     (29053): [demux:v] Detected file format: Matroska
01-02 18:35:15.759 V/mpv     (29053): [cplayer:v] Opening done: https://node1.lat-add.com/media/ngmovfile_zu-EennagcRvRlhA/video.mkv?sig=4LID2VWSioCGey1M3cfm-HN_tDqOZloVd7ge3Sm1axA&exp=1798903885&uid=86d64e83e23d7038
01-02 18:35:15.762 V/mpv     (29053): [cplayer:v] Running hook: auto_profiles/on_preloaded
01-02 18:35:15.763 V/mpv     (29053): [cplayer:v] Failed sending hook command auto_profiles/on_preloaded. Removing hook.
01-02 18:35:15.764 V/mpv     (29053): [cplayer:v] Running hook: ytdl_hook/on_preloaded
01-02 18:35:15.765 V/mpv     (29053): [mkv:v] select track 0
01-02 18:35:15.766 V/mpv     (29053): [mkv:v] select track 1
01-02 18:35:15.767 V/mpv     (29053): [mkv:v] select track 4
01-02 18:35:15.768 V/mpv     (29053): [cplayer:info] ● Video  --vid=1               (h264 1920x1080 23.976 fps) [default]
01-02 18:35:15.769 V/mpv     (29053): [cplayer:info] ● Audio  --aid=1  --alang=spa  (ac3 6ch 48000 Hz) [default]
01-02 18:35:15.770 V/mpv     (29053): [cplayer:info] ○ Audio  --aid=2  --alang=jpn  (ac3 6ch 48000 Hz)
01-02 18:35:15.771 V/mpv     (29053): [cplayer:info] ○ Subs   --sid=1  --slang=spa  (subrip)
01-02 18:35:15.772 V/mpv     (29053): [cplayer:info] ● Subs   --sid=2  --slang=spa  'Forzados' (subrip) [default forced]
01-02 18:35:15.773 V/mpv     (29053): [vd:v] Container reported FPS: 23.976024
01-02 18:35:15.781 V/mpv     (29053): [vd:v] Codec list:
01-02 18:35:15.784 V/mpv     (29053): [vd:v]     h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
01-02 18:35:15.785 V/mpv     (29053): [vd:v]     h264_v4l2m2m (h264) - V4L2 mem2mem H.264 decoder wrapper
01-02 18:35:15.786 V/mpv     (29053): [vd:v]     h264_mediacodec (h264) - H.264 Android MediaCodec decoder
01-02 18:35:15.787 V/mpv     (29053): [vd:v] Opening decoder h264
01-02 18:35:15.826 V/mpv     (29053): [vd:v] Looking at hwdec h264_mediacodec-mediacodec...
01-02 18:35:15.828 V/mpv     (29053): [vo/gpu:v] Loading hwdec drivers for format: 'mediacodec'
01-02 18:35:15.829 V/mpv     (29053): [vo/gpu:v] Loading hwdec driver 'aimagereader'
01-02 18:35:15.942 V/mpv     (29053): [vd:v] Trying hardware decoding via h264_mediacodec-mediacodec.
01-02 18:35:15.943 V/mpv     (29053): [vd:v] Using underlying hw-decoder 'h264_mediacodec'
01-02 18:35:15.944 V/mpv     (29053): [vd:v] Requesting 4 threads for decoding.
01-02 18:35:15.980 V/mpv     (29053): [vd:v] Pixel formats supported by decoder: mediacodec
01-02 18:35:15.981 V/mpv     (29053): [vd:v] Codec profile: High (0x64)
01-02 18:35:15.982 V/mpv     (29053): [vd:v] Requesting pixfmt 'mediacodec' from decoder.
01-02 18:35:15.983 V/mpv     (29053): [ffmpeg/video:v] h264_mediacodec: Using surface 0xed167f70
01-02 18:35:15.984 V/mpv     (29053): [ffmpeg/video:error] h264_mediacodec: MediaCodec 0x0 failed to start
01-02 18:35:15.985 V/mpv     (29053): [vd:error] Could not open codec.
01-02 18:35:15.986 V/mpv     (29053): [vd:v] Attempting next decoding method after failure of h264_mediacodec-mediacodec.
01-02 18:35:15.988 V/mpv     (29053): [vd:v] Looking at hwdec h264_mediacodec-mediacodec-copy...
01-02 18:35:15.989 V/mpv     (29053): [vd:v] Trying hardware decoding via h264_mediacodec-mediacodec-copy.
01-02 18:35:15.990 V/mpv     (29053): [vd:v] Using underlying hw-decoder 'h264_mediacodec'
01-02 18:35:15.991 V/mpv     (29053): [vd:v] Requesting 4 threads for decoding.
01-02 18:35:15.992 V/mpv     (29053): [vd:v] Pixel formats supported by decoder: mediacodec
01-02 18:35:15.994 V/mpv     (29053): [vd:v] Codec profile: High (0x64)
01-02 18:35:15.994 V/mpv     (29053): [vd:v] Requesting pixfmt 'mediacodec' from decoder.
01-02 18:35:15.995 V/mpv     (29053): [ffmpeg/video:error] h264_mediacodec: Both surface and native_window are NULL
01-02 18:35:15.996 V/mpv     (29053): [ffmpeg/video:v] h264_mediacodec: Using surface 0x0
01-02 18:35:15.997 V/mpv     (29053): [ffmpeg/video:error] h264_mediacodec: MediaCodec 0x0 failed to start
01-02 18:35:15.999 V/mpv     (29053): [vd:error] Could not open codec.
01-02 18:35:16.000 V/mpv     (29053): [vd:v] Attempting next decoding method after failure of h264_mediacodec-mediacodec-copy.
01-02 18:35:16.001 V/mpv     (29053): [vd:v] Using software decoding.
01-02 18:35:16.002 V/mpv     (29053): [vd:v] Detected 4 logical cores.
01-02 18:35:16.003 V/mpv     (29053): [vd:v] Requesting 5 threads for decoding.
01-02 18:35:16.030 V/mpv     (29053): [vo/gpu:v] DR path suspected slow/uncached, disabling.
01-02 18:35:16.032 V/mpv     (29053): [vd:v] DR failed - disabling.
01-02 18:35:16.059 V/mpv     (29053): [vd:v] Selected decoder: h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
01-02 18:35:16.061 V/mpv     (29053): event: audio-reconfig
01-02 18:35:16.062 V/mpv     (29053): [vf:v] User filter list:
01-02 18:35:16.063 V/mpv     (29053): [vf:v]   (empty)
01-02 18:35:16.063 V/mpv     (29053): [ad:v] Codec list:
01-02 18:35:16.064 V/mpv     (29053): [ad:v]     ac3 - ATSC A/52A (AC-3)
01-02 18:35:16.065 V/mpv     (29053): [ad:v]     ac3_fixed (ac3) - ATSC A/52A (AC-3)
01-02 18:35:16.065 V/mpv     (29053): [ad:v] Opening decoder ac3
01-02 18:35:16.066 V/mpv     (29053): [ad:v] Requesting 1 threads for decoding.
01-02 18:35:16.080 V/mpv     (29053): [ad:v] Selected decoder: ac3 - ATSC A/52A (AC-3)
01-02 18:35:16.081 V/mpv     (29053): event: audio-reconfig
01-02 18:35:16.083 V/mpv     (29053): [af:v] User filter list:
01-02 18:35:16.084 V/mpv     (29053): [af:v]   (empty)
01-02 18:35:16.085 V/mpv     (29053): [sub/ass:v] Using subtitle decoder srt
01-02 18:35:16.086 V/mpv     (29053): [sub/ass:v] libass API version: 0x1704000
01-02 18:35:16.088 V/mpv     (29053): [sub/ass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
01-02 18:35:16.090 V/mpv     (29053): [sub/ass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
01-02 18:35:16.091 V/mpv     (29053): event: file-loaded
01-02 18:35:16.092 V/mpv     (29053): [sub/ass:v] Setting up fonts...
01-02 18:35:16.093 V/mpv     (29053): [sub/ass:info] can't find selected font provider
01-02 18:35:16.094 V/mpv     (29053): [sub/ass:v] Done.
01-02 18:35:16.095 V/mpv     (29053): [cplayer:v] Starting playback...
01-02 18:35:16.158 V/mpv     (29053): [vd:v] Using software decoding.
01-02 18:35:16.159 V/mpv     (29053): [vd:v] Decoder format: 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/auto CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.159 V/mpv     (29053): [vd:v] Using container aspect ratio.
01-02 18:35:16.163 V/mpv     (29053): [vf:v] [in] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.164 V/mpv     (29053): [vf:v] [userdeint] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.165 V/mpv     (29053): [vf:v] [userdeint] (disabled)
01-02 18:35:16.166 V/mpv     (29053): [vf:v] [autovflip] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.167 V/mpv     (29053): [vf:v] [autovflip] (disabled)
01-02 18:35:16.168 V/mpv     (29053): [vf:v] [autorotate] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.169 V/mpv     (29053): [vf:v] [autorotate] (disabled)
01-02 18:35:16.169 V/mpv     (29053): [vf:v] [convert] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.170 V/mpv     (29053): [vf:v] [convert] (disabled)
01-02 18:35:16.171 V/mpv     (29053): [vf:v] [out] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.172 V/mpv     (29053): [af:v] [in] 48000Hz 5.1(side) 6ch floatp
01-02 18:35:16.174 V/mpv     (29053): [af:v] [userspeed] 48000Hz 5.1(side) 6ch floatp
01-02 18:35:16.174 V/mpv     (29053): [af:v] [userspeed] (disabled)
01-02 18:35:16.175 V/mpv     (29053): [af:v] [convert] 48000Hz 5.1(side) 6ch floatp
01-02 18:35:16.177 V/mpv     (29053): [ao:v] Trying audio driver 'audiotrack'
01-02 18:35:16.178 V/mpv     (29053): [ao/audiotrack:v] requested format: 48000 Hz, 5.1(side) channels, floatp
01-02 18:35:16.189 V/mpv     (29053): [ao/audiotrack:v] AudioTrack.nativeOutputSampleRate = 48000
01-02 18:35:16.190 V/mpv     (29053): [ao/audiotrack:v] Channel layouts:
01-02 18:35:16.191 V/mpv     (29053): [ao/audiotrack:v]  - mono
01-02 18:35:16.191 V/mpv     (29053): [ao/audiotrack:v]  - stereo
01-02 18:35:16.192 V/mpv     (29053): [ao/audiotrack:v]  - 3.0
01-02 18:35:16.193 V/mpv     (29053): [ao/audiotrack:v]  - quad
01-02 18:35:16.194 V/mpv     (29053): [ao/audiotrack:v]  - 5.0
01-02 18:35:16.195 V/mpv     (29053): [ao/audiotrack:v]  - 5.1
01-02 18:35:16.196 V/mpv     (29053): [ao/audiotrack:v]  - 6.1(back)
01-02 18:35:16.197 V/mpv     (29053): [ao/audiotrack:v]  - 7.1
01-02 18:35:16.198 V/mpv     (29053): [ao/audiotrack:v] result: 5.1
01-02 18:35:16.199 V/mpv     (29053): [ao/audiotrack:v] Setting bufferSize = 172800 (driver=147600, min=86400, max=172800)
01-02 18:35:16.200 V/mpv     (29053): [ao/audiotrack:v] Using NIO ByteBuffer
01-02 18:35:16.201 V/mpv     (29053): [ao/audiotrack:v] Using API21 initializer
01-02 18:35:16.259 V/mpv     (29053): [ao/audiotrack:v] AudioTrack.getBufferSizeInFrames = 7200
01-02 18:35:16.261 V/mpv     (29053): event: audio-reconfig
01-02 18:35:16.262 V/mpv     (29053): event: video-reconfig
01-02 18:35:16.264 V/mpv     (29053): [ao/audiotrack:v] device buffer: 7200 samples.
01-02 18:35:16.265 V/mpv     (29053): [ao/audiotrack:v] using soft-buffer of 9600 samples.
01-02 18:35:16.266 V/mpv     (29053): [cplayer:info] AO: [audiotrack] 48000Hz 5.1 6ch float
01-02 18:35:16.267 V/mpv     (29053): event: video-reconfig
01-02 18:35:16.270 V/mpv     (29053): [cplayer:v] AO: Description: Android AudioTrack audio output
01-02 18:35:16.271 V/mpv     (29053): [autoconvert:v] inserting resampler
01-02 18:35:16.272 V/mpv     (29053): [swresample:v] format change, reinitializing resampler
01-02 18:35:16.273 V/mpv     (29053): [swresample:v] 48000Hz 5.1(side) floatp -> 48000Hz 5.1 float
01-02 18:35:16.273 V/mpv     (29053): [swresample:v] Remix: 5.1(side) -> 5.1
01-02 18:35:16.274 V/mpv     (29053): [swresample:v] Fudge: sl-sr -> bl-br
01-02 18:35:16.276 V/mpv     (29053): [af:v] [out] 48000Hz 5.1 6ch float
01-02 18:35:16.277 V/mpv     (29053): [cplayer:info] VO: [gpu] 1920x1080 yuv420p
01-02 18:35:16.278 V/mpv     (29053): [cplayer:v] VO: Description: Shader-based GPU Renderer
01-02 18:35:16.279 V/mpv     (29053): [vo/gpu:v] reconfig to 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:16.280 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:16.282 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:16.285 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:16.286 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (0, 0) 1920x1080
01-02 18:35:16.287 V/mpv     (29053): [vo/gpu:v] Video scale: 1.000000/1.000000
01-02 18:35:16.290 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-02 18:35:16.290 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-02 18:35:16.292 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:16.293 V/mpv     (29053): [vo/gpu:v] Texture for plane 0: 1920x1080
01-02 18:35:16.295 V/mpv     (29053): [vo/gpu:v] Texture for plane 1: 960x540
01-02 18:35:16.296 V/mpv     (29053): [vo/gpu:v] Texture for plane 2: 960x540
01-02 18:35:16.297 V/mpv     (29053): [vo/gpu:v] Testing FBO format rgba16f
01-02 18:35:16.299 V/mpv     (29053): [vo/gpu:v] Using FBO format rgba16f.
01-02 18:35:16.359 V/mpv     (29053): [vo/gpu:v] Dither to 10.
01-02 18:35:16.529 V/mpv     (29053): [cplayer:v] first video frame after restart shown
01-02 18:35:16.530 V/mpv     (29053): [mkv:v] queuing seek to 302.546000
01-02 18:35:16.542 V/mpv     (29053): event: seek
01-02 18:35:16.544 V/mpv     (29053): [cplayer:v] hr-seek, skipping to 302.546000
01-02 18:35:16.548 V/mpv     (29053): [mkv:v] execute seek (to 302.546000 flags 32)
01-02 18:35:16.551 V/mpv     (29053): [mkv:v] Seeking to 3769320042 to read header element 0x1c53bb6b.
01-02 18:35:16.552 V/mpv     (29053): [ffmpeg:v] stream level seek from 536360 to 3769320042
01-02 18:35:17.703 V/mpv     (29053): [mkv:v] Parsing cues...
01-02 18:35:18.149 V/mpv     (29053): [ffmpeg:v] stream level seek from 3769371347 to 130887818
01-02 18:35:19.486 V/mpv     (29053): [mkv:v] seek done
01-02 18:35:21.072 V/mpv     (29053): [vd:v] Decoder format: 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/auto CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-02 18:35:21.073 V/mpv     (29053): [vd:v] Using container aspect ratio.
01-02 18:35:22.512 V/mpv     (29053): [cplayer:v] first video frame after restart shown
01-02 18:35:22.664 V/mpv     (29053): [cplayer:v] audio ready
01-02 18:35:22.665 V/mpv     (29053): [cplayer:v] starting audio playback
01-02 18:35:22.680 V/mpv     (29053): event: playback-restart
01-02 18:35:22.682 V/mpv     (29053): [cplayer:v] playback restart complete @ 302.557000, audio=playing, video=playing
01-02 18:35:22.687 V/mpv     (29053): [cplayer:warn] Audio device underrun detected.
01-02 18:35:22.704 V/mpv     (29053): [cplayer:v] restarting audio after underrun
01-02 18:35:27.863 V/mpv     (29053): [cplayer:v] Set property: video-zoom=-0.02 -> 1
01-02 18:35:27.874 V/mpv     (29053): [cplayer:v] Set property: video-align-x=-0.0 -> 1
01-02 18:35:27.875 V/mpv     (29053): [cplayer:v] Set property: video-align-y=0.0 -> 1
01-02 18:35:27.878 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:27.879 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:27.880 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:27.881 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-02 18:35:27.882 V/mpv     (29053): [vo/gpu:v] Video scale: 0.985938/0.986111
01-02 18:35:27.882 V/mpv     (29053): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-02 18:35:27.883 V/mpv     (29053): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-02 18:35:27.885 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:27.945 V/mpv     (29053): mpv_get_property(track-list/0/title) format 1 was unavailable
01-02 18:35:27.945 V/mpv     (29053): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-02 18:35:27.960 V/mpv     (29053): mpv_get_property(track-list/1/title) format 1 was unavailable
01-02 18:35:27.968 V/mpv     (29053): mpv_get_property(track-list/2/title) format 1 was unavailable
01-02 18:35:27.985 V/mpv     (29053): mpv_get_property(track-list/3/title) format 1 was unavailable
01-02 18:35:27.993 V/mpv     (29053): mpv_get_property(track-list/0/title) format 1 was unavailable
01-02 18:35:27.993 V/mpv     (29053): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-02 18:35:27.996 V/mpv     (29053): mpv_get_property(track-list/1/title) format 1 was unavailable
01-02 18:35:27.999 V/mpv     (29053): mpv_get_property(track-list/2/title) format 1 was unavailable
01-02 18:35:28.003 V/mpv     (29053): mpv_get_property(track-list/3/title) format 1 was unavailable
01-02 18:35:28.614 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:28.615 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:28.616 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:28.617 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-02 18:35:28.618 V/mpv     (29053): [vo/gpu:v] Video scale: 0.985938/0.986111
01-02 18:35:28.619 V/mpv     (29053): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-02 18:35:28.621 V/mpv     (29053): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-02 18:35:28.621 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:28.622 V/mpv     (29053): [vo/gpu:v] Resize: 1128x664
01-02 18:35:28.623 V/mpv     (29053): [vo/gpu:v] Window size: 1128x664 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:28.624 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:28.625 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (8, 19) 1112x625
01-02 18:35:28.626 V/mpv     (29053): [vo/gpu:v] Video scale: 0.579167/0.578704
01-02 18:35:28.627 V/mpv     (29053): [vo/gpu:v] OSD borders: l=8 t=19 r=8 b=20
01-02 18:35:28.627 V/mpv     (29053): [vo/gpu:v] Video borders: l=8 t=19 r=8 b=20
01-02 18:35:28.628 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:28.629 V/mpv     (29053): [cplayer:v] Set property: android-surface-size="1128x664" -> 1
01-02 18:35:30.564 V/mpv     (29053): [cplayer:v] Set property: video-zoom=0.0 -> 1
01-02 18:35:30.569 V/mpv     (29053): [cplayer:v] Set property: video-align-x=0.0 -> 1
01-02 18:35:30.571 V/mpv     (29053): [cplayer:v] Set property: video-align-y=0.0 -> 1
01-02 18:35:30.611 V/mpv     (29053): [vo/gpu:v] Resize: 1128x664
01-02 18:35:30.612 V/mpv     (29053): [vo/gpu:v] Window size: 1128x664 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:30.612 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:30.631 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (0, 15) 1128x634
01-02 18:35:30.632 V/mpv     (29053): [vo/gpu:v] Video scale: 0.587500/0.587037
01-02 18:35:30.634 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=15 r=0 b=15
01-02 18:35:30.635 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=15 r=0 b=15
01-02 18:35:30.635 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:30.636 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:30.638 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:30.639 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:30.644 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (0, 0) 1920x1080
01-02 18:35:30.645 V/mpv     (29053): [vo/gpu:v] Video scale: 1.000000/1.000000
01-02 18:35:30.645 V/mpv     (29053): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-02 18:35:30.646 V/mpv     (29053): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-02 18:35:30.647 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:30.650 V/mpv     (29053): [cplayer:v] Set property: android-surface-size="1920x1080" -> 1
01-02 18:35:32.046 V/mpv     (29053): [cplayer:v] Set property: video-zoom=-0.02 -> 1
01-02 18:35:32.049 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:32.050 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:32.052 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:32.052 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-02 18:35:32.055 V/mpv     (29053): [vo/gpu:v] Video scale: 0.985938/0.986111
01-02 18:35:32.056 V/mpv     (29053): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-02 18:35:32.056 V/mpv     (29053): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-02 18:35:32.057 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:32.065 V/mpv     (29053): [cplayer:v] Set property: video-align-x=-0.0 -> 1
01-02 18:35:32.101 V/mpv     (29053): [cplayer:v] Set property: video-align-y=0.0 -> 1
01-02 18:35:32.104 V/mpv     (29053): mpv_get_property(track-list/0/title) format 1 was unavailable
01-02 18:35:32.104 V/mpv     (29053): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-02 18:35:32.106 V/mpv     (29053): mpv_get_property(track-list/1/title) format 1 was unavailable
01-02 18:35:32.155 V/mpv     (29053): mpv_get_property(track-list/2/title) format 1 was unavailable
01-02 18:35:32.172 V/mpv     (29053): mpv_get_property(track-list/3/title) format 1 was unavailable
01-02 18:35:32.184 V/mpv     (29053): mpv_get_property(track-list/0/title) format 1 was unavailable
01-02 18:35:32.184 V/mpv     (29053): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-02 18:35:32.188 V/mpv     (29053): mpv_get_property(track-list/1/title) format 1 was unavailable
01-02 18:35:32.213 V/mpv     (29053): mpv_get_property(track-list/2/title) format 1 was unavailable
01-02 18:35:32.219 V/mpv     (29053): mpv_get_property(track-list/3/title) format 1 was unavailable
01-02 18:35:32.839 V/mpv     (29053): [vo/gpu:v] Resize: 1920x1080
01-02 18:35:32.841 V/mpv     (29053): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:32.842 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:32.843 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-02 18:35:32.843 V/mpv     (29053): [vo/gpu:v] Video scale: 0.985938/0.986111
01-02 18:35:32.844 V/mpv     (29053): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-02 18:35:32.845 V/mpv     (29053): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-02 18:35:32.849 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:32.850 V/mpv     (29053): [vo/gpu:v] Resize: 1128x664
01-02 18:35:32.853 V/mpv     (29053): [vo/gpu:v] Window size: 1128x664 (Borders: l=0 t=0 r=0 b=0)
01-02 18:35:32.854 V/mpv     (29053): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-02 18:35:32.855 V/mpv     (29053): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (8, 19) 1112x625
01-02 18:35:32.856 V/mpv     (29053): [vo/gpu:v] Video scale: 0.579167/0.578704
01-02 18:35:32.857 V/mpv     (29053): [vo/gpu:v] OSD borders: l=8 t=19 r=8 b=20
01-02 18:35:32.858 V/mpv     (29053): [vo/gpu:v] Video borders: l=8 t=19 r=8 b=20
01-02 18:35:32.859 V/mpv     (29053): [vo/gpu:v] Reported display depth: 10
01-02 18:35:32.861 V/mpv     (29053): [cplayer:v] Set property: android-surface-size="1128x664" -> 1
01-02 18:35:48.473 V/mpv     (29053): [cplayer:v] EOF code: 4  
01-02 18:35:48.635 W/mpv     (29053): detaching surface
01-02 18:35:48.635 E/mpv     (29053): libmpv is not initialized

