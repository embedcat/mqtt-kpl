```bash
cd /root/mqtt-kpl
python3 -m venv venv
venv/bin/python -m pip install -r requirements.txt
install -m 0644 mqtt-kpl.service /etc/systemd/system/mqtt-kpl.service
systemctl daemon-reload
systemctl enable --now mqtt-kpl.service
systemctl status mqtt-kpl.service
```
