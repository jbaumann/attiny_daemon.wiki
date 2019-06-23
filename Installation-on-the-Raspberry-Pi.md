# The very short version
Put the daemon files into a directory. The unit file references **/opt/attiny_daemon**, so either use this or change the unit file. Install the unit as a system service, enable and start it. Check logs.

# The short version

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

## Long version

