# Overnight Camera

What does Santa do all night? **Overnight Camera** shows it to you. You will have a 12h video (300× option) of your living room. Check the exact moment the presents are dropped. Cookie gone, window cracked, stockings stuffed. How did Santa do it?? Compare with your team to trace his sleigh through the neighborhood.

**Overnight Camera** is an iOS app. It looks like a plain all-night recorder that "cannot be paused". Parents can secretly pause it. You'll be replaced by still image footage. The finished video looks uncut. **No AI** is used for this, or anywhere in the app. All data stays local on your phone, nothing is uploaded, nothing is sent out, no meta data is saved to the video. See `AppStore/` for the listing and the review notes.

## Requirements
- iPhone
- iOS 17+

## How the trick works

- Every frame is captured at 5 fps / 640×480, stamped with an opaque CCTV bar (date, clock, elapsed time), then written to 5-minute HEVC segments. Frame time is wall-clock time.
- **Secret pause**: Hold the stopwatch or top area for 3 seconds. Recording stops. The menu opens showing PAUSED, with options Resume and Stop. The cut starts at least 45 seconds before the "pause" tap. It moves back further if there was motion, up to 5 minutes. The cut always keeps at least 1 second of footage so the filler has a source.
- **Resume**: Tap Resume in the menu: writing restarts once the resume delay has passed and the room has been still for 10 seconds.
- **Gap filler**: a still stretch from just before the cut is played back and forth and re-stamped with the gap's times. Interruptions such as a call, the app going to the background or a crash are filled the same way.
- **Timeline**: an `AVMutableComposition` of segments and fillers, with composition time equal to wall-clock time and no re-encode.

## Feature requests

Email support@jumpermcp.dev