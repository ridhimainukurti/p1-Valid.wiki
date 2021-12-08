Raspberry Pi - Setting Up Java Web

Installing necessary packages:
- [ ] sudo apt update & sudo apt upgrade
- [ ] sudo apt install default-jre default-jdk maven

Cloning repository:
- [ ] cd → cd ~ → navigate to home directory
- [ ] git clone https://github.com/ridhimainukurti/valid.git
- [ ] cd p1-Valid
- [ ] sudo mvn spring-boot:run
- [ ] Testing the localhost browser:localhost:8080

Creating Web
- [ ] cd /etc/systemd/system/
- [ ] sudo nano p1-Valid.service
- [ ] sudo systemctl start p1-Valid
- [ ] sudo systemctl status p1-Valid
- [ ] cd /etc/nginx/sites-available
- [ ] sudo ln -s /etc/nginx/sites-available/p1-Valid /etc/nginx/sites-enabled
- [ ] sudo nginx -t
- [ ] sudo systemctl restart nginx

Freenom (domain name)
- [ ]  [Step by Step Guide](https://docs.google.com/document/d/1nODveWp0jBzj4ZpFLgWCWTOXzLAHAPUhAQYmZJ4LhyU/edit)  

Service File
- [ ] sudo nano /etc/systemd/system/valid.service
[Unit]
Description=Java
After=network.target

[Service]
User=pi
Restart=always
ExecStart=java -jar /home/pi/valid/target/csa-0.0.1-SNAPSHOT.jar

[Install]
WantedBy=multi-user.target 
Run and enable your service file

- [ ] sudo systemctl start valid
- [ ] systemctl status valid
- [ ] sudo systemctl enable valid

**Discussion Questions:**
**Deployment: Every Friday 9pm**
**Policy: All work must be pushed by Thursday night, 24 hours  before deployment in order to be in the most updated pull**