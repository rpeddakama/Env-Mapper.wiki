**Deployment Guide by Nolan Platt**


**CD into /:** cd .../   

**Delete old directory: **sudo rm -rf AP-CSA-T3

**Clone GitHub repository:** git clone https://github.com/rpeddakama/AP-CSA-T3/

**CD into code directory:** cd AP-CSA-T3

**Build Maven process:** mvn build

**Start pm2 (no-end):** pm2 start (java -jar build/AP-CSA-T3.jar) 

**Log pm2 process indefinitely:** pm2 logs 0 --lines 1000
