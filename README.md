# voicemeeter-control
Voicemeeter control extension for Deckboard

Based on [ChewbaccaCookie](https://github.com/ChewbaccaCookie)'s [voicemeeter-connector](https://www.npmjs.com/package/voicemeeter-connector)

## Actions
+ Set Strip/Bus Parameter
+ Toggle Strip/Bus Parameter
+ Increase Strip/Bus Parameter
+ Decrease Strip/Bus Parameter
 + Restart Audio Engine (requests Voicemeeter Command.Restart)

## Build Instruction
- Clone this repository in Users/%USER%/deckboard/extensions directory.
`` git clone https://github.com/rivafarabi/deckboard-power-control.git ``

- Do ``npm install`` in newly created deckboard-power-control folder

- Run ``npm rebuild --runtime=electron --target=4.2.7 --disturl=https://atom.io/download/atom-shell --abi=69``

- Run ``npm run build``
