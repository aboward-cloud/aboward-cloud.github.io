# PCB Design

The display subsystem uses a two-layer Revision L.1 PCB. The Curiosity Nano receives sensor messages through J1–J3, and J6 and J7 connect the LCD. The 9 V wall adapter plugs into J4.

## ECAD views

### Front

![Front copper, silkscreen, and board outline](Display-PCB-Front.png)

### Back

![Back copper, silkscreen, and board outline](Display-PCB-Back.png)

## Fabricated board

### Assembled front

![Assembled PCB from the component side, powered on during LCD checkout](Boward-PCB-Assembled-Front.jpg)

The LCD is running the standalone button checkout in this photo. The final demonstration used the [sensor display firmware](../08-Resources/Resources.md). I installed standard pin headers at J1–J3, J6, and J7 and repaired the damaged D3 pad with a jumper to R9.

### Remaining photos

The bare front, bare back, and assembled back photos are pending.

## Downloads

- [Editable KiCad project ZIP](Display-KiCad.zip)
- [Submitted Gerber and drill ZIP](ZanderBoward202.zip)
