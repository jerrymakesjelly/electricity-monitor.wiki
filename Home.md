# Electricity Monitor Wiki

### Catalog
* [Daemon Mode](#daemon-mode)
* [Uninstall Daemon Mode](#uninstall-daemon-mode)
* [Database Structure](#database-structure)

## Daemon Mode
Electricity Monitor will collect and record electricity data every 60 seconds and send you a report on weekends in daemon mode. I recommend that you use the daemon mode on a server, and suppose you're using a Linux operation system.

### 1. Install dependencies
```bash
pip3 install sqlalchemy matplotlib
```

### 2. Modify the configuration file
If you want to receive mails, the sender and the receivers must be specificed. For example:

```json
{
    "username":"2018003028",
    "password":"asimplepassword",
    "mail_sender":
    {
        "host":"smtp.sender.com",
        "port":465,
        "sender":"sender@sender.com",
        "password":"mailboxpassword"
    },
    "dormitory_list":[
        {
            "partment":"学六楼",
            "floor":"6",
            "dormitory":"6-666",
            "mail_receiver":[
                "receiver@receiver.com"
            ]
        }
    ]
}
```

* *mail_sender*: The information of the mailbox which sends mails. I suggest you sign up a new mailbox as your sending email address.

  - *host*: The address of the SMTP server for sending mail. If you don't know the address of the SMTP server, please read the help documentation of the email service provider.
  - *port*: The connection port of the SMTP server. Note that the script uses SSL connection.
  - *sender*: An email address for sending mails.
  - *password*: The password of the email address.

* *mail_receiver*: A list of email addresses to receive the reports.

### 3. Send a Test Email
```bash
python3 run.py --send-test-mail
```

### 4. Create Database
```bash
python3 run.py --create-database
```

### 5. Set up Systemctl Service
First, create a file and enter the following contents. Remember to replace the script path and the configuration file path to yours:

```bash
sudo vim /usr/lib/systemd/system/electricity-monitor.service
```

```ini
[Unit]
Description=Electricity Monitor Daemon Service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /root/electricity-monitor/run.py --daemon --conf=/root/electricity-monitor/elecmon.json
ExecStop=/usr/bin/kill $(/usr/bin/ps -aux | /usr/bin/grep '/usr/bin/python3 /root/electricity-monitor/run.py' | /usr/bin/awk '{print $2}')
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
```

And then start the service:

```bash
sudo systemctl start electricity-monitor
```

After that, we should check the status:

```bash
sudo systemctl status electricity-monitor
```

Finally, if you want to start the service on boot, enter the following command:

```bash
sudo systemctl enable electricity-monitor
```

## Uninstall Daemon Mode
```bash
sudo systemctl stop electricity-monitor
sudo systemctl disable electricity-monior
rm -f /usr/lib/systemd/system/electricity-monitor.service
```

## Database Structure
The database is stored in *./database/record.db*. It has only one table named *data_point*.

The data table structure and the field types are shown below. The primary key is *time*.


| id      | dormitoryName | time                   | hour    | phone     | model     | vTotal | price | iTotal | freeEnd | cosTotal | pTotal | surplus | totalActiveDisp |
| ------- | ------------- | ---------------------- | ------- | --------- | --------- | ------ | ----- | ------ | ------- | -------- | ------ | ------- | --------------- |
| Integer | String(8)     | DateTime (Primary Key) | Integer | String(8) | String(8) | Float  | Float | Float  | Float   | Float    | Float  | Float   | Float           | 

Description:

* *id*: Number of the data point.
* *dormitoryName*: Dormitory name.
* *time*: Recording time of the data point.
* *hour*: Recording hour.
* *phone*: Phone number of the power management.
* *model*: I'm still guessing.
* *vTotal*: Voltage.
* *price*: Power unit price(CNY/kWh).
* *iTotal*: Current.
* *freeEnd*: Free electricity remaining.
* *cosTotal*: Power factor.
* *pTotal*: Power.
* *surplus*: Non-free electricity remaining.
* *totalActiveDisp*: Used electricity on the electric meter.
