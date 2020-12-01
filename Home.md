Welcome to the R3C0Nizer wiki!

# Prerequisites :1234: 

All the prerequisites will be installed automatically after running prerequisites.sh but in case of python not work well blc and sublister gives weird output I recommend run it twice and read if any error occurs. 
- Golang
- python python3
- chromium
- docker
- docker-compose

# Notes :writing_hand:

* Always enter the domain like a target.xyz  
* All outputs can be found in your home_directory/reconizer/target.xyz folder
* You can run any module at any time you wish to do but for every target, you should complete the subdomain enumeration first (not applicable for 101 Scan).
* Recommended: Update and upgrade your operating system.
* Optional: Add API keys in the config of subfinder and findomain for tweaking performance.
* Port scanner scan for specific ports and does not scan 80 and 443 so if the IP only contains these two ports then the result will not be produced for the IP. You can change this to a full scan by removing those mentioned ports in portscan.sh
* Recursive scan is implemented in feroxbuster with a depth of 3 on all alive subdomains.
* Do not look for Nmap and Naabu rust scan do the best.
* Used feroxbuster instead of ffuf,wfuzz because feroxbuster is faster.

# Notification Feature :dizzy:
Added Telegram notification to notify completion of 101 Scan in a domain.
* For this remove # from line 612 to 616 from src/101scan.sh 
* Copy .tgcreds from R3C0Nizer to home_directory/reconizer/.tgcreds
* Create a private telegram channel and create a bot using @botfather (https://telegram.me/botfather) copy token and paste in .tgcreds 
* Add the bot to telegram channel set privilege as an admin.
* Use /start to start bot inside the channel.
* `sudo apt-get install jq`
* `curl -s -X POST https://api.telegram.org/bot<TOKEN>/getUpdates | jq .`
* This command will give chat id paste it in .tgcreds
* Run 101 scan and enjoy notification feature
      
# Authors and Thanks :sunglasses:

This script make use of tools developed by the following people/team
- https://github.com/tomnomnom
- https://github.com/epi052
- https://github.com/aboul3la
- https://github.com/OWASP
- https://github.com/Findomain
- https://github.com/v0re
- https://github.com/projectdiscovery
- https://github.com/michenriksen
- https://github.com/devanshbatham
- https://github.com/1ndianl33t
- https://github.com/RustScan
- https://github.com/lc
- https://github.com/tillson
- https://github.com/stevenvachon
- https://github.com/sa7mon
- https://github.com/s0md3v