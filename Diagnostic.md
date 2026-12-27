
1. Tiempo, barra de progreso y botones de salto (uiTicker, saveCurrentProgress, setupUiListeners)

Actualiza estas 3 partes en PlayerActivity.kt para que respondan al motor activo:
kotlin
    private val uiTicker = object : Runnable {
        override fun run() {
            val engine = if (mpvActive) mpvEngine else null
            if (engine != null) {
                val pos = engine.getCurrentPosition()
                val dur = engine.getDuration()
                if (dur > 0L) {
                    tvUi.updateTimes(pos, dur, engine.getSpeed())
                    updateSkipSegmentState(pos, dur)
                }
            } else {
                val exo = player
                if (exo != null) {
                    val pos = exo.currentPosition
                    val dur = exo.duration
                    tvUi.updateTimes(pos, dur, exo.playbackParameters.speed)
                    updateSkipSegmentState(pos, dur)
                }
            }
            mainHandler.postDelayed(this, 500L)
        }
    }

    private fun saveCurrentProgress() {
        val engine = if (mpvActive) mpvEngine else null
        if (engine != null) {
            memory.saveProgress(getMediaKey(), engine.getCurrentPosition(), engine.getDuration())
        } else {
            val exo = player ?: return
            memory.saveProgress(getMediaKey(), exo.currentPosition, exo.duration)
        }
    }
Usa el código con precaución.
Y dentro de setupUiListeners() (btnSkip85, floatingSkipButton y seekBar):
kotlin
        tvUi.btnSkip85.setOnClickListener {
            val engine = if (mpvActive) mpvEngine else null
            if (engine != null) {
                engine.seekBy(85_000L)
                showOsdMessage("+01:25")
                resetHideTimer()
            } else {
                player?.let { exo ->
                    val target = (exo.currentPosition + 85_000L).coerceAtMost(
                        exo.duration.takeIf { it > 0L } ?: Long.MAX_VALUE
                    )
                    exo.seekTo(target)
                    showOsdMessage("+01:25")
                    resetHideTimer()
                }
            }
        }

        tvUi.floatingSkipButton.setOnClickListener {
            val seg = activeSkipSegment ?: return@setOnClickListener
            dismissedSkipSegment = seg
            tvUi.floatingSkipButton.visibility = View.GONE
            val engine = if (mpvActive) mpvEngine else null
            if (engine != null) {
                val target = if (seg.endMs == C.TIME_END_OF_SOURCE) engine.getDuration() else seg.endMs
                if (target > 0L) {
                    engine.seekTo(target)
                    showOsdMessage(seg.kind.label)
                }
            } else {
                val exo = player ?: return@setOnClickListener
                val target = if (seg.endMs == C.TIME_END_OF_SOURCE) exo.duration else seg.endMs
                if (target > 0L) {
                    exo.seekTo(target)
                    showOsdMessage(seg.kind.label)
                }
            }
        }
Usa el código con precaución.
Y en seekBar.onProgressChanged:
kotlin
            override fun onProgressChanged(seekBar: SeekBar?, progress: Int, fromUser: Boolean) {
                if (fromUser) {
                    val engine = if (mpvActive) mpvEngine else null
                    if (engine != null) {
                        val dur = engine.getDuration()
                        if (dur > 0L) {
                            val newPos = (dur * progress) / 1000L
                            engine.seekTo(newPos)
                            tvUi.updateTimes(newPos, dur, engine.getSpeed())
                        }
                    } else {
                        val exo = player ?: return
                        val dur = exo.duration
                        if (dur > 0L) {
                            val newPos = (dur * progress) / 1000L
                            exo.seekTo(newPos)
                            tvUi.updateTimes(newPos, dur, exo.playbackParameters.speed)
                        }
                    }
                    resetHideTimer()
                }
            }
Usa el código con precaución.

2. Control remoto D-Pad (onKeyDown) y onStop()

