# Introduction
Test scheduler is a systemd service on swProd00.

# Location
Test scheduler repo is located at `/home/webappuser/evan/repos/testScheduler`

# Installation
Follow these steps to create a systemd service for the test scheduler.

1. Create a symbolic link
    > `$ sudo ln -s /home/webappuser/evan/repos/testScheduler/main.py /usr/local/bin/testScheduler`
2. Make the scheduler executable
    > `$ sudo chmod +x /home/webappuser/evan/repos/testScheduler/main.py`
3. Copy the service unit (.service) file to the following locations. The file describes how systemd manages testScheduler as a service. [More on Unit Files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
    > `$ sudo cp /home/webappuser/evan/repos/testScheduler/testScheduler.service /lib/systemd/system/`

    > `$ sudo cp /home/webappuser/evan/repos/testScheduler/testScheduler.service /etc/systemd/system/`
4. Change the service file permission
    > `$ sudo chmod 644 /etc/systemd/system/testScheduler.service`

# Service commands
* Start
  > `$ sudo systemctl start testScheduler`
* Restart
  > `$ sudo systemctl restart testScheduler`
* Stop
  > `$ sudo systemctl stop testScheduler`
* Status
  > `$ sudo systemctl status testScheduler`
* Make sure the service starts after system reboot
  > `$ sudo systemctl enable testScheduler`

# Auto-Start on Boot 
* Enable the server on boot
  > `$ sudo systemctl enable testScheduler`

# Service log
* Check the log
  > `$ sudo journalctl -u testScheduler.service`

  > `$ sudo journalctl -f -u testScheduler.service`

# Troubleshoot
* If the test scheduler service doesn't start after installation, make sure the location of the python3 is right in `/home/webappuser/evan/repos/testScheduler/testScheduler.service`. Follow step 3 and 4 in Installation. daemon-reload may be need as well.
To check the python3 location on swProd00
1. `$ ssh swProd00`
2. `$ type python3`

* After updating an unit file, daemon may need to reloaded
  > `$ sudo systemctl daemon-reload`
