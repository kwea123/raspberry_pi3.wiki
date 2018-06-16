The microphone used is the following : [small usb microphone](https://www.amazon.co.jp/gp/product/B0751BTYKQ/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)

# Microphone setup
1.  Insert the microphone and run `lsusb` to check if the device is correctly recognized.
```
Bus 001 Device 006: ID 1bcf:0005 Sunplus Innovation Technology Inc. Optical Mouse
Bus 001 Device 007: ID 8086:0808 Intel Corp. 
Bus 001 Device 004: ID 046d:c31c Logitech, Inc. Keyboard K120
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp. SMC9514 Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
In this case, `Device 007` is the microphone. In case you don't know which one it is, run `lsusb` before and after plugging the device to check which one appears.

2.  Check the priority of the device by running `cat /proc/asound/modules`
```
0 snd_bcm2835
1 snd_usb_audio
```
This means the usb microphone is not the default microphone to use (priority not being 0).

3. To change its priority, run `sudo nano /etc/modprobe.d/alsa-base.conf`
Add the following lines and save.
```
options snd slots=snd_usb_audio,snd_bcm2835
options snd_usb_audio index=0
options snd_bcm2835 index=1
```
Reboot raspberry pi to apply the change.

*Note* : After the change, if you rerun `cat /proc/asound/modules`, you will see now
```
0 snd_usb_audio
1 snd_bcm2835
```

4. Check audio output devices by running `aplay -l`
```
**** List of PLAYBACK Hardware Devices ****
card 1: ALSA [bcm2835 ALSA], device 0: bcm2835 ALSA [bcm2835 ALSA]
Subdevices: 8/8
Subdevice #0: subdevice #0
Subdevice #1: subdevice #1
Subdevice #2: subdevice #2
Subdevice #3: subdevice #3
Subdevice #4: subdevice #4
Subdevice #5: subdevice #5
Subdevice #6: subdevice #6
Subdevice #7: subdevice #7
card 1: ALSA [bcm2835 ALSA], device 1: bcm2835 ALSA [bcm2835 IEC958/HDMI]
Subdevices: 1/1
Subdevice #0: subdevice #0
```
It seems there's a built-in audio player already, which is located on **card 1, device 0**.

The setup part is finished.
# Microphone test

Before running the test, make sure the audio of raspberry pi is set to "HDMI" (at the right side of the toolbar, personal preference)

1. The default record gain is very low, so it is suggested that you set it to the maximum.

Run `amixer sset Mic 100`.
```
Simple mixer control 'Mic',0
  Capabilities: cvolume cvolume-joined cswitch cswitch-joined
  Capture channels: Mono
  Limits: Capture 0 - 16
  Mono: Capture 16 [100%] [23.81dB] [on]
```
The `Limits` should vary from devices, you just need to make sure the capture percentage is **100%**.

2. Start recording

Run `arecord -Dplug:default -Dplughw:0,0 --format=S16_LE --duration=5 test.wav`.
```
Recording WAVE 'test.wav' : Unsigned 8 bit, Rate 8000 Hz, Mono
```
This will record 5 seconds of you speaking and save as `test.wav`. The parameters such as the sample rate is as default (8k Hz).

3. Play the recorded audio

Run `aplay -Dhw:1,0 test.wav`.

You should now hear the recording that you just made.

This will play the sound on **card 1, device 0** as specified in the argument `-Dhw:1,0`. Adapt these numbers if you want to change the output device.

# Pyaudio recording/playing
see [pyaudio](https://github.com/kwea123/raspberry_pi3/blob/master/audio/pyaudio_test.ipynb)