# SHOUT toolkit

SHOUT has a speech activity detection module also called speech-non speech segmentation. Unfortunately pretrained models are needed for initial segmentation but the author plans to change this in the future.

A fairly detailed description for this module is available on SHOUT's [website](http://shout-toolkit.sourceforge.net/use_case_sad.html).

So far I've experimented with the default English model that is available alongside SHOUT. The file is called `shout.sad`.
I used a youtube video for testing.
SHOUT only works on raw, 16-bit, little endian audio files, so I first converted the test file:

    sox /mnt/store/home/hlt/Speech/YouTube/ytube-oPKmnp0-qcM.mp3 --bits 16 --encoding signed-integer --endian little ~judit/projects/speech/shout_exp/ytube-oPKmnp0-qcM.raw

Then the segmentation can be invoked:

    cd /home/judit/tools/shout/release-2010-version-0-3/release/src
    ./shout_segment -a ~judit/projects/speech/shout_exp/ytube-oPKmnp0-qcM.raw --am-segment /home/judit/projects/speech/shout_exp/shout_models/shout.sad -mo segments.out

Evaluation is in progress.