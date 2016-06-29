# SHOUT toolkit

SHOUT has a speech activity detection module also called speech-non speech segmentation. Unfortunately pretrained models are needed for initial segmentation but the author plans to change this in the future.

A fairly detailed description for this module is available on SHOUT's [website](http://shout-toolkit.sourceforge.net/use_case_sad.html).

So far I've experimented with the default English model that is available alongside SHOUT. The file is called `shout.sad`.
I used a youtube video for testing.
SHOUT only works on raw, 16-bit, little endian audio files, so I first converted the test file:

    sox /mnt/store/home/hlt/Speech/YouTube/ytube-oPKmnp0-qcM.mp3 --bits 16 -c 1 --endian little ~judit/projects/speech/shout_exp/ytube-oPKmnp0-qcM.raw

Then the segmentation can be invoked:

    cd /home/judit/tools/shout/release-2010-version-0-3/release/src
    ./shout_segment -a ~judit/projects/speech/shout_exp/ytube-oPKmnp0-qcM.raw --am-segment /home/judit/projects/speech/shout_exp/shout_models/shout.sad -mo segments.out

# Manual evaluation

## Jewel

* `/mnt/store/home/hlt/Speech/Jewels/wav_mono_16kHz_16bit_little/CD_4_Track_04.wav`
* segments: `jewel_segments`
* only SIL (silence) and SPEECH segments were found by SHOUT
* grouped segments (see https://github.com/juditacs/hunspeech/blob/master/speech_activity_detection/segment_file.py) suggest that it is 100% accurate

## Kossuth radio

* `/mnt/store/home/judit/speech/tmp/kossuth_5m.wav`
* segments: `/home/judit/projects/speech/sad_eval/audio_segments/kossuth_joined/`
* only SIL and SPEECH
* SIL is actually the bell before the news (midday bell)
* SPEECH contains the jingle (a few seconds), other than that it is pure speech

## Zita

* `/mnt/store/hlt/Speech/Zita/wav/RZ_430a.wav`
* 1920 sec
* segmenting ran for 7m and gave errors

~~~
time ./shout_segment -a /mnt/store/home/judit/speech/tmp/kossuth_5m.raw --am-segment /home/judit/projects/speech/shout_exp/shout_models/shout.sad -mo ~/projects/speech/sad_eval/kossuth_segments
time ./shout_segment -a /mnt/store/home/judit/speech/tmp/zita_example.raw --am-segment /home/judit/projects/speech/shout_exp/shout_models/shout.sad -mo ~/projects/speech/sad_eval/zita_segments
       Winner: 2
       Denom: 57.502819
No splitting for this PDF... (1,0)
No splitting for this PDF... (1,0)
No splitting for this PDF... (1,0)
No splitting for this PDF... (1,0)
No splitting for this PDF... (1,0)

real    7m7.166s
user    7m3.546s
sys     0m27.802s
~~~

* all three categories are found, the output is basically useless, I'll try to measure accuracy

### Noise filtering with Audacity

Audacity has a built-in noise filtering capability, it works pretty well.

# Youtube folk tale

* `/mnt/store/home/hlt/Speech/YouTube/ytube-pmlwnRdPRho.mp3`
* `/mnt/store/home/judit/speech/tmp/yt_nepmese.raw`
* SIL and SPEECH
* SPEECH contains jingle, otherwise pure speech
* SIL: the input file does not contain much silence. SHOUT labels chello music as silence. The beginning of each many words are also labeled as silence. IMHO adding 0.1-0.2 second to the beginning of the SPEECH segments would improve the quality.
