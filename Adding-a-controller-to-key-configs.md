Raindrop has functional controller support and should work with most controllers recognized by Windows.
  
The only way to use your controller is to manually add the key codes into `config.ini`.  
In `config.ini` you want to make sure `ControllerNumber = 1` or higher (in case more than one is plugged in)  
Also make sure that `Fullscreen = 0`, or else you will have to alt-tab out of the input test screen.

Once you have saved you config file, you want to launch `inputtest.bat`. This will access a hidden screen in Raindrop.

![Input Test Screen](http://echo.s-ul.eu/zqbKhkmR.png)

Running the .bat file will open this screen.  
Here you can press various buttons on your controller and see what key code they have.  
These key codes are the ones you want to bind in `config.ini` under the `[Keys7K]` tag.

The default key binds are:

`S = 1`  
`D = 2`  
`F = 3`  
`32 = 4`  
`J = 5`  
`K = 6`  
`L = 7`  
`A = 8`  
`LAlt = 9`  
`RAlt = 10`  
`Q = 11`  
`W = 12`  
`E = 13`  
`I = 14`  
`O = 15`  
`P = 16`  

If one of the buttons on your controller yield the key code `1101`,  
and you want to use the corresponding button on Key1, then you edit `S = 1` to `1101 = 1`  
If you want several buttons to trigger the same in-game Key, e.g. the Turntable (Key8),  
You can type something like this:
 
`1102 = 8`  
`1103 = 8`  

Keep in mind you can not set a single button to trigger several keys. (e.g. `1102 = 1`, `1102 = 2`, `1102 = 3)`

If you are typing in the key codes into `config.ini` whilst the Input Test Screen is open, **make sure to save AFTER you have closed the client. The client overwrites the config to whatever it opened it as when you close it, meaning your key binds will reset.**

### Controllers that are confirmed to be functional:
* DJDAO POP ASC

If you have the ability to confirm any more controllers, please tell us on Twitter [@RaindropRhythm](https://twitter.com/RaindropRhythm) or via Email: **roaldset@gmail.com**