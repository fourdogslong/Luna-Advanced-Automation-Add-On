# Advanced Automation for LUNA

Inspired by one of the most widely used tools among audio professionals, Advanced Automation lets you capture automation values on all or selected tracks and write them to the start or end of the session, to the previous or next automation point, across a selection, or across the whole timeline. It also lets you use Auto Join and Auto Match, preview Latch automation, smooth automation, and remove redundant points.

Work from the panel or map its actions to a MIDI controller.

<img src="screenshots/automation-panel.png" alt="Advanced Automation panel showing track modes, write destinations, and pass controls" width="240">

## Capture and write across a range

Choose **All** or **Sel** to scope Capture and the Off, Read, Touch, Latch, and Trim controls. **Capture** holds the current values of exposed automatable mixer, send, and plug-in controls for the session. Click it again to replace the snapshot, or use its **×** to clear it. **Manual Write** applies the snapshot to lanes with existing automation while playback is stopped.

**Write on Stop** uses the final values from enabled tracks that recorded automation in Touch or Latch. Arm a destination before or during playback, and click it again to disarm. Both write sections offer **To Start**, **To End**, **To All**, **To Selection** (including a loop range), and **To Previous or Next Point**. Point destinations follow each lane’s own breakpoints.

With LUNA’s tracks set to **Trim**, Write on Stop extends the final Volume Trim offset over the existing curve.

<img src="screenshots/touch-trim.png" alt="Dark panel with Touch and Trim enabled and Auto Join armed" width="240">

## Audition and resume a Latch pass

**Preview** restores the pre-pass automation so you can hear the original mix while holding the final Latch values. You can stop, restart, or move the playhead while auditioning. Click **Punch Preview** during playback to write the held values, click **Preview** again to resume, or use its **×** to discard the pass. Preview is available for standard Latch passes and is usually used with **Punch Preview** or **Write on Stop**.

**Auto Join** resumes a saved Latch pass when playback crosses its previous Stop position from before it. **Auto Match** returns actively writing controls to their existing automation while playback continues. Set its duration in milliseconds and choose a recorded, straight, or curved saved ramp.

<img src="screenshots/punch-preview.png" alt="Latch Preview active with Punch Preview available and Write on Stop armed" width="240">

## Refine automation

**Undo Last Automation** reverses the latest add-on edit while it is at the top of LUNA’s history. **Clean Redundant Points** keeps the first and last points in a run of matching values. **Smooth Automation** offers three strengths, a track and time range selector, and optional smoothing after an eligible pass. **Clear Automation** removes breakpoints across the whole timeline on selected or all tracks. Use **Active** to enable or bypass the add-on.

## Map a controller and back up settings

Learn MIDI notes, CC buttons, or held-modifier combinations. A single button can cycle automation modes, Write on Stop destinations, or Capture scope. LED feedback supports active states and optional Latch and Touch pulsing. Open the panel once in LUNA to start listening. Mapped actions can keep working after you close it.

Settings save automatically and include background choices, message visibility, and a feature guide. Starting with v0.1.1, panel preferences and MIDI mappings are stored in LUNA so they can survive add-on updates. **Export Settings** and **Import Settings** let you back up and restore them as JSON.

## Install

Requires LUNA 3.1.2 or later. Download `Advanced-Automation-0.1.1.lunaaddon` and open it to install in LUNA. Launch **Advanced Automation** from LUNA’s Add Ons browser. [GitHub Releases](https://github.com/fourdogslong/Luna-Advanced-Automation-Add-On/releases)

If you’re updating from v0.1.0 or an older development build, export your settings before installing v0.1.1, then import that backup after installation.

## Support

If you enjoy this Add On and would like to support my work, consider [sponsoring me on GitHub](https://github.com/sponsors/fourdogslong).
