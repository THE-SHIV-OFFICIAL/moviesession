# Fixes applied
1. info.py: hard-coded bot token, API hash, MongoDB URIs and shortener key removed — set them as environment variables. Bot now stops with a clear message if required ones are missing. **Rotate the old token / DB password / API key — they were public.**
2. info.py: all `bool(environ.get(...))` flags replaced with `is_enabled(...)` so "False"/"0" really mean off. PUBLIC_FILE_STORE default fixed to False.
3. plugins/index.py: Accept/Reject buttons now check the person pressing (must be in ADMINS); malformed callbacks rejected.
4. plugins/index.py: Cancel no longer gets overwritten by "Successfully saved".
5. plugins/index.py: forwarded message without channel no longer crashes; /setskip handles extra spaces.
6. database/Imdbposter.py: Pillow LANCZOS fix + RGB conversion (transparent posters no longer crash JPEG save).
7. database/ia_filterdb.py: send_msg errors are now logged instead of silently ignored.

Not changed (need your decision): branded-archive pipeline wiring, double plugin loading in bot.py, dependency pinning.

## Round 2
8. Movie delivery (util/cover_send.py): user ko movie bhejte waqt branded TMDB cover lagta hai, aur user ko progress bar dikhta hai: Preparing → Creating branded cover → Sending; bhejne ke baad bar khud delete ho jata hai.
9. bot.py: plugins ab sirf ek baar load hote hain (Pyrogram ka loader); manual double loading hata di.
10. requirements.txt: saare packages fixed versions par pin (cinemagoer ek fixed commit par).

## Round 3
11. Must-join: set FORCE_SUB_CHANNELS="-100111:normal -100222:request". "request" chats: user just sends a join request, bot records it (never approves) and gives the movie. Normal chats still need real membership. Works on /start, Try Again and inline.
12. Force-sub check no longer depends on per-user settings (it was silently skipped before).
13. Search result: single TMDB poster + spoiler + buttons, caption kept under 1024 chars, auto-delete after 7 min (DELETE_TIME=420) in background; user msg deleted only in groups.
14. /start message (PM + group) auto-deletes after 10 min (START_DELETE_TIME=600).
15. TMDB title match more forgiving ("Pushpa 2" -> "Pushpa 2: The Rule").
