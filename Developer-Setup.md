Recently had to set up an Impala development environment. Used EC2 for the environment, Mac for the "smart terminal." Here is the rough set of notes. 

## Administrative

Become a part of the Apache Impala community:

* Register on the [Apache JIRA](https://issues.apache.org/jira/browse/IMPALA) (bugtracking system). 
* Register on the [Apache Gerrit](http://gerrit.cloudera.org:8080/) with your public Github account (code review tool). Go to settings and make sure that you have filled out your name in all the name fields.
* Join the following mailing lists
  * dev@impala.apache.org (send mail to dev-subscribe@impala.apache.org)
  * user@impala.apache.org (send mail to user-subscribe@impala.apache.org)
  * issues@impala.apache.org (send mail to issues-subscribe@impala.apache.org)
  * reviews@impala.apache.org (send mail to reviews-subscribe@impala.apache.org)
* Request dev@impala.apache.org to add you as a contributor on the Apache JIRA bug tracker for the Impala project. This gives you the necessary permissions to assign/unassign/resolve the JIRA issues.

## Provision a VM

The Impala docs suggest that running tests will require peak memory of around 25GB. So, provision a 32GB or larger VM. Many ways to do this. I chose to use AWS:

* Provision a new EC2 VM
* Choose Ubuntu 16.04
* For best performance, choose [t2.2xlarge](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html) instance type.
* [Add a second hard disk](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html) with a 200GB disk space.

Create a non-root user for yourself. Other tasks should be done as this user.

## Set Up Eclipse

Some Impala developers use IntelliJ and ??. I prefer Eclipse. Follow [these instructions](https://cwiki.apache.org/confluence/display/IMPALA/Eclipse+Setup+for+Impala+Development), which worked for the latest Photon release of Eclipse.

It is helpful to add the AnyEdit Tools plugin from Help &rarr; Eclipse Marketplace.

Impala appears to use now-restricted classes such as `GarbageCollectorMXBean`. You will get build errors in Eclipse with default settings. Find one of the errors and click on the link to adjust project settings. Change "Forbidden reference (access rules)" to Warning from Error.
 
The above Eclipse page was updated to show a wrapper script you should create to launch Eclipse for use with Impala. Failure to do the `LD_LIBRARY_PATH` setup step will cause unit tests to fail with a missing `libfesupport.so`.

## Set up x2go

I've had poor luck using VNC: Impala tends to crash the server and client frequently (perhaps they are buggy.) Others have had better luck with [`x2go`](https://wiki.x2go.org/doku.php/start). 

Start by installing [XQuartz](https://www.xquartz.org) on your Mac. (This is Apple's original XServer spun off as a separate project.)

Install both the X2Go [client](https://wiki.x2go.org/doku.php/doc:newtox2go) (on your Mac) and the [server](https://wiki.x2go.org/doku.php/doc:installation:x2goserver) (on your Ubuntu host.) 

Using the "Single Application" mode seems to work best. Use the path to your Eclipse start script as the command when prompted.

The key drawback is that you'll lose your session each time your Mac goes to sleep. At this point, x2go will hang and you'll need to kill it and restart. The UI is a bit odd. Double-click the connection icon (ghost thing) to connect. If you reconnect, the window will be blank. Resize the window a bit to force a repaint. Some Eclipse UI gestures don't work (such as right-click to run as debug; the Run As command does not appear.) Still, at least this one does not crash within 30 seconds.

## Set up VNC -- Don't do this

(The Impala dev. docs suggest this, but it seems flakey.)

Start VNC server.  (Change the resolution to match your monitor screen. Allow about 60 vertical pixels for the VNC title bar.)
```
vncserver -geometry 2550x1540 :2
Type a new VNC password<Enter>
Verify a new VNC password<Enter>
Type n<Enter>
```

Note: 2 is the display number. You will need this number to connect from your VNC client to
      the server.

Connect from your local machine to the remote server via VNC. You need to install a VNC viewer for this. Use the following URL format to connect to VNC: [host]:[display number].

But, if you use the MAC follow [these instructions](https://til.hashrocket.com/posts/69cbe9b2c3-how-to-use-the-hidden-vnc-client-in-mac-osx) and use [host]:[port number]. Using the display number will cause connect failures. *Caveat:* turns out the Mac VNC client is pretty flakey. Some gestures in Eclipse, and running tests, causes the client to disconnect.

I've had better luck with [TigerVNC](https://tigervnc.org). Go to the GitHub release page, then expand Assets. Choose the ".dmg" package. The installer is, shall we say, rudimentary. Open the .dmg and copy the program to your Applications folder. You must start it a couple of times before it actually works.

When you first start the XFCE session, it will prompt you whether you want to start a default config or an empty panel. Choose to start with a default config.

Tweak the XFCE GUI settings.

* Go to Applications &rarr; Settings &rarr; Appearance
* Go to Fonts tab
  * Tick "Enable anti-aliasing"
  * Untick "Custom DPI setting" and tick it back "Custom DPI setting"
  * Tick "Enable anti-aliasing" (seems to get reset above)
* Go to Applications &rarr; Settings &rarr; Window Manager
* Go to Keyboard tab
  * Clear all keyboard shortcuts (there is a bug in XFCE)

## Set up the Impala Build

Start with [this guide](https://cwiki.apache.org/confluence/display/IMPALA/Bootstrapping+an+Impala+Development+Environment+From+Scratch).

Beware: running `bin/bootstrap_development.sh.` will take over an hour, but, fortunately, you don't have to do it very often. Most of the work involves setting up a Hadoop "mini-cluster" with all the required components and test data. You'll want to leave that running.