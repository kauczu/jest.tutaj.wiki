    #!/bin/bash
    
    git pull
    pm2 stop app/src/server.js
    npm install
    pm2 start app/src/server.js