Añade el bloque de mpvEngine al inicio de onKeyDown (justo después de if (settingsDrawer.isOpen)):
kotlin
        val engine = if (mpvActive) mpvEngine else null
        if (engine != null) {
            when (keyCode) {
                KeyEvent.KEYCODE_DPAD_CENTER, KeyEvent.KEYCODE_ENTER, KeyEvent.KEYCODE_MEDIA_PLAY_PAUSE -> {
                    if (!tvUi.isVisible && tvUi.floatingSkipButton.visibility == View.VISIBLE) {
                        tvUi.floatingSkipButton.performClick()
                        return true
                    }
                    engine.togglePause()
                    showControlsWithTimeout(autoHide = !engine.isPaused())
                    return true
                }
            }
            if (!tvUi.isVisible) {
                when (keyCode) {
                    KeyEvent.KEYCODE_DPAD_RIGHT, KeyEvent.KEYCODE_MEDIA_FAST_FORWARD -> {
                        val target = engine.seekBy(+10_000L)
                        showOsdMessage("+00:10\n${PlayerTvUi.formatMillis(target)}")
                        return true
                    }
                    KeyEvent.KEYCODE_DPAD_LEFT, KeyEvent.KEYCODE_MEDIA_REWIND -> {
                        val target = engine.seekBy(-10_000L)
                        showOsdMessage("-00:10\n${PlayerTvUi.formatMillis(target)}")
                        return true
                    }
                    KeyEvent.KEYCODE_DPAD_UP, KeyEvent.KEYCODE_DPAD_DOWN, KeyEvent.KEYCODE_MENU -> {
                        showControlsWithTimeout(autoHide = true)
                        return true
                    }
                }
            } else {
                if (keyCode == KeyEvent.KEYCODE_BACK) {
                    tvUi.hideControls()
                    return true
                }
                resetHideTimer()
            }
            return super.onKeyDown(keyCode, event)
        }
Usa el código con precaución.
Y en onStop():
kotlin
    override fun onStop() {
        super.onStop()
        mainHandler.removeCallbacks(uiTicker)
        mainHandler.removeCallbacks(progressSaverTicker)
        saveCurrentProgress()
        if (mpvActive) mpvEngine?.pause() else player?.pause()
    }
Usa el código con precaución.
(También recuerda que en showControlsWithTimeout y resetHideTimer, cuando mpvActive esté activo, player?.isPlaying == true será false; cámbialo por val playing = if (mpvActive) mpvEngine?.isPaused() == false else player?.isPlaying == true para que los controles se oculten solos tras 5 segundos).

3. Menús de Configuración, Pistas, Info y Cambio de Motor

