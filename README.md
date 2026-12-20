# Live Rewind for SDR#

Studio UI 1.1.0.0 for SDR# 1922 Beta / .NET 10 on Windows. The managed plugin targets AnyCPU; current and March x64 hosts were checked. x86 remains unverified.

Rewind the full incoming IQ band while live reception keeps being captured. Dock the panel as a wide tab alongside Micro Tuner. This update changes the interface; capture, replay, recording and tuning-protection engines retain their previous implementation. Review the layout before filming a walkthrough.

## Studio interface: 1.1.0

The dock now uses the Studio visual system shared with Clock and AAP: charcoal surfaces, gold accents, rounded controls, a power button and matching selectors. The installed version is always in the header. Layout wraps for side docks and stays timeline-first in a wide Micro Tuner stack; checked widths span 320-1600 pixels.

- **Buffer power** replaces the plain enable checkbox and controls the same current-session setting. **Auto-enable on startup** remains separate.
- **Cycle / Format / UTC-Local / Save folder** retain their original meanings. Capture-sensitive choices are disabled while buffering.
- **Save & Record**, **Stop & New Buffer**, **Play/Pause** and **Go Live** include drawn icons beside their labels. Step controls retain -/+1, 5, 10 and 30 seconds.
- The gold timeline indicates listening position; its time readout shows the capture time and delay behind live. Capture continues during rewind and pause. Dragging retains the same source-history identity guard as before.
- Hover the power, startup, timeline, save and transport controls for brief help. Settings continue using the existing preference key.

No shared UI DLL is required: both plugins compile the same shared Studio source controls. The audio/DSP path, saved IQ format, fixed-cycle expiry, notes/Clock/recording APIs and retune warning behavior are unchanged.

## 1.0.3 DX Notes integration

Adds the optional DX Notes position and jump-back bridge. A saved buffer supplies its kept file path, recorded sample position, frequency and capture time. Notes can seek within that saved history while capture continues; temporary unsaved IQ is not silently kept. When Scheduler supplies history, notes follow its file splits and original recorded sample rate, including rate-adapted replay. A small version label now appears beside the save-folder controls.

No capture engine, recording format, filenames, startup preference or cycle lifecycle was changed for this integration. DX Notes stores searchable receiver/title labels in its separate notebook. It does not rename IQ. Scheduler 1.0.9 requires no update for this preview.

This release's native checks cover note mapping, a real saved capture file promoted to kept storage, rejection of temporary storage, native replay positions and paused state. The capture/history bridge trials use controlled state in native SDR#, not a physical live-receiver session. Earlier release validation remains historical evidence; see VALIDATION.json for the scope of this pass.

## Included 1.0.2 startup preference

**Auto-enable on startup** is a separate, saved preference beside **Enable buffer**. It is off by default, including when upgrading from an older version. Check it to arm Live Rewind each time SDR# starts; capture begins when a live complex-IQ source is running. It does not start the radio or choose a receiver.

The preference takes effect on the next launch. **Enable buffer** still controls the current session independently: turning it off does not clear the startup preference, and enabling it manually does not opt you into automatic startup. Changes are saved when SDR# exits normally, even if buffering has been turned off or Baseband File playback is selected.

## Included 1.0.1 retune-warning fix

Fixes cascading warnings when tuning outside the buffered IQ band, including holding a frequency digit. Only one warning can be open at a time. The current digit-repeat action is ended before displaying the warning; requests generated while it is open are discarded. A later deliberate tuning attempt can still show a fresh warning.

Choose **No** to retain the current tuning and buffer. **Yes** finishes the saved recording, if any, and starts a fresh buffer after retuning. An outdated Yes cannot restart buffering after it has been disabled or act on a replaced receiver/session. A recording that starts while the warning is open also prevents that pending confirmation from retuning.

Native SDR# 1922 tests reproduced three nested warnings in the original build (the test stopped at three). The fixed build produced one warning with no follow-on duplicates, retained live capture during the warning, kept saved IQ on confirmation, and preserved DSB, binaural and filter settings. Tests used a test-only file-source override; actual physical RF retuning was not revalidated in this pass. No test overrides or instrumentation are included in the release DLL.

## Install

1. Finish recordings and close SDR#.
2. Extract the **install ZIP** into the folder containing SDRSharp.exe. Preserve its Plugins directory. The DLL belongs at `Plugins\SDRSharp.LiveRewind\SDRSharp.LiveRewind.dll`.
3. Keep exactly one Live Rewind DLL in the Plugins tree. Back up older copies outside Plugins. Preserve SDRSharp.config and your recordings.
4. Open **Menu → Plugins → Baseband : Live Rewind**.

The source ZIP is for developers: put its LiveRewind and Shared folders beside `lib` in Airspy's VDK, follow the VDK setup instructions, and run `dotnet build -c Release`. SDR#, the VDK libraries, drivers, recordings, and personal configuration are not included.

**If IQ Recorder and Scheduler is installed in this SDR# window, use version 1.0.5.0 or later (1.0.9.0 recommended for current recorder fixes) before enabling Live Rewind.** Earlier versions cannot provide the separate live-IQ recording path. Clock 1.0.1.0 is an optional companion that shows the capture time while reviewing delayed live IQ. IQ Review remains the navigator for existing files.

