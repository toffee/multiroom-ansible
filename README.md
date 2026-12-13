# multiroom-ansible
Ansible scripts used to install and configure needed tools to setup a multiroom server on moode audio (based on raspberrypi OS) or vanilla raspberry Pi OS lite . 

This repository contains files for 
 * snapserver - rasperry pi 4 with hifibery amp 2 used as snapcast server, snapcast client, mpd daemon and mympd web client for controlling mpd.
 * universum - raspberry pi zero 2w with hifiberry miniamp used as snapcast client for old Quelle Universum 309503 speakers.

# step by step configuration
Create SD card with raspberry in standard way with Raspberry Pi Imager choosing Raspberry Pi OS (Other) -> Raspberry Pi OS Lite. 
Configure hostname (snapserver), username (daniel), password, enable SSH with public-key authentication only.
After the SD card is prepared modify the config.txt in boot partition to be like:
```
# For more options and information see
# http://rptl.io/configtxt
# Some settings may impact device functionality. See link above for details

# Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c_arm=on
dtparam=i2s=on
#dtparam=spi=on

# Disable audio (do not loads snd_bcm2835)
dtparam=audio=off

# Additional overlays and parameters are documented
# /boot/firmware/overlays/README

# Automatically load overlays for detected cameras
camera_auto_detect=1

# Automatically load overlays for detected DSI displays
display_auto_detect=1

# Automatically load initramfs files, if found
auto_initramfs=1

# Enable DRM VC4 V3D driver
dtoverlay=vc4-kms-v3d,noaudio
max_framebuffers=2

# Don't have the firmware create an initial video= setting in cmdline.txt.
# Use the kernel's default instead.
disable_fw_kms_setup=1

# Run in 64-bit mode
arm_64bit=1

# Disable compensation for displays with overscan
disable_overscan=1

# Run as fast as firmware / board allows
arm_boost=1

[cm4]
# Enable host mode on the 2711 built-in XHCI USB controller.
# This line should be removed if the legacy DWC2 controller is required
# (e.g. for USB device mode) or if USB support is not required.
otg_mode=1

[cm5]
dtoverlay=dwc2,dr_mode=host

[pi4]
hdmi_force_hotplug:0=1
hdmi_force_hotplug:1=1

[pi5]
dtoverlay=nospi10

[all]
disable_splash=1
disable_overscan=1
hdmi_drive=2
hdmi_blanking=1
hdmi_force_edid_audio=1
hdmi_force_hotplug=1
hdmi_group=0
dtoverlay=hifiberry-dacplus
force_eeprom_read=0
```

