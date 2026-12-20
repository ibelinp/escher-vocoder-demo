# Escher v1.0: hear it

by Pieter Ibelings (N4IP) and Claude

<img src="icon.png" width="120" align="right" alt="Escher icon">

Escher is neural digital voice for VHF and UHF radio. Speech goes out as a
constant-envelope signal that an FM transmitter can send, and comes back as
clear speech at signal levels where ordinary FM is only noise.
It is made to sound like the person talking, without the robotic, buzzy
sound common in digital vocoders.

It is a neural autoencoder: one network turns speech into 44 numbers every 30 ms,
those numbers steer the FM signal directly, and a second network turns what is
received back into speech. There is no bitstream.

This page is for listening: samples, a video and a Mac app. The code and the trained
weights are in [escher-vocoder](https://github.com/ibelinp/escher-vocoder), MIT license.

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

## What else it does well

| | |
|---|---|
| **Fades gracefully** | as the signal weakens the voice gets rougher little by little, instead of cutting out |
| **Full voice** | 16 kHz audio, with sound up to 8 kHz; FM radio audio stops at 3 kHz |
| **Full transmitter power** | constant envelope, so an ordinary FM power amplifier can run flat out |
| **Narrow** | 99% of the power in 6.1 kHz, well inside a 12.5 kHz channel |
| **Made for moving** | works in fading, from walking to car and aircraft, and follows Doppler, as on satellites, by itself |
| **Two ways to receive** | with an SDR for the best range, or from the loudspeaker of an ordinary FM radio on stronger signals |
| **Quiet** | no hiss and no squelch tail; a noise blanker deals with ignition and power line noise |
| **Says who is talking** | callsign and grid locator are sent along with the voice |
| **Light** | a 17 MB model; receiving takes about a tenth of one core of a recent Mac |

From simulation. Reception has also been tested with real radio receivers over a cable, with the same quality. Nothing has been sent over the air yet.

## Try it on a Mac

**[Download Escher for Mac](../../releases/latest)** (17 MB, macOS 13 or later)

Made for Apple silicon. An Intel version is inside, but has not been tested.

[![The Escher app](app.png)](../../releases/latest)

Open the disk image, drag Escher to Applications and start it. Your voice, a
recording of your own or one of the voices inside goes through a simulated radio
link, live:

- Turn the signal down and switch between **Escher** and **FM, 5 kHz**.
- Add fading, as in a car or an aircraft, ignition noise, or a satellite pass.
- Use headphones with the microphone, or the sound goes round in circles.

The app transmits nothing and sends nothing over the network.

## Current version

**Escher v1.0** (signal Escher 1, weights 1.0, 19 December 2026), in the app and in the library. Stations using
Escher 1 can talk to each other, whatever the version of their app. The number changes only
when old and new no longer understand each other: [weights and compatibility](https://github.com/ibelinp/escher-vocoder#weights-and-compatibility).

## How it compares

![Speech quality against signal strength](quality.png)

PESQ, mean of 10 speakers, steady signal, simulated. PESQ also counts against FM
that its audio stops at 3 kHz.

## RADE for FM radios

[**RADE over Baseband FM**](https://freedv.org/rade-bbfm/) (BBFM), by David Rowe and Tibor Bece, is an earlier
neural voice mode for FM radios. Like Escher it sends values without fixed levels instead
of bits. It works through the modulator and demodulator of existing FM radios, and has
been shown on two commercial UHF radios; its authors report intelligible speech down to
-127 dBm.

Escher can also receive from an FM radio's loudspeaker, but reaches furthest from I/Q,
where it does not need the FM demodulator, which fails on weak signals. The two have not
been compared side by side.
More in [their paper](https://arxiv.org/abs/2509.17286).

## Mondrian, for HF

Escher is based on [**Mondrian**](https://ibelinp.github.io/mondrian-vocoder-demo/), a neural voice mode for HF.
Both turn speech into numbers that go straight on the air. Mondrian spreads them over
47 carriers in an SSB channel; Escher puts them in the phase of one carrier of constant
strength, which is what FM transmitters need.

**[Hear Mondrian](https://ibelinp.github.io/mondrian-vocoder-demo/)** next to SSB and FreeDV RADE, or try its Mac app.
The code is in [mondrian-vocoder](https://github.com/ibelinp/mondrian-vocoder).

In simulation Mondrian scores ahead of FreeDV RADE V1 and V2 from about 0 dB SNR up,
with and without fading. With noise at 2 to 5 dB SNR it reaches RADE's score with
**2 to 5 dB less signal**. The lead is largest in the fast fading test, because of its long path delay (4 ms). On the weakest signals
in moderate fading, below about -2 dB, RADE V2 scores better.

| PESQ, higher is better | Mondrian | RADE V1 | RADE V2 |
|---|---|---|---|
| No noise | **2.30** | 1.85 | 1.98 |
| Noise, 5 dB SNR | **2.04** | 1.75 | 1.83 |
| Noise, 0 dB SNR | **1.77** | 1.53 | 1.60 |
| Moderate fading, 5 dB SNR | **1.81** | 1.56 | 1.63 |
| Fast fading, 10 dB SNR | **1.85** | 1.43 | 1.08 |
| Moderate fading, -4 dB SNR | 1.15 | 1.10 | **1.24** |

Wideband PESQ, 10 speakers, the same simulated channel and average power for all three, SNR in 3 kHz. Moderate fading is 1 Hz with paths 2 ms apart, fast fading 2 Hz and 4 ms. RADE V2 was released in December 2026; these tests used its code of December 1. Mondrian uses a wider signal: 2.3 kHz, against about 2 kHz for RADE V1 and 0.82 kHz for V2. There has been no formal listening test.

## Credits

Escher builds on the idea of FreeDV RADE by David Rowe and Jean-Marc Valin.

The voices are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), converted to 16 kHz, trimmed, brought to the same
loudness, and passed through the links above:

| Voice | From |
|---|---|
| Low-voiced man | LibriSpeech train-clean-360, speaker 7832, 7832-114468-0000 |
| Polish man (in the app) | FLEURS, pl_pl, 5966558562634914374 |
| Japanese woman | FLEURS, ja_jp, 18091133708988275999 |
