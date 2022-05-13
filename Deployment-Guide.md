**Deployment Guide by Nolan Platt**


1: **CD into /:** cd .../   

2: **Delete old directory**: **sudo rm -rf AP-CSA-T3

3: **Clone GitHub repository:** git clone https://github.com/rpeddakama/AP-CSA-T3/

4: **CD into code directory:** cd AP-CSA-T3

5: **Build Maven process:** mvn build

6: **Start pm2 (no-end):** pm2 start (java -jar build/AP-CSA-T3.jar) 

7: **Log pm2 process indefinitely:** pm2 logs 0 --lines 1000