## Buffer and review

Select a live complex-IQ source and start the radio. With buffering off, choose a **2, 5, 8, 10, or 15 minute** cycle, sample format, and save folder. Then check **Enable buffer**. Buffering starts fresh each time it is enabled. Use **Auto-enable on startup** if you want it armed automatically on future launches.

The timeline covers the current capture from its start through the live edge. Click or drag to seek. Use **−/+1s, 5s, 10s, 30s**, **Pause/Play**, and **Go Live** to review. Pause holds listening in place; it does not pause capture. UTC/Local changes the timeline labels. The cursor shows capture time and delay behind live.

**These are fixed cycles.** At the selected capture-duration limit, temporary history expires and listening returns to live immediately, even if paused or rewound. A fresh cycle starts. Press **Save & Record before expiry** if you need longer to review.

**Save & Record** keeps the entire current cycle from its start, including IQ that arrived while you were rewound, and continues recording live until you press **Stop & New Buffer**. That button finishes and keeps the saved file and starts a fresh temporary cycle. Turning the buffer off also finishes and keeps a saved recording. An unsaved temporary cycle is discarded.

The default is **32-bit float IQ / RF64 WAV** to preserve the incoming floating-point IQ values. **16-bit PCM IQ** uses half the space and quantizes/clips to the PCM range. Neither choice improves precision already lost in a receiver or SpyServer stream. The GiB/cycle estimate uses the actual incoming IQ rate and selected format, excluding small headers/metadata. SpyServer must deliver the bandwidth you want to rewind; choose Full IQ and stream precision in its native Source settings.

Saved files go in local-date `yyyy_MM_dd` folders. Filenames include UTC start, IQ center, and sample rate. JSON sidecars also identify the capture. Temporary files stay under `_LiveRewindBuffer` in the selected folder. A capture failure stops buffering and attempts to keep the valid captured prefix; the status reports the failure. After a crash, recover any wanted RF64 data before removing stale temporary directories; automatic recovery of an interrupted header is not included.

## Recording already running

For **Record Now or a scheduled job in IQ Recorder and Scheduler 1.0.5.0 or later, in the same SDR# window**, Live Rewind uses the active recording as history. The Scheduler continues receiving original live IQ while you seek or pause listening. No second ongoing IQ recording is written. File splits are followed automatically, and review has no temporary-cycle expiry while that recording continues.

When a recording begins during temporary buffering, the pre-recording part of the buffer remains available until the run finishes. This can retain one partial temporary cycle in addition to the scheduled recording. If the recording's bandwidth is narrower, tuning is limited to that recorded band while reviewing it. Native resampling adapts its IQ rate back to the receiver rate; it cannot restore frequencies discarded by narrow recording.

**Stop Recording & New Buffer** explicitly stops the current local Scheduler recording and starts a temporary buffer. Turning Live Rewind off leaves an externally owned Scheduler recording running. A recorder in another receiver window has its own IQ stream; open Live Rewind in that window to review it. A recording that ended before enabling Live Rewind is opened with IQ Review. If Save & Record was already running when a separate Scheduler job begins, that explicitly saved run continues independently until stopped.

The stock Baseband File Recorder is not an active-file history provider in this preview. Its existing live recording hook remains before Live Rewind, but use this plugin's Save & Record or the Scheduler companion for integrated recording review.

## Tuning and sources

Tuning inside the captured band preserves history and position. An attempt outside the band is blocked first and offers a warning before finishing a saved run, discarding temporary history, and starting on a new band. While a Scheduler recording supplies history, finish that recording before changing its center. A scheduled job requesting a different center on the same held receiver must have Live Rewind switched off first.

Tuning protection uses checked SDR# 1922 UI bindings because its public plugin API has no cancellable retune event. If those bindings are unavailable, buffering stays off and reports the problem. Direct hardware/server changes bypassing that UI cannot be warned about in advance; detected source, center or rate changes stop the affected capture rather than append incompatible IQ.

**Baseband File Player automatically switches Live Rewind off**, even with automatic startup selected. Its enable control is unavailable and its status says to use IQ Review. Switching back to live reception requires enabling the buffer again. This does not clear the saved startup preference.

DSB, binaural audio, CCC, and normal native demodulation remain in SDR#'s processing path. Seeking or returning live introduces a discontinuity, so filters, AGC and CCC can need a moment to settle. Other plugins see the delayed IQ downstream of Live Rewind; their own wall-clock logs or decoders may not follow capture time. Clock 1.0.1.0 handles this preview's time source.

## Validation and feedback

See the accompanying validation report for the native test scope and known limits. Tests use the supplied Linrad-derived IQ inside an isolated SDR# instance with a test-only file-source override and accelerated cycle duration. The released DLL contains neither override. Physical Airspy/RTL/SpyServer reception, overnight disk load, every external tuning plugin, and audible timing/settling still need live testing.

Include SDR# and plugin versions, receiver/source, Full IQ setting, incoming rate and stream precision, capture format, cycle, detector/filter/binaural/CCC settings, panel status, and the steps taken. For recording integration, include the Scheduler version and whether it used this window or a separate recording receiver. Do not share private server credentials.

## License

See LICENSE.txt for the Airspy VDK license, including its Airspy ecosystem restriction. Keep the license notice with redistributions.
