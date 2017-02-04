Workaround for the hl2 dynamic animations merge method not working properly if player came from another server, thus model cache not being reloaded:

"disconnect; flush_locked; retry"

Note: don't use r_flushlod, it will cause ERROR models appear. flush or flush_locked are ok.

Note 2: can't force flush_locked on client with dialogs...