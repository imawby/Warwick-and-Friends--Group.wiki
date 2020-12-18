# Server-side (i.e. the SCRTP) setup

Copy [this file](https://github.com/imawby/Warwick-Group/blob/master/vncserver) to your Warwick machine. It's just a script, so you can save it wherever you like (I'll assume you created ~/vnc/ and copied it there).

Next, run

```
which Xvnc
```

to determine the location of Xvnc on the SCRTP. If it's not `/usr/bin/Xvnc`, you'll need to edit line 33 of the file you just copied to match the path you see (excluding Xvnc itself).

Now add the following code to your `~/.bashrc` file (or `.profile` or `.bash_profile`) on your SCRTP system (you are welcome to change the `VNCNUM` should you want, or need to, but you must ensure it is consistent thereafter).

```
#VNC stuff
VNCNUM=90 # THIS NUMBER SHOULD MATCH THE VNC SERVER NUMBER YOU CHOOSE
export DISPLAY=localhost:$VNCNUM #Export the display to point to the VNC server
if [ `lsof -i -P -n | grep $(expr 5900 + ${VNCNUM}) | wc -l` -eq 0 -o `lsof -i -P -n | grep $(expr 6000 + ${VNCNUM}) | wc -l` -eq 0 ]; then
  echo "vncserver :$VNCNUM not running.  Starting now...."
  Xvnc :$VNCNUM -localhost -bs &   #Check if the VNC server is running and start it if not (-localhost mandatory!)
else
  echo "vncserver :$VNCNUM already running (hopefully owned by you).  Not attempting to start the vncserver..."
fi
```

Next, enter the following command (replacing `90` with the value you chose for `VNCNUM` above), which will start the server and request that you create a password to access your desktop. Afterwards, it will also ask if you want a view-only password, that's up to you, but I wouldn't. If you forget this password you'll need to kill the server (run `ps` and look for `Xvnc`, then `kill -9 <the Xvnc process id>` and run this command again:

```
$HOME/vnc/vncserver :90 -localhost -bs
```

# Client-side setup (in this case a Mac)

Now, on the system you plan to use to connect to the SCRTP, edit your `$HOME/.ssh/config` and add this (replacing any <xyz> instances with a suitable value for your specific login requirement):

```
Host <hostname>
  HostName <hostname>.epp.warwick.ac.uk
  User <your scrtp username>
  LocalForward 5901 localhost:59<the VNCNUM you picked above>
```

You should now be able to use VNC as follows. In a terminal window, run

```
ssh <hostname>
```

Don't specify the full path to your system here, just the value you used in the Host specification above (<hostname>), as it's this that figures out the port forwarding. This will log you into the SCRTP via a standard terminal-based session, but, importantly, also provides the tunnel for VNC to work.

So, finally, in another terminal window, run

```
open vnc://localhost:5901
```

and this should open up the remote desktop.