# Daily Studio uploads (videos 06-14)

Data: /home/claude/clips/upl06-14.json. Each item has file, title, desc, tags, date, time (Sri Lanka), pl (playlist name start), thumb, cap, upload_day, and gets "done": "<YouTube id>" when finished (write it back to the json).
Upload only the items whose upload_day is today, max 7 uploads in 24 hours in total (count the clip Shorts too).

Built-in browser tab `seed`, resize to 1300x950 first, back to preset desktop at the end. Never touch tab-1.

Per item:
1. Navigate to https://studio.youtube.com/channel/UC-ZciVZ6S4KyFp88gtQmGiA/videos/upload?d=ud, wait 2.5 s.
2. JS: fetch https://raw.githubusercontent.com/thusharaprimus/boughandgone/main/videos/<file> as blob, DataTransfer into document.querySelector('input[type=file]'), dispatch change. Wait until ytcp-uploads-dialog #title-textarea #textbox has text.
3. JS: focus title and description boxes, execCommand selectAll + insertText. Click tp-yt-paper-radio-button[name="VIDEO_MADE_FOR_KIDS_NOT_MFK"].
4. Long videos only: thumbnail. Set the jpg on d.querySelector('ytcp-thumbnail-uploader input[type=file]') the same way (type image/jpeg), wait 4 s.
5. Playlist: click ytcp-video-metadata-playlists ytcp-dropdown-trigger, tick the ytcp-checkbox-lit whose row text starts with pl (if "Fun and Free Time" does not exist, create it: New playlist, title "Fun and Free Time: How America Stopped Playing", public), click Done.
6. Click d.querySelector('#toggle-button') (Show more). Click tp-yt-paper-radio-button[name="VIDEO_HAS_ALTERED_CONTENT_NO"]. Tags: focus d.querySelector('#tags-container input'), insertText the tags plus a trailing comma, dispatch Enter keydown. Category: click d.querySelector('#category ytcp-dropdown-trigger'), then the visible tp-yt-paper-item 'Education'.
7. Next button 3 times (wait 1.8 s each). Expand #second-container-expand-button (Schedule).
7b. Take a computer screenshot first (real clicks need one after a resize).
8. Click #datepicker-trigger, JS insertText the date into the visible ytcp-date-picker input, then REAL click at (132,197) and real Enter.
9. REAL click time box at (192,199), then JS click the visible tp-yt-paper-item whose text (whitespace normalised) equals the time.
10. REAL click (241,200) Time zone, then (266,10) "(GMT+0530) Local Time". Zoom (80,140,310,230) to check date, time, zone.
11. JS click ytcp-uploads-dialog #done-button. For long videos, wait (poll every 4 s) until the dialog says 'Video processing' (upload finished) before navigating away, or the upload stops. Check 'will be set to public on <date> at <time>'.

After a long video finishes processing (can be a later run): upload captions with the Translations method (Duplicate and edit / Upload file / With timing, file from raw GitHub cap), and set the End screen: template "1 video, 1 subscribe" (Best for viewer), Save. Shorts need neither.
If verification is approved: set each Short's Related video to its set's long video (the item with the same "set" whose file starts with video-).

At the end, tell the user in simple English what was uploaded and for which dates, and anything that failed.

# Daily Facebook step (every run)
Built-in browser tab tab-2 (resize 1300x950). Page: https://www.facebook.com/profile.php?id=61598178633421 (stay switched into the Bought And Gone page; if it shows the personal profile, use "Switch Now").
1. Posts: in /home/claude/clips/fb_posts.json, schedule every post dated today or tomorrow that has no "done" and whose link is known (for <LINK> items, find the video's id in YouTube Studio; skip if not public yet). Composer: click "What's on your mind?", type the text with real typing, wait 4 s for the link preview, Next, Next, Scheduling options, Schedule for later, pick the date in the calendar, triple-click the Time box and click the option with the time (24h, Sri Lanka time), Done, Schedule. Mark "done": true in the json.
2. Reels: open the page's Reels tab. For any Reel with no caption, use "..." > Edit reel, add the matching caption from /mnt/user-data/outputs/fb/reels/Reel captions.txt, Next, Save.
3. Write 3 more posts into fb_posts.json when fewer than 3 future posts remain (facts only from our scripts and upload.json descriptions, end with a question, link to a public video).
4. Groups: see "US groups" notes in the plan doc tab "Posts to share". Never post the same text twice, at most one group post a day, only where group rules allow links or promotion.
