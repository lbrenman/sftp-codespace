# SFTP In GitHub CodeSpace README

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/lbrenman/sftp-codespace)

* Spin up a blank codespace
*  Run an SFTP server in the Codespace
    ```bash
    # inside your Codespace terminal
    mkdir -p upload

    printf "foo:pass:1001:1001:upload\n" > users.conf

    docker run -d --name sftp \
    -p 3022:22 \
    -v "$PWD/upload:/home/foo/upload" \
    -v "$PWD/users.conf:/etc/sftp/users.conf:ro" \
    atmoz/sftp

    sftp -P 3022 foo@localhost   # password: pass
    ```
* Use ngrok to expose the SFTP server in new terminal
    ```bash
    sudo apt-get update -y && sudo apt-get install -y wget unzip
    wget -q https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.zip
    unzip -o ngrok-v3-stable-linux-amd64.zip


    ./ngrok config add-authtoken <YOUR_NGROK_TOKEN>

    ./ngrok tcp 3022 # See tcp://0.tcp.ngrok.io:12326 -> localhost:3022 and connect to 0.tcp.ngrok.io on port 12326 with username: foo and password: pass
    ```

* You should be able to stop the codespace and restart is using:
  * `docker container start sftp`
  * `sftp -P 3022 foo@localhost`   # password: pass
  * `./ngrok tcp 3022`

* When you connect you will be in the /uploads folder
* You can create folders under /uploads, for example /uploads/archive