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

# Misc

Cut first two seconds of an mp3 (works only if mp3 handler is installed - I don't know which package is needed):

    sox in.mp3 out.mp3 trim 0 2

ffmpeg works on the Weasleys:

    ffmpeg -ss 0 -t 300 -i /mnt/store/home/hlt/Speech/Radio/kossuth/20160621_120000_1.mp3 /mnt/store/home/judit/speech/tmp/kossuth_5m.mp3