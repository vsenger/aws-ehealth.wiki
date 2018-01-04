(% style="text-align: center;" %)
[[image:philips hue.png||width="159" height="159"]](% style="color:#ffffff" %)~-~-~-~-~-~-~-~-~-~-~-~-~-~--[[image:beer_machine_gun_by_quark44-d7hu9xi.jpeg||width="213" height="180"]]-[[image:amazonecho.jpeg||width="236" height="236"]]


= Introduction =

You have three different IoT resources to optinally implement in your architecture and win extra points:

* **Philips Hue Lamps:** you can turn on / off or change the colors using public REST endpoints
* **Alexa**: you can trigger your architecture using voice command: "Alexa trigger the incredible cloud machine number X" and then she will trigger your endpoit / lambda.
* **Beer Machine**: you can integrate your architecture with the amazing beet machine to win beer codes! :)

== Philips Hue ==

[[image:philips hue.png||width="66" height="66" style="float:right"]]Philips Hue is a nice home / end-user device that enhances your light control experience (% id="result_box" lang="en" class="short_text" %)through the personal wireless lighting system. The lamps use Zigbee to communicate with the **Hue Bridge**, the gateway between lamps and your wifi network. The Philips Hue Lamps can be controlled using:

1. Android / iOS App
1. MeetHue: philips Hue Web site that allows you to control your lamps remotely
1. REST APIs: you can use REST APIs to control your lamps but you must be in the same network as Hue Bridge.

To create a gateway between local REST API's and AWS Cloud, we designed the following architeture:

1. You call the public HTTP endpoint and post a Philips Hue JSON
1. API Gateway endpoint triggers a Lambda Function
1. Lambda Function send AWS IoT MQTT message to a Greengrass running on a Raspberry Pi
1. Greengrass triggers a local Lambda function that controls Philips Hue inside the local network using REST APIs

(% style="text-align:center" %)
[[image:Screen Shot 2017-12-13 at 5.01.09 PM.png||width="698" height="264"]]

=== How to use ===

To control the lamps you must do a HTTP post to:

[[https:~~/~~/t7et7qr2x4.execute-api.us-east-1.amazonaws.com/prod/hue>>url:https://t7et7qr2x4.execute-api.us-east-1.amazonaws.com/prod||ng-href="https://t7et7qr2x4.execute-api.us-east-1.amazonaws.com/prod" rel="noopener noreferrer" target="_blank" class="ng-binding ng-scope"]]

The payload must be a JSON like this:

(% style="font-family:Courier New,Courier,monospace" %){
  "**lamp**": "1",
  "**command**" :
    {"**on**":true, "**sat**":254, "**bri**":254,"**hue**":0}
 }

**lamp:** 1, 2 or all

**on: **true or false

**sat: **color saturation, values between 0-254. 0 will be white, 254 full color

**bri:** brigthness, value from 0-254. 0 will be drak, 254 full brightness

**hue:** define the color, value from 0-65280.

=== Hue Color Codes ===

Hue color code uses [[CIE color space>>https://en.wikipedia.org/wiki/CIE_1931_color_space]] to quantify color points. To simplify we attached this color table, so you can you pre-definied color or try any number between 0-65280 to have different colors.

[[image:Screen Shot 2017-12-13 at 4.50.56 PM.png||width="293" height="211"]]

Now you can start playing with our lamps using Postman or writing code using your preferred programming language!

== Alexa to Trigger your Incredible Cloud Machine (ICM) ==

We created a voice command for Alexa that allows you to trigger the startup of your Incredible Cloud Machine. If you want to implement this IoT resource in your architecture, follow the steps:

1. You must create Lambda startup function to your ICM.
1. You must create a public HTTP endpoint using API Gateway and point to your Lambda function
1. You must add your group number and your the HTTP URL of your endpoint in this WIKI PAGE and ask to [[Vinicius>>https://phonetool.amazon.com/users/vsenger]] to configure your group.

Once you finish these steps, you can use this solution this way:

1. Go to Alexa and say "Alexa, trigger Incredible Machine number X" (each group will have a number)
1. Alexa will send this command to ifttt.org
1. ifttt.org will trigger a webook with your endpoint URL
1. API Gateway will call your lambda ICM startup function!

This is the architecture diagram:

(% style="text-align:center" %)
[[image:Screen Shot 2017-12-13 at 5.55.46 PM.png||width="951" height="207"]]

HAVE FUN!


== Beer Machine ==

(% style="text-align:center" %)
[[image:beer_machine_gun_by_quark44-d7hu9xi.jpeg||width="240" height="203"]]

=== How to Use ===

(1) You need to have reached the level when your team is ready to ask for a code (as you, we don't know yet where this point is)

(2) You need to call the API to get a code
(% style="font-family:Courier New,Courier,monospace; font-size:14px" %)https:~/~/r3gshsud1e.execute-api.us-east-1.amazonaws.com/prod/generatecode

The payload for the POST must be
(% style="font-family:Courier New,Courier,monospace" %){

(% style="font-family:Courier New,Courier,monospace" %)    "UserId": <<the code for your group>>,
    "APIEndpoint": <<the API that Advanced Beer Service will call when you consume your first beer>>
    "APIInvokePath" : <<the path that you defined for the resource>>
}

About the properties:

* AccessCode: It is the code for your group is the same code on your bit.ly URL. For example, if the bit.ly URL for your group is http:~/~/bit.ly/2G7xkw34, your access code will be "2G7xkw34"
* APIEndpoint:  The API that you will create must be open (no authentication). Use a POST method on the root resource ("/")
* APIInvokePath: the path for the prod environment of your callback API
** For example, if your API Gateway Invoke URL is https:~/~/s7xs72kfs8.execute-api.us-east-1.amazonaws.com/prod
*** APIEndpoint will be "s7xs72kfs8.execute-api.us-east-1.amazonaws.com", and
*** APIInvokePath will be "prod"

The API that you must implement on your side will receive the following payload when you consume your code for the first time
(% style="font-family:Courier New,Courier,monospace" %){ "Trigger" : true }

Use this call to trigger an action on your Incredible Cloud Machine.

See that the code can be used more than one time ;)

(3) To consume your code you need to go to the Advanced Beer Service beer tap and ask ECHO to consume the code (for the beertap, use the work "Echo" to wake up the Amazon Dot).

Get your cup and put it under the tap. __Please guarantee that the presence sensor is triggered (a second red light will turn on)__

You:  "(% style="color:#c0392b" %)**ECHO**, ask Tech Summit to give me a beer(%%)"
Alexa: "Ok. What is your code?" (or other phrase)
~/~/Suppose your code is 1234
You:  "One Two Three Four"
Alexa: <<Will answer appropriately>>

If everything is ok, you will get a beer. Just remove the cup out of the presence sensor and the beer tap will stop serving beer.

ATTENTION: Please be sure to maintain your hand in the front of the cup presence sensor. If the sensor loses the presence of the cup, it will stop serving beer.

__Additional info about the beer tap__:

This beer tap prototype kindly named "Frankye" was adapted by our new partner [[https:~~/~~/iotech.technology>>https://iotech.technology]] . They are a startup devoted to IoT, control systems, telecom systems, and they are committed to work with us in the development of a kit for a beer-based IoT bootcamp. If you need a partner for hardcore IoT projects, talk to these guys. They are the kind of people that build their own sensors, their own controllers, actuators, and even computers.
