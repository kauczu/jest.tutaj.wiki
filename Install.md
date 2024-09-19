    $ git clone https://github.com/kauczu/jest.tutaj.git
    $ cd jest.tutaj
    $ cp .env.template .env
    $ npm install
    $ npm start
    
    # Install pm2
    $ npm install -g pm2
    $ pm2 start app/src/server.js
    $ pm2 save
    $ pm2 startup

