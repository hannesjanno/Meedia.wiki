# Meedia wiki!

OSMC paigaldus
https://osmc.tv/download/

**Ace Stream paigaldus**
Download acestream-rpi2.tar.gz

cd /storage
curl -LO	https://github.com/tvaddonsag/plexus-dependencies/raw/master/Modules/Linux/arm/rpi2/acestream-rpi2.tar.gz

Extract it and cleanup

tar xf acestream-rpi2.tar.gz
mv acestream/ .acestream/
rm -f acestream-rpi2.tar.gz

Now fix startup and shutdown scripts. We need to open both start_acestream.sh and stop_acestream.sh and replace ACEADDON variable from this one:

ACEADDON="$HOME/.kodi/userdata/addon_data/program.plexus/acestream"

To this one:

ACEADDON="`dirname \"$0\"`"

This way we allow to run AceStream in any folder without linking to specific folder.

Now add AceStream to autostart.sh

nano /etc/init.d/rc.local

And add this text and save:

_#!/bin/sh_
_(_
_/home/osmc/.acestream/start_acestream.sh --client-console --live-cache-type memory --live-cache-size 20971520 --live-buffer 60_
_)&_

Also we must add gracefull shutdown to this:

nano /etc/init.d/halt

Add this text and save:

_#!/bin/sh_
_(_
_/home/osmc/.acestream/stop_acestream.sh_
_)&_

**Check permissions for sh-scripts**:

chmod +x /etc/init.d/rc.local

chmod +x /etc/init.d/halt

chmod +x /home/osmc/.acestream/start_acestream.sh

chmod +x /home/osmc/.acestream/stop_acestream.sh

Restart and test.