Reemplaza openEngineSubmenu, openMainSettingsMenu, openTrackSubmenu y openStreamInfoSubmenu por esta versión unificada:
kotlin
    private fun switchToExoPlayer() {
        val pos = if (mpvActive) mpvEngine?.getCurrentPosition() ?: 0L else 0L
        mpvEngine?.release()
        mpvEngine = null
        mpvActive = false
        val nextIntent = Intent(intent).apply { putExtra(EXTRA_STREAM_URL, currentUrl) }
        loadMedia(nextIntent, forceReload = true)
        if (pos > 0L) player?.seekTo(pos)
    }

    private fun openEngineSubmenu() {
        val items = listOf(
            PlayerSettingsDrawer.SettingItem("back", "←", "Volver", hasSubmenu = false) { openMainSettingsMenu("engine") },
            PlayerSettingsDrawer.SettingItem(
                "engine_auto",
                if (engineMode == EngineMode.AUTO) "✓" else "",
                "Automático",
                hasSubmenu = false
            ) {
                engineMode = EngineMode.AUTO
                if (mpvActive) switchToExoPlayer()
                openMainSettingsMenu("engine")
            },
            PlayerSettingsDrawer.SettingItem(
                "engine_exo",
                if (engineMode == EngineMode.EXOPLAYER) "✓" else "",
                "ExoPlayer",
                hasSubmenu = false
            ) {
                engineMode = EngineMode.EXOPLAYER
                if (mpvActive) switchToExoPlayer()
                openMainSettingsMenu("engine")
            },
            PlayerSettingsDrawer.SettingItem(
                "engine_mpv",
                if (engineMode == EngineMode.MPV) "✓" else "",
                "MPV",
                subtitle = "Motor experimental",
                hasSubmenu = false
            ) {
                val position = if (mpvActive) mpvEngine?.getCurrentPosition() ?: 0L else (player?.currentPosition ?: 0L)
                engineMode = EngineMode.MPV
                startMpvPlayback(positionMs = position, autoPlay = true)
                openMainSettingsMenu("engine")
            }
        )
        settingsDrawer.show("Motor de reproducción", items)
    }

    private fun openMainSettingsMenu(focusItemId: String? = null) {
        val engine = if (mpvActive) mpvEngine else null
        var activeVideo = engine?.getVideoSummary() ?: "Auto"
        var activeAudio = engine?.getAudioSummary() ?: "Por defecto"
        var activeSub = engine?.getSubtitleSummary() ?: "Desactivados"

        if (engine == null) {
            val exo = player ?: return
            val tracks = exo.currentTracks
            activeSub = if (tracks.isTypeSelected(C.TRACK_TYPE_TEXT)) "Activados" else "Desactivados"
            for (group in tracks.groups) {
                for (i in 0 until group.length) {
                    if (group.isTrackSelected(i)) {
                        val fmt = group.getTrackFormat(i)
                        when (group.type) {
                            C.TRACK_TYPE_VIDEO -> {
                                val fps = if (fmt.frameRate > 0f) " · ${String.format("%.2f", fmt.frameRate)} fps" else ""
                                activeVideo = "${fmt.height}p$fps"
                            }
                            C.TRACK_TYPE_AUDIO -> {
                                activeAudio = "${BestAudioTrackSelector.languageName(fmt)} · ${BestAudioTrackSelector.describeCodec(fmt)}"
                            }
                            C.TRACK_TYPE_TEXT -> {
                                activeSub = BestAudioTrackSelector.languageName(fmt)
                            }
                        }
                    }
                }
            }
        }

        val items = mutableListOf<PlayerSettingsDrawer.SettingItem>()

        if (sourceUrls.size > 1) {
            val currentIndex = sourceUrls.indexOf(currentUrl)
            val currentSourceName = sourceNames.getOrNull(currentIndex) ?: "Fuente ${currentIndex + 1}"
            items.add(
                PlayerSettingsDrawer.SettingItem(
                    id = "sources",
                    icon = "☰",
                    title = "Fuentes / Enlaces",
                    subtitle = currentSourceName,
                    hasSubmenu = true
                ) { openSourcesSubmenu() }
            )
        }

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "subtitles",
                icon = "☷",
                title = "Subtítulos",
                subtitle = activeSub,
                hasSubmenu = true
            ) { openTrackSubmenu(C.TRACK_TYPE_TEXT, "Subtítulos") }
        )

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "audio",
                icon = "♪",
                title = "Audio",
                subtitle = activeAudio,
                hasSubmenu = true
            ) { openTrackSubmenu(C.TRACK_TYPE_AUDIO, "Audio") }
        )

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "resize",
                icon = "⤢",
                title = "Ajustar pantalla",
                subtitle = engine?.currentResizeName() ?: resizeNames[resizeIndex],
                hasSubmenu = false
            ) {
                if (engine != null) {
                    showOsdMessage("Pantalla: ${engine.cycleResizeMode()}")
                } else {
                    cycleResizeMode()
                }
                openMainSettingsMenu(focusItemId = "resize")
            }
        )

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "info",
                icon = "ⓘ",
                title = "Info del stream",
                subtitle = activeVideo,
                hasSubmenu = true
            ) { openStreamInfoSubmenu() }
        )

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "engine",
                icon = "⚙",
                title = "Motor de reproducción",
                subtitle = when (engineMode) {
                    EngineMode.AUTO -> "Automático"
                    EngineMode.EXOPLAYER -> "ExoPlayer"
                    EngineMode.MPV -> "MPV"
                },
                hasSubmenu = true
            ) { openEngineSubmenu() }
        )

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "external",
                icon = "↗",
                title = "Reproductor externo",
                subtitle = "Abrir en Just Player / VLC",
                hasSubmenu = false
            ) {
                toggleSettingsDrawer(false)
                openInExternalPlayer()
            }
        )

        settingsDrawer.show("Configuración", items, delayMs = 120L, focusItemId = focusItemId)
    }

    private fun openTrackSubmenu(trackType: Int, title: String) {
        val showKey = getShowKey()
        val items = mutableListOf<PlayerSettingsDrawer.SettingItem>()

        items.add(
            PlayerSettingsDrawer.SettingItem(
                id = "back",
                icon = "←",
                title = "Volver",
                subtitle = null,
                hasSubmenu = false
            ) { openMainSettingsMenu() }
        )

        val engine = if (mpvActive) mpvEngine else null
        if (engine != null) {
            val mpvType = if (trackType == C.TRACK_TYPE_AUDIO) "audio" else "sub"
            val tracks = engine.getTracks().filter { it.type == mpvType }

            if (trackType == C.TRACK_TYPE_TEXT) {
                val isOff = tracks.none { it.selected }
                items.add(
                    PlayerSettingsDrawer.SettingItem(
                        id = "sub_off",
                        icon = if (isOff) "✓" else "",
                        title = "Desactivados",
                        hasSubmenu = false
                    ) {
                        engine.selectSubtitleTrack(null)
                        memory.rememberSubtitle(showKey, null, disabled = true)
                        openMainSettingsMenu()
                    }
                )
            }

            tracks.forEach { track ->
                val label = track.lang.uppercase().ifBlank { track.title.ifBlank { "Pista #${track.id}" } }
                val details = listOf(track.title, track.codec)
                    .filter { it.isNotBlank() && !it.equals(label, ignoreCase = true) }
                    .joinToString(" · ")
                    .ifBlank { null }

                items.add(
                    PlayerSettingsDrawer.SettingItem(
                        id = "mpv_track_${track.id}",
                        icon = if (track.selected) "✓" else "",
                        title = label,
                        subtitle = details,
                        hasSubmenu = false
                    ) {
                        if (trackType == C.TRACK_TYPE_AUDIO) {
                            engine.selectAudioTrack(track.id)
                            if (track.lang.isNotBlank()) memory.rememberAudio(showKey, track.lang)
                        } else {
                            engine.selectSubtitleTrack(track.id)
                            memory.rememberSubtitle(showKey, track.lang.ifBlank { null }, disabled = false)
                        }
                        openMainSettingsMenu()
                    }
                )
            }

            settingsDrawer.show(title, items)
            return
        }

        val exo = player ?: return
        val tracks = exo.currentTracks
        if (trackType == C.TRACK_TYPE_TEXT) {
            val isOff = !tracks.isTypeSelected(C.TRACK_TYPE_TEXT)
            items.add(
                PlayerSettingsDrawer.SettingItem(
                    id = "sub_off",
                    icon = if (isOff) "✓" else "",
                    title = "Desactivados",
                    hasSubmenu = false
                ) {
                    exo.trackSelectionParameters = exo.trackSelectionParameters.buildUpon()
                        .clearOverridesOfType(C.TRACK_TYPE_TEXT)
                        .setTrackTypeDisabled(C.TRACK_TYPE_TEXT, true)
Usa el código con precaución.
.build()
memory.rememberSubtitle(showKey, null, disabled = true)
openMainSettingsMenu()
}
)
}
for (group in tracks.groups) {
if (group.type != trackType) continue
for (i in 0 until group.length) {
val fmt = group.getTrackFormat(i)
val langName = BestAudioTrackSelector.languageName(fmt)
val details = if (trackType == C.TRACK_TYPE_AUDIO) {
val codec = BestAudioTrackSelector.describeCodec(fmt)
val role = BestAudioTrackSelector.excludedRole(fmt)?.let { " · $it" } ?: ""
"$codec$role"
} else {
fmt.label?.takeIf { !it.equals(langName, ignoreCase = true) }
}
val selected = group.isTrackSelected(i)
val trackGroup = group.mediaTrackGroup
val trackIndex = i
items.add(
PlayerSettingsDrawer.SettingItem(
id = "track_${group.hashCode()}_$i",
icon = if (selected) "✓" else "",
title = langName,
subtitle = details,
hasSubmenu = false
) {
exo.trackSelectionParameters = exo.trackSelectionParameters.buildUpon()
.setTrackTypeDisabled(trackType, false)
.setOverrideForType(TrackSelectionOverride(trackGroup, trackIndex))
.build()
if (trackType == C.TRACK_TYPE_AUDIO) {
memory.rememberAudio(showKey, fmt.language)
} else {
memory.rememberSubtitle(showKey, fmt.language, disabled = false)
}
openMainSettingsMenu()
}
)
}
}
settingsDrawer.show(title, items)
}
private fun openStreamInfoSubmenu() {
val displayHz = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
display?.mode?.refreshRate ?: 60f
} else {
@Suppress("DEPRECATION")
windowManager.defaultDisplay.refreshRate
}
val engine = if (mpvActive) mpvEngine else null
if (engine != null) {
val items = listOf(
PlayerSettingsDrawer.SettingItem("back", "←", "Volver", hasSubmenu = false) { openMainSettingsMenu() },
PlayerSettingsDrawer.SettingItem("v_info", "HD", "Video (MPV)", engine.getVideoSummary(), hasSubmenu = false) {},
PlayerSettingsDrawer.SettingItem("hz_info", "⤢", "Tasa de refresco TV", String.format("%.3f Hz", displayHz), hasSubmenu = false) {},
PlayerSettingsDrawer.SettingItem("a_info", "♪", "Pista de audio", engine.getAudioSummary(), hasSubmenu = false) {}
)
settingsDrawer.show("Info del stream", items)
return
}
val exo = player ?: return
var videoInfo = "Desconocido"
var audioInfo = "Desconocido"
for (group in exo.currentTracks.groups) {
for (i in 0 until group.length) {
if (group.isTrackSelected(i)) {
val fmt = group.getTrackFormat(i)
if (group.type == C.TRACK_TYPE_VIDEO) {
val fps = if (fmt.frameRate > 0f) String.format("%.3f fps", fmt.frameRate) else "Auto fps"
videoInfo = "${fmt.width}x${fmt.height} · $fps"
} else if (group.type == C.TRACK_TYPE_AUDIO) {
audioInfo = "${BestAudioTrackSelector.languageName(fmt)} · ${BestAudioTrackSelector.describeCodec(fmt)}"
}
}
}
}
val dropped = exo.videoDecoderCounters?.droppedBufferCount ?: 0
val items = listOf(
PlayerSettingsDrawer.SettingItem("back", "←", "Volver", hasSubmenu = false) { openMainSettingsMenu() },
PlayerSettingsDrawer.SettingItem("v_info", "HD", "Video ($dropped drop)", videoInfo, hasSubmenu = false) {},
PlayerSettingsDrawer.SettingItem("hz_info", "⤢", "Tasa de refresco TV", String.format("%.3f Hz", displayHz), hasSubmenu = false) {},
PlayerSettingsDrawer.SettingItem("a_info", "♪", "Pista de audio", audioInfo, hasSubmenu = false) {}
)
settingsDrawer.show("Info del stream", items)
}

*(Extra: en `startMpvPlayback(...)`, si hay `EXTRA_SUBTITLE_URL`, añade `val subUrl = intent.getStringExtra(EXTRA_SUBTITLE_URL).orEmpty().trim(); if (subUrl.isNotBlank()) engine.addExternalSubtitle(subUrl)` justo después de `engine.play(currentUrl)`).*

<FollowUp>
Cuando subas estos cambios a **`PlayerActivity.kt`** y lo pruebes en tu Chromecast, dime qué tal va la fluidez del video con **MPV** frente a **ExoPlayer**.
</FollowUp>
