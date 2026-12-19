# Escher: hear it

<img src="icon.png" width="120" align="right" alt="Escher icon">

Escher is neural digital voice for VHF and UHF radio. Speech goes out as a
constant-envelope signal that an FM transmitter can send, and comes back as
clear speech at signal levels where ordinary FM is only noise.

It is a neural autoencoder: one network turns speech into 44 numbers every 30 ms,
those numbers steer the FM signal directly, and a second network turns what is
received back into speech. There is no bitstream.

This page is for listening: samples, a video and a Mac app.

## Listen

[![Spectrograms of the original, ordinary FM and Escher](demo.png)](demo.mp4)

Click the picture for a 30-second video: the original, then ordinary FM with 5 kHz
deviation, then Escher. Same transmitter power, same noise: 37 dB-Hz, where the
noise in a 12.5 kHz channel is 2.5 times as strong as the signal.

| | Original | Ordinary FM | Escher |
|---|---|---|---|
| Irish woman, 37 dB-Hz | [WAV](audio/irish_woman_original.wav) | [WAV](audio/irish_woman_37dB_fm.wav) | [WAV](audio/irish_woman_37dB_escher.wav) |
| Irish woman, 34 dB-Hz | | [WAV](audio/irish_woman_34dB_fm.wav) | [WAV](audio/irish_woman_34dB_escher.wav) |
| Low-voiced man, 37 dB-Hz | [WAV](audio/low_voiced_man_original.wav) | [WAV](audio/low_voiced_man_37dB_fm.wav) | [WAV](audio/low_voiced_man_37dB_escher.wav) |
| Low-voiced man, 34 dB-Hz | | [WAV](audio/low_voiced_man_34dB_fm.wav) | [WAV](audio/low_voiced_man_34dB_escher.wav) |

Neither voice was used in training. The radio link is simulated.

## Try it on a Mac

**[Download Escher for Mac](../../releases/latest)** (18 MB, macOS 13 or later)

Made for Apple silicon. An Intel version is inside, but has not been tested.

[![The Escher app](app.png)](../../releases/latest)

Open the disk image, drag Escher to Applications and start it. Your voice, a
recording of your own or one of the voices inside goes through a simulated radio
link, live:

- Turn the signal down and switch between **Escher** and **FM, 5 kHz**.
- Add fading, as in a car or an aircraft, ignition noise, or a satellite pass.
- Use headphones with the microphone, or the sound goes round in circles.

The app transmits nothing and sends nothing over the network.

## How it compares

![Speech quality against signal strength](quality.png)

PESQ, mean of 10 speakers, steady signal, simulated. PESQ also counts against FM
that its audio stops at 3 kHz.

## Credits

Escher builds on the idea of FreeDV RADE by David Rowe and Jean-Marc Valin.

The voices are CC BY 4.0, converted to 16 kHz, trimmed, brought to the same
loudness, and passed through the links above:

| Voice | From |
|---|---|
| Irish woman | CSTR VCTK Corpus 0.92, speaker p266, sentences 002 to 004 |
| Low-voiced man | LibriSpeech train-clean-360, speaker 7832, 7832-114468-0000 |
| Polish man (in the app) | FLEURS, pl_pl, 5966558562634914374 |
| Japanese woman (in the app) | FLEURS, ja_jp, 18091133708988275999 |
