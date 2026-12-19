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

[![Spectrograms of the original, ordinary FM and Escher](demo.png)](https://ibelinp.github.io/escher-vocoder-demo/)

**[Open the listening page](https://ibelinp.github.io/escher-vocoder-demo/)** to play the video and all the samples.

The video is 31 seconds: the original, then ordinary FM with 5 kHz
deviation, then Escher. Same transmitter power, same noise: 37 dB-Hz, where the
noise in a 12.5 kHz channel is 2.5 times as strong as the signal.

The samples are a low-voiced man and a Japanese woman, at 37 and 34 dB-Hz, each as the
original, over ordinary FM and over Escher. The files are in [audio](audio).

Neither voice was used in training. The radio link is simulated.

## What it gains

**About 17 dB over ordinary FM**, for the same speech score with a weak signal. That is
worth any one of these:

| | |
|---|---|
| Transmitter power | 50 times: 1 W with Escher does what takes 50 W with FM |
| Distance in free space, such as satellites | 7 times |
| Distance over flat ground | 2.6 times (the signal falls 12 dB each time the distance doubles) |

Ordinary FM needs 48 to 52 dB-Hz for a score that Escher reaches at 30 to 34.

Simulated, steady signal, 10 speakers, FM with 5 kHz deviation, Escher received with
an SDR. Scored with narrowband PESQ, so that FM is not marked down for its 3 kHz
audio. The distances are calculated from the dB. Hills, buildings and the radio
horizon limit real range, and fading was not compared. The gain is for weak
signals: on strong ones, above about 60 dB-Hz, FM scores as well or better.

## Satellites and Doppler

Escher was designed with low orbit satellites in mind. The receiver finds the signal off tune and follows it as it slides, without help from tracking software.

| | |
|---|---|
| Finds a signal off tune by | up to 8.5 kHz |
| Follows a slide of | 400 Hz per second, the most tried; an overhead ISS pass on 437.8 MHz peaks at about 190 |
| 2 m | a whole pass without retuning: the shift is about 3.5 kHz either way |
| 70 cm | the middle of a pass without retuning; an overhead ISS pass shifts 10.8 kHz either way, so the start and end need rough retuning |
| Transmitter | constant envelope, so the power amplifier can run at full power |

In the Mac app, tick **Satellite pass** to hear the middle 130 seconds of an overhead ISS pass with the Doppler left uncorrected.

These figures are from simulation. The middle 37 seconds of a simulated ISS pass were also sent by cable into a real radio receiver, and came through with the same quality as in simulation. Through an FM repeater satellite it has only been simulated: it worked with a good uplink, but how real satellites treat the audio is not known. Nothing has been sent over the air or through a satellite yet.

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

## Mondrian, for HF

Escher is the phase version of **Mondrian**, a neural voice mode for HF that will be
released soon. Both turn speech into numbers that go straight on the air. Mondrian
spreads them over 47 carriers in an SSB channel; Escher puts them in the phase of
one carrier of constant strength, which is what FM transmitters need.

In simulation Mondrian scores ahead of FreeDV RADE V1 and V2 in all 12 conditions
tested. With noise at 2 to 5 dB SNR it reaches RADE's score with **3 to 5 dB less
signal, or 2 to 3 times less power**.

| PESQ, higher is better | Mondrian | RADE V1 | RADE V2 |
|---|---|---|---|
| Clean | 2.21 | 1.81 | 1.89 |
| Noise, 5 dB SNR | 1.95 | 1.72 | 1.77 |
| Noise, 0 dB SNR | 1.74 | 1.55 | 1.55 |
| Fading, 5 dB SNR | 1.77 | 1.54 | 1.59 |
| Severe multipath (4 ms), 10 dB SNR | 1.84 | 1.38 | 1.07 |

Eight clips, the same simulated channel for all three, SNR in 3 kHz. Mondrian uses a
wider signal: 2.4 kHz, against about 1.5 kHz for RADE V1 and 0.8 kHz for V2. There has
been no listening test and no test on the air yet.

## Credits

Escher builds on the idea of FreeDV RADE by David Rowe and Jean-Marc Valin.

The voices are CC BY 4.0, converted to 16 kHz, trimmed, brought to the same
loudness, and passed through the links above:

| Voice | From |
|---|---|
| Irish woman (in the app) | CSTR VCTK Corpus 0.92, speaker p266, sentences 002 to 004 |
| Low-voiced man | LibriSpeech train-clean-360, speaker 7832, 7832-114468-0000 |
| Polish man (in the app) | FLEURS, pl_pl, 5966558562634914374 |
| Japanese woman | FLEURS, ja_jp, 18091133708988275999 |
