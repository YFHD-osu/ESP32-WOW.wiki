## Introduction
This project uses ESP32 to setup a web server and handle WOL request from browsers. \
The main purpose is to make up for the routers that doesn't have ``wake on lan`` or ``arp keep alive`` functions. \
Last but not least, uses ESP32 to handle web server is a very low power method. So you won't need to worry about the pricey bills.

## Security
We use AES-256 encryption to generate login token. \
And ESP32 will combine ``<Client IP>:<Username>:<Password>`` as plain text. \
This encrtpyion can make sure token is different for each device even using same username and password. \
So, if someone stole your token and trying to login with his computer, the request will be reject. \
Also, ESP32 will perform a restart every one hour by default. \
Then it will automactically generate a random AES key to logout every device every startup.