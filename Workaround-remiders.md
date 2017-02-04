Workaround models linked with hl2 anims not having their animations working properly if player came from another server, thus model cache not being reloaded:

Show him this menu structure: HELP > Player bug > (left info: this fix will reconnect you to the server) > Fix bug [command = "disconnect; flush_locked; retry"]

Note: don't use r_flushlod, it will cause ERROR models appear. flush or flush_locked are ok.