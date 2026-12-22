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
The radio's **ALC** must not act. Open **TX level** in the title strip (not yet in the 0.6 download):

- **Automatic** (needs CAT): a steady tone on the tuned frequency, raised step by step while the program reads the radio's ALC, power and SWR; it stops just below the point where the ALC acts. Press **Apply** to keep the level.
- **Manual**: set the level with the slider, `<` `>`, the arrow keys or the mouse wheel while the tone is on. Without CAT watch the ALC meter on the radio.

The range is -40 .. +6 dB (0 dB is the normal level, config `txlevel`). Esc stops the tone, an SWR above 3 stops the tone, and the tone ends after 60 s at the latest. If even +6 dB is not enough, or -40 dB is too much, change the sound card's volume with the system mixer. Try it on a dummy load first.

In version 0.6 set the level with the system mixer: raise it until the radio shows power, then lower it until the ALC meter does not move at all.

PSK needs a clean linear signal. Overdriving it produces a wide splatter on the neighbouring frequencies.
A weak but clean signal is always better than a strong, distorted one.