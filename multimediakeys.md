<h1>Multimedia Keys</h1>

<p>Guayadeque supports multimedia keys out of the box. Refer to the documentation of your distribution/desktop Environment for instructions on how to set up your multimedia keys and keyboard shortcuts. Normally this can be easily done via GUI in Gnome or KDE.</p>
<p><b>Ubuntu:</b> <a href=https://help.ubuntu.com/community/KeyTouch>https://help.ubuntu.com/community/KeyTouch</a>
<b>ArchLinux:</b> <a href=https://wiki.archlinux.org/index.php/Extra_Keyboard_Keys>https://wiki.archlinux.org/index.php/Extra_Keyboard_Keys</a>
<b>Gentoo:</b> <a href=http://en.gentoo-wiki.com/wiki/Multimedia_Keys>http://en.gentoo-wiki.com/wiki/Multimedia_Keys (instructions for different desktop environments)</a></p>

<p>You can also define the actions for your multimedia keys independently via xbindkeys. 
Instructions on how to set up xbindkeys can be found here:
<a href=https://help.ubuntu.com/community/KeyboardShortcuts#Text_Entry_Shortcuts>https://help.ubuntu.com/community/KeyboardShortcuts#Text_Entry_Shortcuts</a>
<a href=https://wiki.archlinux.org/index.php/Xbindkeys>https://wiki.archlinux.org/index.php/Xbindkeys</a>
<a href=http://en.gentoo-wiki.com/wiki/Multimedia_Keys#Non_window_manager_specific_-_xbindkeys>http://en.gentoo-wiki.com/wiki/Multimedia_Keys#Non_window_manager_specific_-_xbindkeys</a>
<br>If you use this approach you need to specify the appropriate dbus-commands as follows...
<br>Either rewinds to the beginning of the track (if playing) or starts playing:
<pre>dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Play</pre>
Pause or unpause:
<pre>dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Pause</pre>
self-explaining:
<pre>dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Stop
dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Next
dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Prev</pre></p>

<br><p>It is also possible to <b>change the guayadeque-volume with hotkeys</b> (not the system volume). We need some custom scripts for that:
<br><b>volumeplus.sh</b>
<pre>#!/bin/bash
a=$(echo $(dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.VolumeGet) | awk '{print $8}')
b=$(($a+8))
dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.VolumeSet int32:$b</pre>
<b>volumeminus.sh</b>
<pre>#!/bin/bash
a=$(echo $(dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.VolumeGet) | awk '{print $8}')
b=$(($a-8))
dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.VolumeSet int32:$b</pre>
This will increase/lower volume by 8%. Now we can bind those scripts with xbindkeys to any hotkey.</p>

<br><p>Another feature someone could think of is an <b>application-key</b> which will start guayadeque or minimize/maximize it depending on the window-state; all with a single key. This can be achieved with a simple python-script: <b><a href="https://github.com/hasufell/tinkerbox/blob/master/guayadequetoggle.py">click here</a></b>

Copy the code to a file like "guayadequetoggle.py", make it executable and bind it to a key via the configuration-tools of your desktop environment or xbindkeys.
To use it for another application you just have to change line 15 and 29. Keep in mind that you need the appropriate python bindings. For me libwnck-python was missing. 
Because this script just reads the titles of any given window, names can be ambigous. Sometimes it helps to change line 15 to something like this:
<pre>if window.get_name().endswith('Mozilla Firefox'):</pre>
<br><p>Here is an example of an ~/.xbindkeysrc file with guayadeque-hotkeys defined:
<pre>## Guayadeque hotkeys
# Pause/Play
"dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Pause"
	m:0x10 + c:172
# previous track	
"dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Prev"
	m:0x10 + c:173
# next track
"dbus-send --print-reply --type=method_call --dest=org.mpris.guayadeque /Player org.freedesktop.MediaPlayer.Next"
	m:0x10 + c:171
# increase guayadeque-volume
"exec /home/jule/.volumeplus.sh"
	m:0x10 + c:86
# decrease guayadeque-volume
"exec /home/jule/.volumeminus.sh"
	m:0x10 + c:82
# toggle/start guayadeque
"exec /home/jule/.guayadequetoggle.py"
        m:0x10 + c:81</pre></p>
