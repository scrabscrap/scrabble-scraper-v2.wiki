> [!Warning] 
> This system is not hardened and must not be exposed directly to the Internet.
> Administrative areas are not password-protected, which means unauthorized users could gain access to sensitive information.
> 
> For security reasons, ScrabScrap (Python and Flask Modules) should only be operated within a restricted intranet environment.

# Preparations

## After setting up

The following steps are recommended after setting up the system:

1. Switch on the computer.
2. If there are only unknown WiFis in the area, perform **WiFi Configuration** or connect via Eth-Adapter
3. Navigate to the ScrabScrap web application in the browser.
4. Adjust the camera arm.
5. Check settings and configuration (FTP connection, Scrabble board used, etc.).
6. If an Upload is used, perform a **mini test game** and check whether the data upload works correctly.

## Before each game

1. Check in the web application whether the playing field is still recognized correctly.
2. Set player names.

## After each match

1. Ensure that the game has ended correctly (press the **End** button for longer than 3 seconds).
2. The yellow button flashes. The current game is compressed and uploaded to the server if necessary.
3. Press any button to start a new game.
4. `Name1` and `Name2` should appear on the display.

# Set player names

The player names can be set via the API web application (`http://<ip-address-of-scrabscrap>:5050/`).  
Enter the player names in the input fields and save them using **Save**.  

> [!Note] 
> Avoid **umlauts** and **spaces** in player names.

> [!Note]
> This setting can also be changed during a game and will be applied in the next turn.

# Illumination of the board

The board should be **indirectly illuminated** to avoid shadows.  
The illumination quality can be checked via the API web application (`http://<ip-address-of-scrabscrap>:5050/`)  
under the **Camera** menu.

# Adjusting the camera

The camera can be adjusted via the API web application (`http://<ip-address-of-scrabscrap>:5050/`).  
Open the **Camera** menu. A live image with a superimposed grid is displayed.

If the grid is incorrect:
1. Select **Clear Warp** to reset the warp settings.
2. The board will be dynamically detected with each image capture.
3. Once detection is correct, save the settings using **Store Warp**.

If detection is still incorrect:
- Click on each **corner of the board** in the lower image to manually define the board boundaries.

If the **camera is misaligned**, check the framing in the lower image:  
- Ensure there is a **2 cm white border** around the playing field.  
- Adjust the camera arm if necessary and press **Reload**.

# Settings

The application settings are configured in the INI files:
- `scrabble.ini` (general settings)
- `upload-secret.ini` (upload settings)

In `scrabble.ini`, the **default values** are listed under `[defaults]`.  
Only **modified** values need to be saved.

If the system is already running, settings can be changed via Web App at  
`http://<ip-address-of-scrabscrap>:5050/`.

# Settings for Test / Introductory / Production Operation

## Test Mode (Extended Logging, Slower Performance)

* web app: Settings => "development.recording=True".
* scrabble.ini
  ```text
  [development]
  recording = True
  ```
* web app: Logs => Settings => Set Loglevel => Debug
* log.conf
  ```text
  [logger_root]
  level = DEBUG
  ```

## Introductory Mode (Moderate Performance Impact)

* web app: Settings => "development.recording=False".
* scrabble.ini
  ```text
  [development]
  recording = False
  ```
* web app: Logs => Settings => Set Loglevel => Debug
* log.conf
  ```text
  [logger_root]
  level = DEBUG
  ```

## Production Mode (Minimal Logging, Best Performance)

* web app: Settings => "development.recording=False".
* scrabble.ini
  ```text
  [development]
  recording = False
  ```
* web app: Logs => Settings => Set Loglevel => INFO
* log.conf
  ```text
  [logger_root]
  level = INFO
  ```

> [!Warning]
> Completely disabling logging (level = ERROR) is not recommended. In this case, neither warnings nor useful debugging information will be recorded.

# Test the Hardware

When `scrabscrap` has been started, hardware tests for LEDs and displays can be triggered. Visit `http://<ip-address-of-scrabscrap>:5050` and open **Tests**.

LED Test Pattern
1. green, yellow, red **on**
2. green, yellow, red **flashing**
3. green **on**
4. yellow **on**
5. red **on**
6. green **flashing**
7. yellow **flashing**
8. red **flashing**

The following displays are tested during the display test
1. boot display
2. camera error message
3. FTP error message
4. "Ready" display
5. display **turns off**

__(Game can still start; re-enter player names to reset.)__

# Extending ScrabScrap

## Using Different Playing Pieces

If using a different Scrabble tile set, images must be:
* In the correct format and scaled to match the board (800×800px target size).
* Saved in scrabble.ini under:
  ```text
  [game_board]
  tile_path = <path-to-images>
  ```
* For similar-looking letters (e.g., A and Ä), including the point value in the image improves recognition.
* If different tiles colours are used, it may be necessary to modify the `filter_image` method, so that the pieces on the board can be recognised correctly.

## Supporting Additiinal Languages

Different languages can be supported by configuring:
* The number of tiles per letter
* Their scoring values

Settings are in scrabble.ini. Examples for English (en) and French (fr) are already included.

## Supporting Different Game Boards

Supporting additional Scrabble boards requires modifying:
* warp (corrects perspective, scales image to 800×800px)
* filter_image (detects occupied board squares)

# Troubleshooting / Known Issues

## Reboot Issues

* After a reboot, check the network connection before starting a game.
* If ScrabScrap fails to connect to WiFi:
	1.	Turn it off and on again.
	2.	If the issue persists, check WiFi settings.

## FTP/HTTP Upload not working

* Check scrabble.ini:
  ```text
  [output]
  upload_server = True
  upload_modus = http / ftp
  ```
* Check upload-secret.ini:
  ```text
  [upload]
  server = 
  user = 
  password = 
  ```
* If the web app is accessible, test upload via: “Tests → Upload” in the menu.
