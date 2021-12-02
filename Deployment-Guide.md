Discussion Questions Did you deploy last Trimester? Yes, on the Pi Any success stories? no Do you understand need for deployment?
What do you need to get started? A RPI and a computer AWS or RPi? Pi How frequently do you plan to update your deployment? Every week on Friday at 9pm Do you plan to deploy from multiple branches or forks? Multiple forks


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

