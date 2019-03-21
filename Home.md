Homebridge-installation on Raspberry Pi

There are many resources that describe a Homebridge installation on Raspberry Pi, but I nevertheless had a lot of trouble getting things running smoothly, so this Wiki describes my process.

# Main sources:

[Main Homebridge site nfarina](https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi#running-homebridge-on-bootup-systemd)

[Homebridge start on boot](https://gist.github.com/johannrichard/0ad0de1feb6adb9eb61a/)

[Check your config.json](https://jsonlint.com)

[Support for Particle Photon](https://github.com/krvarma/homebridge-particle)

# Installation

Install Homebridge as described on the first web site.

On one occasion, Homebridge was installed in /usr/local/bin/homebridge, on another in /opt/node/bin

This is a different directory than what is discussed in most of the online documentation and therefore caused some problems when I wanted to run Homebridge on boot.

To run HomeBridge I had to use the following command:

    node homebridge

Note that the node version mentioned in the first web site is already quite old. I followed the link and found a way to install the latest version of node.

To run 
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

Check the Homebridge status

    sudo systemctl status homebridge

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

## Homebridge-hue - plugin for Philips Hue non-supported lights and accessories

If you connect a non-Hue light or accessory to your Hue bridge, this device is not shown in the Apple Home app. This instruction describes how to get these devices working. I finally managed to get it working but I found the instructions on the homebridge-hue site lacking in detail and clarity. The process is a bit tedious, but it does work in the end.

In this instruction I will initially show how to get a not-supported device working. Later on I will show how to also include the Xiaomi Mi devices working (using a bridge from Dresden Elektronik Raspbee Zigbee gateway ([https://www.dresden-elektronik.de/raspbee/](https://www.dresden-elektronik.de/raspbee/).

Resources:

[https://github.com/ebaauw/homebridge-hue](https://github.com/ebaauw/homebridge-hue)

[https://developers.meethue.com/documentation/getting-started](https://developers.meethue.com/documentation/getting-started)

Install homebridge-hue

    npm install -g homebridge-hue

On the homebridge-hue site you will find instructions how to update config.json as below:

    "platforms": [
        {
          "platform": "Hue",
          "users": {
            "001788FFFExxxxxx": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", 
            "001788FFFEyyyyyy": "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
          },
          "lights": true
        }
      ] 

Here you see entries fro two different Hue bridges. It is said that you can also use the old V1 bridge, which is not Homekit compatible, but I have not yet tried this. I have used the square V2 bridge.

The config.json entry shown above will expose all non-compatible lights and accessories through homebridge. All compatible devices are exposed through the direct bridge connection with Homekit.

We need to replace "001788FFFExxxxxx" with the bridge ID. This ID you can find with you phone's Hue app. Click on Settings, Hue Bridges, then choose the bridge you want to connect. Then click in the _Information_ icon and hen you see the bridge ID. Enter this bridge ID in the config.json.

Now you are halfway. Next we need to find the secret key, "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx". This is a bit more cumbersome (or at least I have not found an easier way yet).

First you need to find the IP address of your Hue bridge. There are several methods indicated on the web, but it's easiest by using your phone's Hue app as described above. You can also enter

    https://discovery.meethue.com

Into your browser. This should give you the IP address. In the following we will assume that your Bridge's IP address is 10.0.1.14.

Now enter the following address in your browser. make sure to use the correct IP address for your situation:

    http://<bridge ip address>/api

Enter the following text into the Message Body:

    {"devicetype":"my_hue_app#iphone Peter"}

Now first press the round button on your Hue bridge, then immediately click the POST button. You should get a result like this:

    [
    	{
    		"success": {
    			"username": "4nNESoG8p7O5Z0zruWwfelzOP8rhf-HgtT549"
    		}
    	}
    ]

The text between the ""is the user name you need to enter into the config.json file.

make sure the json syntax is correct. If you only have one Hues bridge, the line with the user name should not end with a ",".

Once done, start up homebridge and then you should have access to all non-Homekit compatible devices connected to your Hue bridge.

## Xiaomi Bluetooth temperature and humidity sensor

[https://github.com/hannseman/homebridge-mi-hygrothermograph#readme](https://github.com/hannseman/homebridge-mi-hygrothermograph#readme)
[https://github.com/noble/noble#running-without-rootsudo](https://github.com/noble/noble#running-without-rootsudo)


## Xiaomi Bluetooth Flower care sensor

[https://www.npmjs.com/package/homebridge-mi-flower-care](https://www.npmjs.com/package/homebridge-mi-flower-care)
[https://github.com/honkmaster/homebridge-mi-flower-care](https://github.com/honkmaster/homebridge-mi-flower-care)

    sudo bluetoothctl
    [bluetooth]# devices

This command will list all devices discovered. The Flower Care device is marked Flower car. Copy the MAC address and paste it into the configuration file. 

    exit

leave bluetoothclt

Alternatively, use:

    sudo hcitool lescan

## Xiaomi Aqara plugin

Resources:

[https://github.com/renssies/homebridge-mi-aqara/blob/master/README.md](https://github.com/renssies/homebridge-mi-aqara/blob/master/README.md)
[https://www.reddit.com/r/homebridge/comments/7po8q1/adding_new_sensor_to_xiaomi_gateway_homebridge/](https://www.reddit.com/r/homebridge/comments/7po8q1/adding_new_sensor_to_xiaomi_gateway_homebridge/)

Set the MAC address all to lower case.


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