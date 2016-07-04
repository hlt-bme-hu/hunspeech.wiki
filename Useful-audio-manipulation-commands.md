# Cut audio

Cut first two seconds of an mp3 (works only if mp3 handler is installed - I don't know which package is needed):

    sox in.mp3 out.mp3 trim 0 2

ffmpeg works on the Weasleys:

    ffmpeg -ss 0 -t 300 -i /mnt/store/home/hlt/Speech/Radio/kossuth/20160621_120000_1.mp3 /mnt/store/home/judit/speech/tmp/kossuth_5m.mp3

# Length of audio

This works for mp3 too. The output is in seconds.

    soxi -D in.wav

# Conversion

## mp3/wav to raw

(SHOUT requires these exact parameters)

    sox in.wav -c 1 -r 16000 --bits 16 --endian little out.raw

## mp3 to wav and vica-versa

    ffmpeg -i in.mp3 out.wav

## .sph: a-law to u-law (by Uwe)

Florian Schiel from the IPS suggested to use '-t raw', since for some
reason sox does not bring together sph and a-law.
And indeed -- this gives a nist which can be further processed by sox:

    sox -t raw -e a-law -r 8000 in.sph out.sph

The shortcoming: this just works if you know the sampling rate beforehand,
since for 'raw' no header is assumed to look it up.
For your example file it's 8000 Hz (I looked it up in Praat). But maybe
this points somewhat into the right direction.

to complete the picture (still assuming that sample rate is known).
This is how to convert unprocessable sph to wav:

    sox -t raw -e a-law -r 8000 in.sph out.wav trim 1024s

### header problem and solution

The header might be interpreted as part of the signal and thus be
contained as some audible burst.
the length of the nist header is dynamic. Thus one should try something like

```
HeadBytes=$(head -n 2 in.nist | tail -n +2)
sox -t raw -e a-law -r 8000 in.nist out.wav trim ${HeadBytes}s
```