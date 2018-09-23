Homebridge-installation on Raspberry Pi

There are many resources that describe a Homebridge installation on Raspberry Pi, but I nevertheless had a lot of trouble getting things running smoothly, so this Wiki describes my process.

# Main sources:

[Main Homebridge site nfarina](https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi#running-homebridge-on-bootup-systemd)

[Homebridge start on boot](https://gist.github.com/johannrichard/0ad0de1feb6adb9eb61a/)

[Check your config.json](https://jsonlint.com)

[Support for Particle Photon](https://github.com/krvarma/homebridge-particle)

# Installation

Install Homebridge as described on the first web site.

In my case, Homebridge was installed in /usr/local/bin/homebridge

This is a different directory than what is discussed in most of the online documentation and therefore caused some problems when I wanted to run Homebridge on boot.

Note that the node version mentioned in the first web site is already quite old. I followed the link and found a way to install the latest version of node.

You now need to configure the homebridge system by editing config.json:

    sudo nano /home/pi/.homebridge/config.json

You can find a lot of instructions on how to do this and it will depend on your system and the devices you are using.

In my case I wanted to use Homebridge with Particle Photon. I had a particular problem with getting temperature and humidity readings displayed correctly in the Home app.

First you need to install the particle plugin:

    sudo npm install -g homebridge-particle

This plugin only supports on/off switches and sensors for the moment.

This is the code I used in config.json:

    { 
         "accessory": "LibraryTemperature",
         "name": "Library Temperature",
         "deviceid": "012345678901234567890123",
         "type": "SENSOR",
         "sensorType": "temperature",
         "key": "temperature",
         "event_name": "Temperature Library",
         "split_character": ":"
     },

And this is the corresponding code I used on the Photon:

        Particle.publish("Temperature Library", "temperature=" + String(tempc) + "℃", 60, PRIVATE);

# Running Homebridge on boot

    sudo nano /etc/default/homebridge

Paste the following text:

    # Defaults / Configuration options for homebridge
    # The following settings tells homebridge where to find the config.json file and where to persist the data (i.e. pairing and others)
    HOMEBRIDGE_OPTS=-U /var/lib/homebridge
    
    # If you uncomment the following line, homebridge will log more 
    # You can display this via systemd's journalctl: journalctl -f -u homebridge
    # DEBUG=*

Create a new directory and copy some files:

    sudo mkdir /var/lib/homebridge
    sudo cp -r ~/.homebridge/persist /var/lib/homebridge
    sudo chown -R homebridge:homebridge /var/homebridge
    sudo chmod 777 -R /var/homebridge

    cd /etc/systemd/system
    sudo nano homebridge.service

Paste the following text:

    [Unit]
    Description=Node.js HomeKit Server
    After=syslog.target network-online.target
    
    [Service]
    Type=simple
    User=homebridge
    EnvironmentFile=/etc/default/homebridge
    # Adapt this to your specific setup (could be /usr/bin/homebridge)
    # See comments below for more information
    ExecStart=/opt/node/bin/homebridge $HOMEBRIDGE_OPTS
    #ExecStart=/opt/node/bin/homebridge
    Restart=on-failure
    RestartSec=10
    KillMode=process
    
    [Install]
    WantedBy=multi-user.target

Note that I had to change the path to the homebridge installation, compared to the instructions on the second web site.

    sudo useradd -M --system homebridge
    systemctl daemon-reload
    systemctl enable homebridge
    systemctl start homebridge

In case you need to update the config.json file, you now need to do this as follows:

    sudo nano /var/lib/homebridge/config.json

# Upgrade HomeBridge

    sudo npm update homebrigde -g

# Upgrade Node

Check current version

    node -v

Upgrade Node
    sudo apt-get install nodejs

Check new version

    node -v

# Troubleshooting

First stop Homebridge

    sudo systemctl stop homebridge

Start Homebridge manually

    /opt/node/bin/homebridge $HOMEBRIDGE_OPTS

# User interface

Source: [https://www.npmjs.com/package/homebridge-config-ui-x](https://www.npmjs.com/package/homebridge-config-ui-x)

In case you run Homebridge as a daemon, it is useful if you can interact with it. I therefore installed a graphical user interface, Homebridge Config UI X:

    sudo npm install -g --unsafe-perm homebridge-config-ui-x

You can access the interface via http://localhost:8080.

This UI is very practical as you can use it to update and check your config.json file upon save.

The default username is admin and the default password is admin.

You need to add this to your homebridge config.json file

    "platforms": [
        {
          "platform": "config",
          "name": "Config",
          "port": 8080,
          "sudo": false
        }
    ]

# Other interesting plugins

## Air quality

[Air Quality](https://www.npmjs.com/package/homebridge-air-quality)

    npm install -g homebridge-air-quality

Get your API key here:

[API Key](https://developer.airly.eu)

Find your latitude and longitude here:

[Latitude & longitude](https://mynasadata.larc.nasa.gov/latitudelongitude-finder/)

Note that the config.json code on the web site does not work. An Accessory name is required. Use this code instead:

    "accessories": [
        {
             "accessory":"AirQuality",
             "apikey":"YOUR_API_KEY",
             "latitude":"YOUR_LATITUDE",
             "longitude":"YOUR_LONGITUDE",
             "name":"Airly Air Quality",
             "pollingInterval":300,
             "showAirQualityIndex":true,
             "airQualityIndexName":"Air Quality",
             "showHumidity":true,
             "humidityName":"Humidity",
             "showTemperature":true,
             "temperatureName":"Temperature"
        }
    ]

Note: currently this plugin does not seem to work.