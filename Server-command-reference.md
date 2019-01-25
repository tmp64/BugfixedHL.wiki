## Console variables
| Variable | Values | Comment |
| --- | --- | --- |
| allow_spectators | 0/1 | Allow players to go into spectator mode. Enabled by default. |
| spectator_cmd_delay | 1.0-∞ | Specify a minimal delay between adjacent "spectate" client commands in seconds.<br>Default: 5 seconds |
| mp_welcomecam | 0/1 | Enable (default) or disable welcome cam. |
| mp_notify_player_status | 0-7 | Selects notifications for player join/leave/spectate events in chat. Bits value.<br>1 bit - leave notification.<br>2 bit - join notification.<br>3 bit - enter/leave spectate notifications.<br>To be said easy:<br>0 means "no notifications"<br>1 - default HL "player leave notification"<br>3 - join and leave notifications<br>7 - all notifications (default). |
| mp_bunnyhop | 0/1 | Enable (default) or disable bunnyhop.<br>
0 max speed is clamped to 350 to prevent bunnyhop. This is default HL behaviour.<br>
1 max speed is clamped to 2000, thus allowing bunnyhop. |
| mp_selfgauss | 0/1 | Enable (default) or disable selfgauss.<br>It is recommended to disable selfgauss due to it being annoying. | 

