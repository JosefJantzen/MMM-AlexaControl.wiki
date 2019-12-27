Here is an example configuration for the MMM-AlexaControl module. I think then it's easier to understand. You can skip to the parts you don't understand.
## Content
[Installation]()<br>
[Configuration]()

### Installation
1. Open a new terminal.
2. Navigate to your modules folder:
````bash
cd ~/MagicMirror/modules
````
3. Clone this repository:
````bash
git clone https://github.com/JoChef2/MMM-AlexaControl.git
````
4. Navigate into the module folder:
````bash
cd ~/MMM-AlexaControl
````
5. Install the necessary node modules. This step could use a few minutes.
````bash
npm install
````
6. Configure the module in your config file. For that use the next part.

### Configuration
1. Open the config file e.g. with Geany. You find the config file in your MagicMirror folder inside the config folder.
2. Copy the following part into your config inside the modules array:
````js
    {
        module: 'MMM-AlexaControl',
        position: 'middle_center',
        config:{
            image: true,
            pm2ProcessName: "mm",
            monitorToggle: true,
            vcgencmd: true
        }
    }
````
3. You need to define the position also if you don't use the image.
4. If you want to use the image set `image` to `true`. If not set it to `false`.
5. If you want to restart your mirror with Alexa you have to define the `pm2ProcessName`. If you don't configured PM2 at the time you can use [this](https://github.com/MichMich/MagicMirror/wiki/Auto-Starting-MagicMirror) tutorial.
6. If you want to turn only your monitor on an off with Alexa you have to set `monitorToggle` to true and do the next steps. If not set it to `false` and skip to step seven. <br>
   1. There are two different commands to toggle the monitor. For me only one worked. So you have to test them.
   2. Open a SSH connection to this because if the monitor is black you can't turn it on.
   3. Run the following command: `vcgencmd display_power 0`<br>
      a. If it works run the command: `vcgencmd display_power 1 ` to turn the monitor on and set `vcgencmd` to true. Then skip to step seven. <br>
      b. If it not works run the command : ` tvservice --off` <br>
      c. If that works run the command: `tvservice --preferred` to turn the monitor on and set `vcgencmd` to false. Then skip to step seven. <br>
      d. If both commands doesn't work for you you should search for working commands. If you find one you can create an issues and I will add the command. <br>
7.