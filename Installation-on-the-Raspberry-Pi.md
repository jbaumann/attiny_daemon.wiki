# Prerequisites

# Installation as a Daemon

## The very short version

Put the daemon files into a directory. The unit file references **/opt/attiny_daemon**, so either use this or change the unit file. Install the unit as a system service, enable and start it. Check logs.

## The short version

1. Download the files in the **daemon** sub directory to your Raspberry Pi.
2. Create a directory **/opt/attiny_daemon/** as the user **pi**: `mkdir /opt/attiny_daemon`
3. Place everything in the directory **/opt/attiny_daemon** as the user **pi**.
4. Change the execution flag of the daemon: `chmod +x /opt/attiny_daemon/attiny_daemon.py`
5. Review the entries in the configuration file attiny_daemon.cfg.
6. Copy, as superuser, the service file to **/etc/systemd/system/**: `sudo cp attiny_daemon.service /etc/systemd/system/`
7. Enable the service: `sudo systemctl enable attiny_daemon`
8. Check the result: `sudo systemctl status attiny_daemon` 
9. Start the service: `sudo systemctl start attiny_daemon
10. Check the log for irregularities: `journalctl -r -u attiny_daemon`
11. Every **sleeptime** seconds the daemon should write a log entry

## The long version (or, what is a unit file?)
Writing a daemon today is simple work, all the heavy lifting is done by our trusty systemd (which today is prevalent on most Linux systems).

### The unit description
Systemd takes a description file for a service (called a unit) that contains all necessary information for starting, restarting and stopping the service and uses this to guarantee that the service is run according to our wishes.

Our unit file describes a very simple service that should be started very early after booting, but only after e.g., the syslog becomes available. So we start our description of the service with the name, the default dependencies (none), when to start (after the sysinit.target has been reached).

~~~~
[Unit]
Description=ATTiny UPS Daemon
DefaultDependencies=no
After=sysinit.target
StartLimitIntervalSec=0
~~~~

The final line is pretty important for our use case. Normally, when a service fails and systemd tries to restart it, it uses start rate limiting to ensure that the system is not overload by it trying to restart a service. But when the rate limit is exceeded, the service is no longer restarted at all. And this behavior can be turned off by setting the value of `StartLimitIntervalSec` to the value 0.

### The service description

The service description contains the specifics of how to start our service. The service type we choose is **simple**, which means that the service is available simply after starting the executable referenced after `ExecStart`.

The next step is to define the restart characteristics for our service. We want to restart always (even if the daemon exits without a set return code) and want it to restart after one second pause.

And finally we want the daemon to run as user **pi**.

~~~~
[Service]
Type=simple
ExecStart=/opt/attiny_daemon/attiny_daemon.py
Restart=always
RestartSec=1
User=pi
~~~~

### The installation description

Until now we have described the prerequisites for and the specifics of the service. But until now we do not define that systemd should actually start the service at all. This is done by the last part of our service definition that states that we want the service to be started by the sysinit.target. This is used by systemd when we enable as service to decide when and how to start it.

~~~~
[Install]
WantedBy=sysinit.target
~~~~

And this is it. Naturally, systemd offers a lot more flexibility and complexity than shown here, but as shown it can be very simple to define a service with it and thus a system daemon for Linux.

You still need to execute the commands given before, but now it should be clear what happens behind the scenes.