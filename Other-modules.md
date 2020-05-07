Here are examples for a lot of modules. <br>

It's very easy to use the examples. You have to do only two things after you copied the examples in your config.
1. Set the Name of the device
2. Change the Port. You should beginn with port 11100 and count for every device up. Or if you changed the `startPort` begin 1000 over your `startPort`.
3. (optional) Create routines in your Alexa app. That's often very helpful if you don't want to say turn on or off or you want so switch more then one device with one voice command.

## Modules
[MMM-CalendarExt2](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#mmm-calendarext2) <br>
[MMM-pages](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#mmm-pages) <br>
[MMM-Podcast2](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#mmm-podcast2) <br>
[MMM-SleepWake](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#mmm-sleepwake) <br>

### [MMM-CalendarExt2](https://github.com/eouia/MMM-CalendarExt2)
There are four possible device types:
1. [Next scene](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#next-scene) <br>
2. [Previous scene](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#previous-scene) <br>
3. [Specific scene](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#specific-scene) <br>
4. [Switch between scenes](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#switch-between-scenes) <br>
5. [MMM-Pages with MMM-CalendarExt2](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#mmm-pages-with-mmm-calendarext2)<br>

#### Next scene
````js
notifications:[
    {
        name: 'Next calendar scene',
        port: <Your Port>,
        OnOff: false,
        notification: ["CALEXT2_SCENE_NEXT", 'null']
    }
]
````

#### Previous scene
````js
notifications:[
    {
        name: 'Previous calendar scene',
        port: <Your Port>,
        OnOff: false,
        notification: ["CALEXT2_SCENE_PREVIOUS", 'null']
    }
]
````

#### Specific scene
You can change the scene with the [name](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#2-name) of the scene or the [id](https://github.com/JoChef2/MMM-AlexaControl/wiki/Other-modules#1-id).

##### 1. ID: 
The ids begin with 0. You have to set the id you want.
````js
notifications:[
    {
        name: '<Your Name>',
        port: <Your Port>,
        OnOff: false,
        notification: ["CALEXT2_SCENE_CHANGE", {type:"id", key:<Your scene id>}]
    }
]
````

##### 2. Name: 
You have to set the name of the scene you want to change.
````js
notifications:[
    {
        name: '<Your Name>',
        port: <Your Port>,
        OnOff: false,
        notification: ["CALEXT2_SCENE_CHANGE", {type:"name", key:"<Your scene name>"}]
    }
]
````
#### Switch between scenes
You can switch between two scenes like this: <br>
Currently scene 1 is shown. When you say "Alexa turn on scene 2", scene 2 is shown. Then you say "Alexa turn off scene 2", scene 1 is shown. <br>
To configure that first you have to set the types for the scenes. The first array is on and the second off. Then you can set the name or id.
````js
notifications: [
    {
        name: '<Your Name>',
        port: <Your Port>,
        OnOff: true,
        notification: [
            ["CALEXT2_SCENE_CHANGE", "{type:"<The type></The>", key:"<Your scene name or id>"}"],
            ["CALEXT2_SCENE_CHANGE", {type:"<The type></The>", key:"<Your scene name or id>"}]
        ]
    }
]
````
#### MMM-Pages with MMM-CalendarExt2
If you want to use [MMM-CalendarExt2](https://github.com/eouia/MMM-CalendarExt2) with [MMM-Pages](https://github.com/edward-shen/MMM-pages) you have to add some things to the config of [MMM-CalendarExt2](https://github.com/eouia/MMM-CalendarExt2). I found them [here](https://github.com/eouia/MMM-CalendarExt2/wiki/Tip:-Sync-with-MMM-Pages.) and [here](https://github.com/eouia/MMM-CalendarExt2/wiki/3.-Usage#user-defined-notification-trigger). I think the first one has everybody who uses both modules, but the second one is also necessary if you want to change the page with my module. So here is the full notification array you have to add to the [MMM-CalendarExt2](https://github.com/eouia/MMM-CalendarExt2) config:
````js
notifications: {
    "PAGE_INCREMENT": {
        exec: "sceneNext",
    },
    "PAGE_DECREMENT": {
        exec: "scenePrevious",
    },
    "PAGE_CHANGED": {
        exec: "changeSceneById",
        payload: (payload) => {
            return payload
        }
    }
},
````
**Note:** You need for every page a scene like it's described on the [first page](https://github.com/eouia/MMM-CalendarExt2/wiki/Tip:-Sync-with-MMM-Pages.).

### [MMM-pages](https://github.com/edward-shen/MMM-pages)
You have to do only one thing to integrate this module. Set the number of pages you have in the config like this: `pages: 3`. Then the module will create a device for every page. If you want to show the next or previous page you should use the following devices.

#### Next page
````js
notifications:[
    {
        name: 'Next page',
        port: <Your Port>,
        OnOff: false,
        notification: ["PAGE_INCREMENT", 'payload']
    }
]
````
#### Previous page
````js
notifications:[
    {
        name: 'Previous page',
        port: <Your Port>,
        OnOff: false,
        notification: ["PAGE_DECREMENT", 'payload']
    }
]
````

### [MMM-Podcast2](https://github.com/Ax-LED/MMM-Podcast2)
With my module you can use MMM-Podcast2 without MMM-Remote-Control. You have to set a notification like this:
````js
notifications:[
    {
        name: '<Your Name>',
        port: <Your Port>,
        OnOff: false,
        notification: ["BUTTON_PRESSED_LONG", 'payload']
    }
]
````
***Note:*** This module doesn't need `OnOff` because it looks itself if a video is currently playing.

### [MMM-SleepWake](https://github.com/sdetweil/MMM-SleepWake)
You have to do only one thing to integrate this module: Set the option vcgencmd to hide like this: `vcgencmd: "hide"`