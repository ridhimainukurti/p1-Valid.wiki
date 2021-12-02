Raspberry Pi - Setting Up Java Web

Installing necessary packages:
- [ ] sudo apt update & sudo apt upgrade
- [ ] sudo apt install default-jre default-jdk maven

Cloning repository:
- [ ] cd → cd ~ → navigate to home directory
- [ ] git clone https://github.com/ridhimainukurti/valid.git
- [ ] cd valid
- [ ] sudo mvn spring-boot:run
- [ ] Testing the localhost browser:localhost:8080

Creating Web
- [ ] cd /etc/systemd/system/
- [ ] sudo valid.service
- [ ] sudo systemctl start valid
- [ ] sudo systemctl status valid
- [ ] cd /etc/nginx/sites-available
- [ ] sudo ln -s /etc/nginx/sites-available/AllHailTheHolyScrumMaster /etc/nginx/sites-enabled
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

Discussion Questions:
Last trimester, Risa deployed on her Pi. Last year in CSP, she has been very successful but this year in CSA, she has been running into some b=problems regarding spring boot and the service/jar files. She has been reaching out to Grace Le and Chris Rubin for help. In order to begin deployment, a raspberry pi is necessary. This trimester, we are planning on updating the deployment every Friday at 9 pm for the website to be fully up to date. We are also planning on deploying from forks. 
