**Step 1:** Install Node. [Install guide](https://nodejs.org/en/download/package-manager/)

**Step 2:** Install Git

**Step 3:** 

```bash
# Redirect requests to port 80 to 3000
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3000

# Install node process manager
npm install -g pm2

git clone https://github.com/uscensusbureau/citysdk.git
cd citysdk

# Install dependencies
npm install

# Execute build process
gulp

# Use pm2 to start the Node app
pm2 start ~/citysdk/node-api/build/api/citysdk.service.js
```