$ logcat -c

$ logcat -v time AndroidRuntime:E mpv:V libc:F DEBUG:F *:S
--------- beginning of main
01-01 13:09:53.884 V/mpv     (20103): [cplayer:v] mpv v0.41.0-174-g76a5eba99 Copyright © 2000-2026 mpv/MPlayer/mplayer2 projects
01-01 13:09:53.885 V/mpv     (20103): [cplayer:v]  built on Feb 13 2026 22:22:01
01-01 13:09:53.912 V/mpv     (20103): [cplayer:v] libplacebo version: v7.360.0 (v7.360.0)
01-01 13:09:53.913 V/mpv     (20103): [cplayer:v] FFmpeg version: N-122742-ga7522f3fef
01-01 13:09:53.914 V/mpv     (20103): [cplayer:v] FFmpeg library versions:
01-01 13:09:53.915 V/mpv     (20103): [cplayer:v]    libavcodec      62.23.103
01-01 13:09:53.916 V/mpv     (20103): [cplayer:v]    libavdevice     62.2.100
01-01 13:09:53.918 V/mpv     (20103): [cplayer:v]    libavfilter     11.12.100
01-01 13:09:53.927 V/mpv     (20103): event: idle
01-01 13:09:53.928 V/mpv     (20103): [cplayer:v]    libavformat     62.9.101
01-01 13:09:53.929 V/mpv     (20103): [cplayer:v]    libavutil       60.25.100
01-01 13:09:53.930 V/mpv     (20103): [cplayer:v]    libswresample   6.2.100
01-01 13:09:53.930 V/mpv     (20103): [cplayer:v]    libswscale      9.3.100
01-01 13:09:53.931 V/mpv     (20103): [cplayer:v] Configuration: -Diconv=disabled -Dlua=enabled -Dlibmpv=true -Dcplayer=false -Dmanpage-build=disabled -Ddefault_library=shared --cross-file=/home/runner/work/mpv-android/mpv-android/buildscripts/prefix/armv7l/crossfile.txt
01-01 13:09:53.932 V/mpv     (20103): [cplayer:v] List of enabled features: aaudio android android-media-ndk audiotrack build-date cplugins dvbin egl-android ffmpeg gl glibc-thread-name gpl libass libavdevice libdl libplacebo linux-fstatfs lua memrchr opensles posix ppoll pthread-condattr-setclock vector vt.h zlib
01-01 13:09:53.933 V/mpv     (20103): [clipboard:v] Initialized vo clipboard backend.
01-01 13:09:53.935 V/mpv     (20103): [cplayer:v] Waiting for scripts...
01-01 13:09:53.936 V/mpv     (20103): [cplayer:v] Done loading scripts.
01-01 13:09:53.983 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:53.983 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:54.094 W/mpv     (20103): attaching surface
01-01 13:09:54.100 V/mpv     (20103): [vo/gpu/opengl:v] Initializing GPU context 'android'
01-01 13:09:54.100 V/mpv     (20103): [vo/gpu/opengl:v] EGL_VERSION=1.5 Android META-EGL
01-01 13:09:54.101 V/mpv     (20103): [vo/gpu/opengl:v] EGL_VENDOR=Android
01-01 13:09:54.102 V/mpv     (20103): [vo/gpu/opengl:v] EGL_CLIENT_APIS=OpenGL_ES
01-01 13:09:54.104 V/mpv     (20103): [vo/gpu/opengl:v] Trying to create GLES 2.x + context.
01-01 13:09:54.105 V/mpv     (20103): [vo/gpu/opengl:v] GL_VERSION='OpenGL ES 3.2 v1.r47p0-01eac0.d11afc3fbb435b14fc71a93974557794'
01-01 13:09:54.106 V/mpv     (20103): [vo/gpu/opengl:v] Detected GLES 3.2.
01-01 13:09:54.107 V/mpv     (20103): [vo/gpu/opengl:v] GL_VENDOR='ARM'
01-01 13:09:54.108 V/mpv     (20103): [vo/gpu/opengl:v] GL_RENDERER='Mali-G31'
01-01 13:09:54.109 V/mpv     (20103): [vo/gpu/opengl:v] GL_SHADING_LANGUAGE_VERSION='OpenGL ES GLSL ES 3.20'
01-01 13:09:54.118 V/mpv     (20103): [vo/gpu/opengl:v] Loaded extension GL_EXT_disjoint_timer_query.
01-01 13:09:54.119 V/mpv     (20103): [vo/gpu/opengl:v] Loaded extension GL_EXT_buffer_storage.
01-01 13:09:54.123 V/mpv     (20103): [vo/gpu/opengl:v] 16 bit UNORM textures not available.
01-01 13:09:54.124 V/mpv     (20103): [vo/gpu:v] Testing FBO format rgba16f
01-01 13:09:54.125 V/mpv     (20103): [vo/gpu:v] Using FBO format rgba16f.
01-01 13:09:54.126 V/mpv     (20103): [vo/gpu:v] Disabling HDR peak computation (one or more of the following is not supported: compute shaders=0, SSBO=1).
01-01 13:09:54.129 V/mpv     (20103): [vo/gpu:v] reconfig to 960x540 rgba rgb/bt.709/srgb/full/display CL=mpeg1/jpeg
01-01 13:09:54.130 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:09:54.131 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:09:54.132 V/mpv     (20103): [vo/gpu:v] Video source: 960x540 (1:1)
01-01 13:09:54.134 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-01 13:09:54.135 V/mpv     (20103): [vo/gpu:v] Video scale: 2.000000/2.000000
01-01 13:09:54.136 V/mpv     (20103): event: video-reconfig
01-01 13:09:54.137 V/mpv     (20103): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-01 13:09:54.144 V/mpv     (20103): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-01 13:09:54.145 V/mpv     (20103): [vo/gpu:v] Reported display depth: 8
01-01 13:09:54.147 V/mpv     (20103): [vo/gpu:v] Texture for plane 0: 960x540
01-01 13:09:54.148 V/mpv     (20103): [vo/gpu:v] Testing FBO format rgba16f
01-01 13:09:54.149 V/mpv     (20103): [vo/gpu:v] Using FBO format rgba16f.
01-01 13:09:54.172 V/mpv     (20103): [osd/libass:v] libass API version: 0x1704000
01-01 13:09:54.174 V/mpv     (20103): [osd/libass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
01-01 13:09:54.175 V/mpv     (20103): [osd/libass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
01-01 13:09:54.176 V/mpv     (20103): [osd/libass:v] Setting up fonts...
01-01 13:09:54.182 V/mpv     (20103): event: start-file
01-01 13:09:54.184 V/mpv     (20103): [osd/libass:info] can't find selected font provider
01-01 13:09:54.185 V/mpv     (20103): [osd/libass:v] Done.
01-01 13:09:54.191 V/mpv     (20103): [cplayer:v] Running hook: auto_profiles/on_before_start_file
01-01 13:09:54.192 V/mpv     (20103): [cplayer:v] Failed sending hook command auto_profiles/on_before_start_file. Removing hook.
01-01 13:09:54.193 V/mpv     (20103): [cplayer:v] Running hook: auto_profiles/on_load
01-01 13:09:54.199 V/mpv     (20103): [cplayer:v] Failed sending hook command auto_profiles/on_load. Removing hook.
01-01 13:09:54.199 V/mpv     (20103): [cplayer:v] Running hook: ytdl_hook/on_load
01-01 13:09:54.205 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:09:54.206 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:09:54.207 V/mpv     (20103): [vo/gpu:v] Video source: 960x540 (1:1)
01-01 13:09:54.208 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-01 13:09:54.209 V/mpv     (20103): [vo/gpu:v] Video scale: 2.000000/2.000000
01-01 13:09:54.210 V/mpv     (20103): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-01 13:09:54.212 V/mpv     (20103): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-01 13:09:54.214 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:09:54.215 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:09:54.215 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:09:54.216 V/mpv     (20103): [vo/gpu:v] Video source: 960x540 (1:1)
01-01 13:09:54.217 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 960x540 -> (0, 0) 1920x1080
01-01 13:09:54.218 V/mpv     (20103): [vo/gpu:v] Video scale: 2.000000/2.000000
01-01 13:09:54.219 V/mpv     (20103): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-01 13:09:54.220 V/mpv     (20103): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-01 13:09:54.235 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:09:54.238 V/mpv     (20103): [cplayer:v] Set property: android-surface-size="1920x1080" -> 1
01-01 13:09:54.239 V/mpv     (20103): [cplayer:v] Running hook: ytdl_hook/on_load
01-01 13:09:54.242 V/mpv     (20103): [ytdl_hook:v] playlist hook
01-01 13:09:54.251 V/mpv     (20103): [stream_callback:v] Opening https://node1.lat-add.com/media/ngmovfile_Vrls4gEGq8sjYjxP/video.mkv?sig=DOqll52wfYqZuoV2q51FptlqQoASgvuPNgGucIoypZk&exp=1798798167&uid=86d64e83e23d7038
01-01 13:09:54.252 V/mpv     (20103): [ffmpeg:v] Opening https://node1.lat-add.com/media/ngmovfile_Vrls4gEGq8sjYjxP/video.mkv?sig=DOqll52wfYqZuoV2q51FptlqQoASgvuPNgGucIoypZk&exp=1798798167&uid=86d64e83e23d7038
01-01 13:09:54.617 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:54.618 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:55.119 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:55.119 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:55.370 V/mpv     (20103): [ffmpeg:v] Mime-type: 'video/x-matroska'
01-01 13:09:55.372 V/mpv     (20103): [demux:v] Trying demuxers for level=normal.
01-01 13:09:55.620 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:55.622 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:55.647 V/mpv     (20103): [mkv:v] New edition 0
01-01 13:09:55.649 V/mpv     (20103): [mkv:v] Default edition flag: 0
01-01 13:09:55.650 V/mpv     (20103): [mkv:v] Ordered chapter flag: 0
01-01 13:09:55.651 V/mpv     (20103): [mkv:v] Seeking to 4074270995 to read header element 0x1c53bb6b.
01-01 13:09:55.653 V/mpv     (20103): [ffmpeg:v] stream level seek from 24360 to 4074270995
01-01 13:09:56.123 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:56.123 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:56.625 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:56.627 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:56.798 V/mpv     (20103): [mkv:v] Parsing cues...
01-01 13:09:57.130 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:57.133 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:57.635 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:57.637 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:57.652 V/mpv     (20103): [mkv:v] Seeking to 4074405960 to read header element 0x1254c367.
01-01 13:09:57.654 V/mpv     (20103): [ffmpeg:v] stream level seek from 4074408674 to 22359
01-01 13:09:58.140 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:58.142 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:58.643 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:58.644 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:58.915 V/mpv     (20103): [mkv:v] All headers are parsed!
01-01 13:09:59.146 V/mpv     (20103): mpv_get_property(time-pos) format 5 was unavailable
01-01 13:09:59.148 V/mpv     (20103): mpv_get_property(duration) format 5 was unavailable
01-01 13:09:59.178 V/mpv     (20103): [demux:v] Detected file format: Matroska
01-01 13:09:59.179 V/mpv     (20103): [cplayer:v] Opening done: https://node1.lat-add.com/media/ngmovfile_Vrls4gEGq8sjYjxP/video.mkv?sig=DOqll52wfYqZuoV2q51FptlqQoASgvuPNgGucIoypZk&exp=1798798167&uid=86d64e83e23d7038
01-01 13:09:59.181 V/mpv     (20103): [cplayer:v] Running hook: auto_profiles/on_preloaded
01-01 13:09:59.182 V/mpv     (20103): [cplayer:v] Failed sending hook command auto_profiles/on_preloaded. Removing hook.
01-01 13:09:59.183 V/mpv     (20103): [cplayer:v] Running hook: ytdl_hook/on_preloaded
01-01 13:09:59.184 V/mpv     (20103): [mkv:v] select track 0
01-01 13:09:59.186 V/mpv     (20103): [mkv:v] select track 2
01-01 13:09:59.187 V/mpv     (20103): [mkv:v] select track 4
01-01 13:09:59.188 V/mpv     (20103): [cplayer:info] ● Video  --vid=1                  (h264 1920x1080 23.976 fps) [default]
01-01 13:09:59.188 V/mpv     (20103): [cplayer:info] ○ Audio  --aid=1  --alang=es-419  'Spanish (Latin America)' (aac 2ch 48000 Hz) [default]
01-01 13:09:59.190 V/mpv     (20103): [cplayer:info] ● Audio  --aid=2  --alang=en      'English' (aac 2ch 48000 Hz)
01-01 13:09:59.192 V/mpv     (20103): [cplayer:info] ○ Audio  --aid=3  --alang=ja      'Japanese' (aac 2ch 48000 Hz)
01-01 13:09:59.193 V/mpv     (20103): [cplayer:info] ● Subs   --sid=1  --slang=es-419  'Spanish (Latin America)' (ass) [default forced]
01-01 13:09:59.195 V/mpv     (20103): [cplayer:info] ○ Subs   --sid=2  --slang=es-419  'Spanish (Latin America)' (ass)
01-01 13:09:59.196 V/mpv     (20103): [cplayer:info] ○ Subs   --sid=3  --slang=en      'English' (ass) [forced]
01-01 13:09:59.197 V/mpv     (20103): [cplayer:info] ○ Subs   --sid=4  --slang=en      'English' (ass)
01-01 13:09:59.198 V/mpv     (20103): [vd:v] Container reported FPS: 23.976024
01-01 13:09:59.198 V/mpv     (20103): [vd:v] Codec list:
01-01 13:09:59.199 V/mpv     (20103): [vd:v]     h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
01-01 13:09:59.200 V/mpv     (20103): [vd:v]     h264_v4l2m2m (h264) - V4L2 mem2mem H.264 decoder wrapper
01-01 13:09:59.201 V/mpv     (20103): [vd:v]     h264_mediacodec (h264) - H.264 Android MediaCodec decoder
01-01 13:09:59.202 V/mpv     (20103): [vd:v] Opening decoder h264
01-01 13:09:59.202 V/mpv     (20103): [vd:v] Looking at hwdec h264_mediacodec-mediacodec-copy...
01-01 13:09:59.203 V/mpv     (20103): [vd:v] Trying hardware decoding via h264_mediacodec-mediacodec-copy.
01-01 13:09:59.204 V/mpv     (20103): [vd:v] Using underlying hw-decoder 'h264_mediacodec'
01-01 13:09:59.204 V/mpv     (20103): [vd:v] Requesting 4 threads for decoding.
01-01 13:09:59.206 V/mpv     (20103): [vd:v] Pixel formats supported by decoder: mediacodec
01-01 13:09:59.206 V/mpv     (20103): [vd:v] Codec profile: High (0x64)
01-01 13:09:59.207 V/mpv     (20103): [vd:v] Requesting pixfmt 'mediacodec' from decoder.
01-01 13:09:59.208 V/mpv     (20103): [ffmpeg/video:error] h264_mediacodec: Both surface and native_window are NULL
01-01 13:09:59.208 V/mpv     (20103): [ffmpeg/video:v] h264_mediacodec: Using surface 0x0
01-01 13:09:59.209 V/mpv     (20103): [ffmpeg/video:error] h264_mediacodec: MediaCodec 0x0 failed to start
01-01 13:09:59.210 V/mpv     (20103): [vd:error] Could not open codec.
01-01 13:09:59.210 V/mpv     (20103): [vd:v] Attempting next decoding method after failure of h264_mediacodec-mediacodec-copy.
01-01 13:09:59.211 V/mpv     (20103): [vd:v] Using software decoding.
01-01 13:09:59.212 V/mpv     (20103): [vd:v] Detected 4 logical cores.
01-01 13:09:59.212 V/mpv     (20103): [vd:v] Requesting 5 threads for decoding.
01-01 13:09:59.213 V/mpv     (20103): [vo/gpu:v] DR path suspected slow/uncached, disabling.
01-01 13:09:59.214 V/mpv     (20103): [vd:v] DR failed - disabling.
01-01 13:09:59.226 V/mpv     (20103): [vd:v] Selected decoder: h264 - H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10
01-01 13:09:59.227 V/mpv     (20103): event: audio-reconfig
01-01 13:09:59.228 V/mpv     (20103): [vf:v] User filter list:
01-01 13:09:59.229 V/mpv     (20103): [vf:v]   (empty)
01-01 13:09:59.230 V/mpv     (20103): [ad:v] Codec list:
01-01 13:09:59.231 V/mpv     (20103): [ad:v]     aac - AAC (Advanced Audio Coding)
01-01 13:09:59.231 V/mpv     (20103): [ad:v]     aac_fixed (aac) - AAC (Advanced Audio Coding)
01-01 13:09:59.232 V/mpv     (20103): [ad:v]     aac_mediacodec (aac) - AAC Android MediaCodec decoder
01-01 13:09:59.234 V/mpv     (20103): event: audio-reconfig
01-01 13:09:59.236 V/mpv     (20103): [ad:v] Opening decoder aac
01-01 13:09:59.237 V/mpv     (20103): [ad:v] Requesting 1 threads for decoding.
01-01 13:09:59.239 V/mpv     (20103): event: file-loaded
01-01 13:09:59.242 V/mpv     (20103): [ad:v] Selected decoder: aac - AAC (Advanced Audio Coding)
01-01 13:09:59.244 V/mpv     (20103): [af:v] User filter list:
01-01 13:09:59.246 V/mpv     (20103): [af:v]   (empty)
01-01 13:09:59.247 V/mpv     (20103): [sub/ass:v] libass API version: 0x1704000
01-01 13:09:59.248 V/mpv     (20103): [sub/ass:v] libass source: commit: 0.17.4-21-gfadc390583f24eb5cf98f16925fd3adee50bca88
01-01 13:09:59.248 V/mpv     (20103): [sub/ass:v] Shaper: FriBidi 1.0.16 (SIMPLE) HarfBuzz-ng 12.2.0 (COMPLEX)
01-01 13:09:59.249 V/mpv     (20103): [sub/ass:v] Setting up fonts...
01-01 13:09:59.250 V/mpv     (20103): [sub/ass:info] can't find selected font provider
01-01 13:09:59.253 V/mpv     (20103): [sub/ass:v] Done.
01-01 13:09:59.258 V/mpv     (20103): [cplayer:v] Starting playback...
01-01 13:09:59.259 V/mpv     (20103): [af:v] [in] 48000Hz stereo 2ch floatp
01-01 13:09:59.261 V/mpv     (20103): [af:v] [userspeed] 48000Hz stereo 2ch floatp
01-01 13:09:59.262 V/mpv     (20103): [af:v] [userspeed] (disabled)
01-01 13:09:59.263 V/mpv     (20103): [af:v] [convert] 48000Hz stereo 2ch floatp
01-01 13:09:59.264 V/mpv     (20103): [ao:v] Trying audio driver 'audiotrack'
01-01 13:09:59.267 V/mpv     (20103): [ao/audiotrack:v] requested format: 48000 Hz, stereo channels, floatp
01-01 13:09:59.269 V/mpv     (20103): [ao/audiotrack:v] AudioTrack.nativeOutputSampleRate = 48000
01-01 13:09:59.273 V/mpv     (20103): [ao/audiotrack:v] Channel layouts:
01-01 13:09:59.274 V/mpv     (20103): [ao/audiotrack:v]  - mono
01-01 13:09:59.276 V/mpv     (20103): [ao/audiotrack:v]  - stereo
01-01 13:09:59.276 V/mpv     (20103): [ao/audiotrack:v]  - 3.0
01-01 13:09:59.277 V/mpv     (20103): [ao/audiotrack:v]  - quad
01-01 13:09:59.279 V/mpv     (20103): [ao/audiotrack:v]  - 5.0
01-01 13:09:59.279 V/mpv     (20103): [ao/audiotrack:v]  - 5.1
01-01 13:09:59.280 V/mpv     (20103): [ao/audiotrack:v]  - 6.1(back)
01-01 13:09:59.282 V/mpv     (20103): [ao/audiotrack:v]  - 7.1
01-01 13:09:59.283 V/mpv     (20103): [ao/audiotrack:v] result: stereo
01-01 13:09:59.283 V/mpv     (20103): [ao/audiotrack:v] Setting bufferSize = 57600 (driver=32800, min=28800, max=57600)
01-01 13:09:59.285 V/mpv     (20103): [ao/audiotrack:v] Using NIO ByteBuffer
01-01 13:09:59.289 V/mpv     (20103): [ao/audiotrack:v] Using API21 initializer
01-01 13:09:59.289 V/mpv     (20103): [ao/audiotrack:v] AudioTrack.getBufferSizeInFrames = 7200
01-01 13:09:59.291 V/mpv     (20103): event: audio-reconfig
01-01 13:09:59.292 V/mpv     (20103): [ao/audiotrack:v] device buffer: 7200 samples.
01-01 13:09:59.293 V/mpv     (20103): [ao/audiotrack:v] using soft-buffer of 9600 samples.
01-01 13:09:59.296 V/mpv     (20103): [cplayer:info] AO: [audiotrack] 48000Hz stereo 2ch float
01-01 13:09:59.297 V/mpv     (20103): [cplayer:v] AO: Description: Android AudioTrack audio output
01-01 13:09:59.298 V/mpv     (20103): [autoconvert:v] inserting resampler
01-01 13:09:59.299 V/mpv     (20103): [swresample:v] format change, reinitializing resampler
01-01 13:09:59.300 V/mpv     (20103): [swresample:v] 48000Hz stereo floatp -> 48000Hz stereo float
01-01 13:09:59.301 V/mpv     (20103): [af:v] [out] 48000Hz stereo 2ch float
01-01 13:09:59.329 V/mpv     (20103): [vd:v] Using software decoding.
01-01 13:09:59.330 V/mpv     (20103): event: video-reconfig
01-01 13:09:59.331 V/mpv     (20103): [vd:v] Decoder format: 1920x1080 [0:1] yuv420p bt.709/bt.709/bt.1886/limited/auto CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.332 V/mpv     (20103): [vd:v] Using container aspect ratio.
01-01 13:09:59.332 V/mpv     (20103): [vf:v] [in] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.333 V/mpv     (20103): [vf:v] [userdeint] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.334 V/mpv     (20103): [vf:v] [userdeint] (disabled)
01-01 13:09:59.334 V/mpv     (20103): [vf:v] [autovflip] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.335 V/mpv     (20103): [vf:v] [autovflip] (disabled)
01-01 13:09:59.336 V/mpv     (20103): [vf:v] [autorotate] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.337 V/mpv     (20103): [vf:v] [autorotate] (disabled)
01-01 13:09:59.337 V/mpv     (20103): [vf:v] [convert] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.338 V/mpv     (20103): [vf:v] [convert] (disabled)
01-01 13:09:59.339 V/mpv     (20103): [vf:v] [out] 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.536 V/mpv     (20103): [cplayer:info] VO: [gpu] 1920x1080 yuv420p
01-01 13:09:59.540 V/mpv     (20103): [cplayer:v] VO: Description: Shader-based GPU Renderer
01-01 13:09:59.542 V/mpv     (20103): [vo/gpu:v] reconfig to 1920x1080 yuv420p bt.709/bt.709/bt.1886/limited/display CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:09:59.542 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:09:59.543 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:09:59.544 V/mpv     (20103): event: video-reconfig
01-01 13:09:59.547 V/mpv     (20103): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-01 13:09:59.548 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (0, 0) 1920x1080
01-01 13:09:59.551 V/mpv     (20103): [vo/gpu:v] Video scale: 1.000000/1.000000
01-01 13:09:59.552 V/mpv     (20103): [vo/gpu:v] OSD borders: l=0 t=0 r=0 b=0
01-01 13:09:59.553 V/mpv     (20103): [vo/gpu:v] Video borders: l=0 t=0 r=0 b=0
01-01 13:09:59.554 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:09:59.555 V/mpv     (20103): [vo/gpu:v] Texture for plane 0: 1920x1080
01-01 13:09:59.556 V/mpv     (20103): [vo/gpu:v] Texture for plane 1: 960x540
01-01 13:09:59.558 V/mpv     (20103): [vo/gpu:v] Texture for plane 2: 960x540
01-01 13:09:59.558 V/mpv     (20103): [vo/gpu:v] Testing FBO format rgba16f
01-01 13:09:59.559 V/mpv     (20103): [vo/gpu:v] Using FBO format rgba16f.
01-01 13:09:59.615 V/mpv     (20103): [vo/gpu:v] Dither to 10.
01-01 13:09:59.766 V/mpv     (20103): [cplayer:v] first video frame after restart shown
01-01 13:09:59.768 V/mpv     (20103): [mkv:v] queuing seek to 156.927000
01-01 13:09:59.779 V/mpv     (20103): event: seek
01-01 13:09:59.782 V/mpv     (20103): [cplayer:v] hr-seek, skipping to 156.927000
01-01 13:09:59.791 V/mpv     (20103): [mkv:v] execute seek (to 156.927000 flags 32)
01-01 13:09:59.793 V/mpv     (20103): [ffmpeg:v] stream level seek from 173911 to 81223648
01-01 13:10:00.966 V/mpv     (20103): [mkv:v] seek done
01-01 13:10:02.767 V/mpv     (20103): [vd:v] Decoder format: 1920x1080 [0:1] yuv420p bt.709/bt.709/bt.1886/limited/auto CL=mpeg2/4/h264 crop=1920x1080+0+0 A=none
01-01 13:10:02.769 V/mpv     (20103): [vd:v] Using container aspect ratio.
01-01 13:10:03.051 V/mpv     (20103): [cplayer:v] first video frame after restart shown
01-01 13:10:03.066 V/mpv     (20103): [cplayer:v] audio ready
01-01 13:10:03.068 V/mpv     (20103): [cplayer:v] starting audio playback
01-01 13:10:03.084 V/mpv     (20103): event: playback-restart
01-01 13:10:03.085 V/mpv     (20103): [cplayer:v] playback restart complete @ 156.948000, audio=playing, video=playing
01-01 13:10:03.091 V/mpv     (20103): [cplayer:warn] Audio device underrun detected.
01-01 13:10:03.092 V/mpv     (20103): [cplayer:v] restarting audio after underrun
01-01 13:10:13.556 V/mpv     (20103): [cplayer:v] Set property: video-zoom=-0.02 -> 1
01-01 13:10:13.557 V/mpv     (20103): [cplayer:v] Set property: video-align-x=-0.0 -> 1
01-01 13:10:13.558 V/mpv     (20103): [cplayer:v] Set property: video-align-y=0.0 -> 1
01-01 13:10:13.564 V/mpv     (20103): mpv_get_property(track-list/0/title) format 1 was unavailable
01-01 13:10:13.566 V/mpv     (20103): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-01 13:10:13.574 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:10:13.576 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:10:13.577 V/mpv     (20103): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-01 13:10:13.578 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-01 13:10:13.581 V/mpv     (20103): [vo/gpu:v] Video scale: 0.985938/0.986111
01-01 13:10:13.582 V/mpv     (20103): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-01 13:10:13.583 V/mpv     (20103): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-01 13:10:13.584 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:10:13.621 V/mpv     (20103): mpv_get_property(track-list/0/title) format 1 was unavailable
01-01 13:10:13.622 V/mpv     (20103): mpv_get_property(track-list/0/lang) format 1 was unavailable
01-01 13:10:14.238 V/mpv     (20103): [vo/gpu:v] Resize: 1920x1080
01-01 13:10:14.239 V/mpv     (20103): [vo/gpu:v] Window size: 1920x1080 (Borders: l=0 t=0 r=0 b=0)
01-01 13:10:14.240 V/mpv     (20103): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-01 13:10:14.246 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (13, 7) 1893x1065
01-01 13:10:14.248 V/mpv     (20103): [vo/gpu:v] Video scale: 0.985938/0.986111
01-01 13:10:14.249 V/mpv     (20103): [vo/gpu:v] OSD borders: l=13 t=7 r=14 b=8
01-01 13:10:14.253 V/mpv     (20103): [vo/gpu:v] Video borders: l=13 t=7 r=14 b=8
01-01 13:10:14.254 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:10:14.255 V/mpv     (20103): [vo/gpu:v] Resize: 1128x664
01-01 13:10:14.256 V/mpv     (20103): [vo/gpu:v] Window size: 1128x664 (Borders: l=0 t=0 r=0 b=0)
01-01 13:10:14.269 V/mpv     (20103): [vo/gpu:v] Video source: 1920x1080 (1:1)
01-01 13:10:14.273 V/mpv     (20103): [vo/gpu:v] Video display: (0, 0) 1920x1080 -> (8, 19) 1112x625
01-01 13:10:14.274 V/mpv     (20103): [vo/gpu:v] Video scale: 0.579167/0.578704
01-01 13:10:14.278 V/mpv     (20103): [vo/gpu:v] OSD borders: l=8 t=19 r=8 b=20
01-01 13:10:14.279 V/mpv     (20103): [vo/gpu:v] Video borders: l=8 t=19 r=8 b=20
01-01 13:10:14.280 V/mpv     (20103): [vo/gpu:v] Reported display depth: 10
01-01 13:10:14.281 V/mpv     (20103): [cplayer:v] Set property: android-surface-size="1128x664" -> 1
01-01 13:10:19.317 V/mpv     (20103): [cplayer:v] EOF code: 4  

