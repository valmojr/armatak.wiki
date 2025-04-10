# ARMATAK Player's Guide

For the newcomers to the TAK environment: ATAK (Android Team Awareness Kit) is a Situation Awareness application used by many military, law enforcement and concerned citizens in the world. In game, you can use it as a realistic blue force tracker to know where your allies are, where they are pointing and share information. If you have never used it, take some time to test it before you join a game session that will use ATAK with ARMATAK. Using the ARMATAK mod, you have two ways to use ATAK, the first and simple one is to ask your mission maker to link your unit into the ARMATAK CoT Router module, and it will be streamed on the TAK Server as a fake device connected to the server. The other and more complex way is to use SIMTAK, that will change your phone's location into the game's location and there is no better way to simulate a phone in the arma 3 scenario that moving the phone's location into it.

ATAK -> Android App for Situation Awareness  
ARMATAK -> Arma 3 mod that sends the player's position to a websocket connection  
SIMTAK -> App that will connect into a websocket and mock the device's location based on information provided by the websocket.
CoT -> Cursor Over Time, is the marker designation on ATAK, you can have player's CoTs, NATO 2525c CoTs, custom draw CoTs...

## Installation

### ATAK Installation

ATAK-CIV is publicly available on [Play Store](https://play.google.com/store/apps/details?id=com.atakmap.app.civ&hl=pt_BR), download and authorize the permissions on your phone (there are many of them, but it quite makes sense because of the functions required). If you are not going to use SIMTAK, just go to your connections and add the desired TAK Server instance that your game session will use and you are good to go **using ATAK without SIMTAK is the easiest way to play with ARMATAK and can fit most of the newcomers**, but you will see a CoT as third person instead of yourself that is playing, that's why we have the feature to mock your phone's location.

### ARMATAK Installation

ARMATAK is publicy available in the Arma 3 Steam Workshop and Github, just subscribe on Steam Workshop and Steam should handle the installation of ARMATAK.

### SIMTAK Installation

SIMTAK is not authorized to be on Google Play Store yet, here is a step by step about how to install it:

1. Download the [ARMATAK mod from Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3301306282).
2. Open the Mod content folder (right click on the mod in the Arma 3 launcher -> Open Folder -> I understand)
3. Move the simtak.apk file to your android phone
4. Open the simtak.apk file on your phone, it's a android app installation package, in order to install a app from outside the playstore, you must explict authorize that.  
5. Enable Developer mode on your phone  
6. On Developer options (inside the settings), define SIMTAK as Default Fake Location App

### Samsung Devices

If you are using a Samsung device, there is a "Adaptive Battery" feature for battery saving that will break SIMTAK or apps that runs services on background. In order to solve it, users must follow the "Solution for users" tab on [this website](https://dontkillmyapp.com/samsung).

## ARMATAK and SIMTAK usage

**Remember to disable Battleye before starting the game**, after stating the game, right on briefing screen or inside the game already, ARMATAK's websocket should be running by default, but you can check if it's up and running on the log located in:  

```path
<your arma 3 mod folder>/armatak.log
```  

It should be getting something like this:

```log
2024-12-12T02:46:04.470687400-03:00 armatak::websocket - WebSocket server started.
2024-12-12T02:46:04.471617600-03:00 ws - Listening for new connections on 0.0.0.0:4152.
```

"0.0.0.0" means that your Socket connection is runnning on LAN, soo the phone must be on the same network as the computer running Arma 3. You can get your phone and open SIMTAK, it should look like this:

![Simtak Start](./data/simtak_start.png)

On the server address, add your websocket address connection, if ARMATAK is running fine, it should be like this:  

```ip
ws://<your address>:4152
```

If your computer running Arma 3 with ARMATAK and your phone are on the same Wifi router, the computer local address should be able to connect (ipconfig on command prompt and you will can check it), if your cellphone is not on the same network as your computer, you will have to port forward the port 4152 to your computer in order to allow external connections to ARMATAK socket. **Remember, SIMTAK must connect into your computer's address, not the server address (unless you are the host)**. After pressing the connect button, you should check the following screen:

![ARMATAK INIT](./data/simtak_initialized.png)

If you cannot see the "Not Initialized" message, you're probably using a Samsung Phone with adaptive battery enabled, [check the installation step](#samsung-devices) to handle it. Now, you can press the "Start Tracking" button in order to connect to the WebSocket and start mocking the location.

![ATAK OK](./data/simta_success.png)

After started the connection, you should see those "Connection Server Success" messages, and then a message containing the player's information will be prompt every second, you can now switch to the ATAK app (without closing the SIMTAK app).

![ATAK OK](./data/atakok.png)
