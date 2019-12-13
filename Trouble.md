### Help I cant see the cameras images in rviz

1. Well, make sure the power is on for that camera and respective computer/upboard.
2. `ssh` into that computer doing `ssh sipg@COMPUTER_IP`, check the terminal with `tmux attach` for errors. If there is a lot of red, restart that upboard, with `sudo reboot`
3. After a minute run  `startupb.sh COMPUTER_IP` and check if the camera is now working.
4. If it still doesn't work, unplug the camera from the upboard, reboot the upboard, and plug the camera again, if should be working.

### Any other problem

Reboot the system