### To setup sish using systemd, complete the steps as follows:

1. Setup the user that will be running sish:

    ```bash
    # Add the user
    useradd -d /srv/sish -m sish

    # Login as the user
    su sish

    # Jump into the home folder for the user
    cd /srv/sish

    # Create the directory to store public keys
    # Place your public keys here!
    mkdir pubkeys sish

    # Download sish
    curl -L "https://github.com/antoniomika/sish/releases/download/v2.0.0/sish-2.0.0.$(uname | tr '[:upper:]' '[:lower:]')-$((uname -m | grep -q armv8 && echo arm64) || (uname -m | grep -q aarch64 && echo arm64) || (uname -m | grep -q arm && echo armv6) || echo amd64).tar.gz" | tar -xzC /srv/sish/sish --strip-components=1

    # Or build sish from source
    git clone https://github.com/antoniomika/sish.git sish
    go build .

    # switch back to the root user
    exit
    ```

2. Setup the unit file at `/etc/systemd/system/sish.service`:

    ```ini
    [Unit]
    Description=sish

    [Service]
    ExecStart=/srv/sish/sish/sish \
        --ssh-address=:1234 \
        --http-address=localhost:2345 \
        --authentication-keys-directory=/srv/sish/pubkeys \
        -d sish.example.com \
        --http-port-override=80 \
        --bind-random-subdomains=false
    WorkingDirectory=/srv/sish/sish
    User=sish
    Group=sish
    Restart=on-failure
    RestartSec=5s
    ProtectSystem=strict
    PrivateTmp=true
    PrivateDevices=true
    ProtectKernelTunables=true
    ProtectKernelModules=true
    ProtectControlGroups=true

    [Install]
    WantedBy=multi-user.target
    ```

3. Start the sish service

    ```bash
    systemctl start sish
    ```

4. Check service status

    ```bash
    systemctl status sish
    ```