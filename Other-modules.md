Here are examples for a lot of modules. <br><br>

It's very easy to use the examples. You have to do only two things after you copied the examples in you config.
1. Set the Name of the devices
2. Change the Port. You should beginn with port 12000 and count for every devices up. Or if you changed the `startPort` begin 1000 over the `startPort`.

## Modules
[MMM-pages]() <br>
[MMM-Podcast2]() <br>
[MMM-SleepWake]() <br>

### [MMM-pages](https://github.com/edward-shen/MMM-pages)
You have to do only one thing to integrate this module. Set the number of pages you have in the config like this: `pages: 3`

### [MMM-Podcast2](https://github.com/Ax-LED/MMM-Podcast2)
With my module you can use MMM-Podcast2 without MMM-Remote-Control. You have to set a notification like this:
````js
notifications:[
    {
        name: '<Your Name>',
        port: <Your Port>,
        OnOff: false,
        notification: ["BUTTON_PRESSED_LONG", "action"]
    }
]
````
***Note:*** This module doesn't need `OnOff` because it looks itself if a video is currently playing. Anyway I send the state in the payload with `"action"`.

### [MMM-SleepWake](https://github.com/sdetweil/MMM-SleepWake)
You have to do only one thing to integrate this module: Set the option vcgencmd to hide like this: `vcgencmd: "hide"`