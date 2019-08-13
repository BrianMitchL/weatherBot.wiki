weatherBot can be configured to run as a systemd service on supported Linux systems.

The following is a basic example, but for a **more secure** installation, you will want to configure the service to run under its own user and store the tokens and secrets in a directory that is not world readable.

## Example

1. Make sure a supported version of Python is installed on the system.

```sh
python3 -V
```

2. Clone the repository.

```sh
git clone https://github.com/BrianMitchL/weatherBot.git
```

3. Install dependencies.

```sh
# in the weatherBot directory
pip3 install -r requirements.txt
```

4. Configure the bot
  - Enter tokens/secrets into `keys.py`
  - Customize strings in `string.yml`
  - Configure `weatherBot.conf`

5. Create the systemd service. Make sure this is owned by `root`.

```sh
sudo touch /etc/systemd/system/weatherBot.service
```

Edit the service to contain the following

```ini
[Unit]
Description=weatherBot

[Service]
Type=simple
WorkingDirectory=/path/to/weatherBot/GitHub/clone
ExecStart=/usr/bin/python3 weatherBot.py weatherBot.conf
# restart the service if it crashes (watch out for rate limiting and repeated crashing)
# Restart=always

[Install]
WantedBy=multi-user.target
```

6. Enable and start the service.

```sh
# start the service at boot
sudo systemctl enable weatherBot.service
# start the service
sudo systemctl start weatherBot.service
```

### Tips

You can check the status by running

```sh
sudo systemctl status weatherBot.service
```

If changes are made to the `weatherBot.service` file, you will need to reload the service for changes to take effect.

```sh
sudo systemctl daemon-reload
```