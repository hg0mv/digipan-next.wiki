# Audio Setup

The program works with **8000 Hz mono** audio.

## Linux
1. Click the **Audio input** field and choose the sound card of the radio.
2. If the list shows `plughw:...` devices, choose one of them: it converts the sample rate for you.
   The message "Device runs at ... Hz, need 8000" means you picked a device that cannot do 8000 Hz.
3. Transmit audio goes to the same sound card by default (**Same as input**). To use another one, pick it in the **OUTPUT (TX)** column of the *Audio input* menu; "TX out: ..." then appears under the button. If that device is unplugged, the menu shows "Not found: ..." and TX does not start. Set the level with `alsamixer` (or the system mixer).
4. On the radio use USB or DATA-USB mode and switch off the speech processor, compressor and equalizer.

## Windows
See the [Windows](Windows) page. The most common problem is that microphone access is switched off in the Windows privacy settings.

## Setting the transmit level
Raise the level until the radio shows power, then lower it until the **ALC** meter does not move at all.
PSK needs a clean linear signal. Overdriving it produces a wide splatter on the neighbouring frequencies.
A weak but clean signal is always better than a strong, distorted one.