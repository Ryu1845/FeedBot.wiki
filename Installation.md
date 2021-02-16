# Short version
Copy this in your terminal
```bash
git clone https://github.com/Ryu1845/FeedBot.git
sudo mkdir -p /opt/
sudo mv FeedBot /opt/feedbot
cd /opt/feedbot
virtualenv venv
source ./venv/bin/activate
pip install -r requirements.txt
sudo cp feedbot.timer /etc/systemd/system/
sudo cp feedbot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable feedbot.timer --now
```