Importanta changes:
 * dtparam=i2c_arm=on - enable I2C interface
 * dtparam=i2s=on  - enable I2S interface
 * dtparam=audio=off - disable onboard sound card
 * dtoverlay=hifiberry-dacplus - use the Hifiberry sound card
 * force_eeprom_read=0 - 
 * dtoverlay=vc4-kms-v3d,noaudio - disable HDMI sound card (otherwise will be 2 cards in systems - the scripts expect hifiberry card to be the forst one. `aplay -l` must show only onw HiFiBerry card.

Connect with ssh to control node and clone this repository. Control node in my case is jupiter, but can be the moode itself - default user name: daniel, password: the one setup at configuring SD card.
>git clone https://github.com/toffee/multiroom-ansible.git

Update repositories on control node (bellow the command for raspberry pi) 
>sudo apt-get update --allow-releaseinfo-change

Install ansible on control node 
>sudo apt install ansible 

Configure public key authentication from jupiter to moode/universum:
>ssh-copy-id -i ~/git/toffee/smartserver/config/jupiter/vault/ssh_auth/snapserver.toffee.ro.pub daniel@snapserver.toffee.ro
>ssh-copy-id -i ~/git/toffee/smartserver/config/jupiter/vault/ssh_auth/universum.toffee.ro.pub daniel@universum.toffee.ro
Above commands does not work if SSH allow only public key authentication. In this case connect to raspberry pi and paste public key into `~/.ssh/authorized_keys` 


Run ansible script on specific node/host (the -l switch) or on all configured nodes (without -l)
>cd multiroom-ansible/
>ansible-playbook -i hosts.yml -l universum multiroom.yml
>ansible-playbook -i hosts.yml -l snapserver multiroom.yml
On jupiter there are aliases created: mr-snapserver-all, mr-snapserver, mr-snapclient, mr-mpd, mr-mympd, etc 
To function ansible script without providing become password (-K comand line switch) must enable passwordless sudo on raspberry Pi with `sudo visudo` and insert at the end of file `daniel ALL=(ALL) NOPASSWD:ALL`


# ports in use

| Port               | Description                                                             |
|--------------------|-------------------------------------------------------------------------|
| 80                 | Moode Audio webinterface                                                |
| 6600               | Moode Audio default MPD port                                            |
| 6601               | MPD left port                                                           |
| 6602               | MPD rigt port                                                           |
| 6681               | HTTP port for myMPD left (redirects to SSL port)                        |
| 6691               | SSL port for myMPD left                                                 |
| 6682               | HTTP port for myMPD right (redirects to SSL port)                       |
| 6692               | SSL port for myMPD right                                                |
| 1704               | Snapcast server stream (player) port                                    |
| 1705               | Snapcast server TCP (control) port (TCP JSON RPC)                       |
| 1780               | Snapcast server HTTP RPC port (HTTP POST and websockets)                |

# service names and ports

| Name                    | Port                                      |
|-------------------------|-------------------------------------------|
|mpd-@left.service        | 6601                                      |
|mpd-@right.service       | 6602                                      |
|snapserver.service       | 1704, 1705, 1780                          |
|snapclient@left.service  |                                           |
|snapclient@right.service |                                           |
|mympd-@left.service      | 6681, 6691                                |
|mympd-@right.service     | 6682, 6692                                |

# useful commands

```
alsamixer
AUDIODEV=mono play -n synth sine 1000
ansible-playbook -i hosts multiroom.yml
sudo vim /lib/systemd/system/snapclient@.service
sudo fuser 80/tcp
journalctl -u mympd-@left
cat /var/lib/alsa/asound.state
```

#Known problems

Sometimes the sound stops working... seems that it's due to moode audio put the "Digital" mixer on mute.
Check the asound.state file from /var/lib/alsa/asound.state and see the consfiguration:
```
	control.1 {
		iface MIXER
		name 'Digital Playback Volume'
		value.0 0
		value.1 0
		comment {
			access 'read write'
			type INTEGER
			count 2
			range '0 - 207'
			dbmin -9999999
			dbmax 0
			dbvalue.0 -9999999
			dbvalue.1 -9999999
		}
	}
```

To hear sound should be something like:
```
	control.1 {
		iface MIXER
		name 'Digital Playback Volume'
		value.0 163
		value.1 163
		comment {
			access 'read write'
			type INTEGER
			count 2
			range '0 - 207'
			dbmin -9999999
			dbmax 0
			dbvalue.0 -2200
			dbvalue.1 -2200
		}
	}
```
Altering the mixer from alsamixer seems to solve the problem.

# Documentation

 * https://github.com/skalavala/Multi-Room-Audio-Centralized-Audio-for-Home
 * https://www.reddit.com/r/homeassistant/comments/fmbskz/please_recommend_me_a_multi_room_audio_setup/
 * https://github.com/markferry/multizone-audio
 * https://github.com/ahayworth/snapcast-autoconfig
 * https://github.com/Burningstone91/smart-home-setup

Integrating openHAB with snapcast via PulseAudio:
 * https://community.openhab.org/t/audio-playback-with-openhab-and-snapcast/137584/6
 * https://github.com/shivasiddharth/PulseAudio-System-Wide/
 
# Old moode audio configuration

Modify /boot/moodecfg.ini (rename on SDCard file /boot/moodecfg.ini.default) at least the following:
>hostname = "moode01"
>timezone = "Europe/Bucharest"
>i2sdevice = "HiFiBerry Amp2"
>mixer_type = "hardware"
>first_use_help = "No"
>source_name[0] = "nfs-ds-music"
>source_type[0] = "nfs"
>source_address[0] = "192.168.120.4"
>source_remotedir[0] = "volume1/music"
>source_username[0] = ""
>source_password[0] = ""
>source_charset[0] = "utf8"
>source_rsize[0] = "61440"
>source_wsize[0] = "65536"
>source_options[0] = "ro,nolock"

The following are not needed if made the auto-configure at boot in /boot/moodecfg.ini, but make sense to verify.
Edit configuration in moode - http://192.168.120.71/ (or http://moode01.toffee.ro)
 * Audio>Named device and reboot (sudo systemmctl reboot)
 * System>Timezone
 * System>Host name
 * Audio>MPD Settings>Volume type - Hardware.
 
The ansible script change the name of the host using command
>hostnamectl set-hostname {{host_name}}
but this does not update the /etc/hosts file (the 127.0.0.1 still points to the old hostname). This lead to the error
>sudo: unable to resolve host moode-one: Name or service not known
to be written into /tmp/cfg_audiodev.sql (the files that is check for integrity in function integrityCheck from /var/www/inc/playerlib.php
The worker.php does not start and write to the log /var/log/moode.log

```
20211212 224638 worker: -- Start
20211212 224638 worker: Successfully daemonized
20211212 224639 worker: Integrity check (failed:3)
20211212 224639 worker: Exited
```

useful command for moode Audio
```
moodeutl -f
moodeutl -t
cat /var/log/moode.log
tail -f /var/log/moodeutl.log
sqlite3 /var/local/www/db/moode-sqlite3.db "SELECT value FROM cfg_system WHERE param='sessionid'"
sqlite3 /var/local/www/db/moode-sqlite3.db "select param, value from cfg_system"
```
