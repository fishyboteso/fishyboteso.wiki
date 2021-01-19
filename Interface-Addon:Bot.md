### Current Interface
* Currently we are using [ProvisionsChalutier](https://github.com/fishyboteso/ProvisionsChalutier) to read the state of the fishing process. The Addon shows a colored bar for certain states.
* Fishy is taking a screenshot reading the top-left pixel, which needs to be the chalutier bar. From that pixel the first value of the RGB code is selected.
* These [values](https://github.com/fishyboteso/fishyboteso/blob/3a6f29b642da6d2f5e8856f4566c89a385e051f6/fishy/engine/semifisher/fishing_mode.py#L7-L10) are translated to states:
  * `HOOK = 60`
  * `STICK = 18`
  * `LOOK = 100`
  * `IDLE = -1`
* To interact with the game Fishy is using the [keyboard library](https://pypi.org/project/keyboard/) to enter bind keys

### Next Interface
* A [new game Add-On](https://github.com/fishyboteso/FishyQR/tree/9c7fbb540c0254d43b82394e06e28ea114fc7d8f) showing a QR code is implemented as interface to get more verbose data.
* The QR Code currently contains game data:
  1. X-Coords of Char
  2. Y-Coords of Char
  3. Camera Direction
  4. Chalutier State
* ProvChalutiers state machine is still underlaying but extended with additional states.
* Since QR Code allows plaintext en-/decoding we are able to unify the [values](https://github.com/fishyboteso/FishyQR/blob/9c7fbb540c0254d43b82394e06e28ea114fc7d8f/Chalutier.lua#L1-L10) for all states between fishy and the addon:
  * `FishyCha_STATE_IDLE      = 0`
  * `FishyCha_STATE_LOOKAWAY  = 1`
  * `FishyCha_STATE_LOOKING   = 2`
  * `FishyCha_STATE_NOBAIT    = 5`
  * `FishyCha_STATE_FISHING   = 6`
  * `FishyCha_STATE_REELIN    = 7`
  * `FishyCha_STATE_LOOT      = 8`
  * `FishyCha_STATE_INVFULL   = 9`
  * `FishyCha_STATE_FIGHT     = 14`
  * `FishyCha_STATE_DEAD      = 15`
* QR Code reading is achieved with [cv2 QRCodeDetector library](https://docs.opencv.org/3.4/de/dc3/classcv_1_1QRCodeDetector.html)
