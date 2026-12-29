# Daily Studio uploads (videos 06-14)

Data: /home/claude/clips/upl06-14.json. Each item has file, title, desc, tags, date, time (Sri Lanka), pl (playlist name start), thumb, cap, upload_day, and gets "done": "<YouTube id>" when finished (write it back to the json).
Upload only the items whose upload_day is today, max 7 uploads in 24 hours in total (count the clip Shorts too).

Built-in browser tab `seed`, resize to 1300x950 first, back to preset desktop at the end. Never touch tab-1.

Per item:
1. Navigate to https://studio.youtube.com/channel/UC-ZciVZ6S4KyFp88gtQmGiA/videos/upload?d=ud, wait 2.5 s.
2. JS: fetch https://raw.githubusercontent.com/thusharaprimus/boughandgone/main/videos/<file> as blob, DataTransfer into document.querySelector('input[type=file]'), dispatch change. Wait until ytcp-uploads-dialog #title-textarea #textbox has text.
3. JS: focus title and description boxes, execCommand selectAll + insertText. Click tp-yt-paper-radio-button[name="VIDEO_MADE_FOR_KIDS_NOT_MFK"].
4. Long videos only: thumbnail. Find the file input inside the thumbnail editor of the dialog (input[type=file] in ytcp-thumbnails-compact-editor-uploader or similar) and set thumb jpg the same way. Check the preview shows it.
5. Playlist: click ytcp-video-metadata-playlists ytcp-dropdown-trigger, tick the ytcp-checkbox-lit whose row text starts with pl (if "Fun and Free Time" does not exist, create it: New playlist, title "Fun and Free Time: How America Stopped Playing", public), click Done.
6. Click "Show more" (#toggle-button). Altered content: No. Tags: type tags into the tags input (comma separated, Enter). Category: Education.
7. Next button 3 times (wait 1.8 s each). Expand #second-container-expand-button (Schedule).
8. Click #datepicker-trigger, JS insertText the date into the visible ytcp-date-picker input, then REAL click at (132,197) and real Enter.
9. REAL click time box at (192,199), then JS click the visible tp-yt-paper-item whose text (whitespace normalised) equals the time.
10. REAL click (241,200) Time zone, then (266,10) "(GMT+0530) Local Time". Zoom (80,140,310,230) to check date, time, zone.
11. JS click ytcp-uploads-dialog #done-button, check the "will be set to public on <date> at <time>" text, note the video id from the link.

After a long video finishes processing (can be a later run): upload captions with the Translations method (Duplicate and edit / Upload file / With timing, file from raw GitHub cap), and set the End screen: template "1 video, 1 subscribe" (Best for viewer), Save. Shorts need neither.
If verification is approved: set each Short's Related video to its set's long video (the item with the same "set" whose file starts with video-).

At the end, tell the user in simple English what was uploaded and for which dates, and anything that failed.
