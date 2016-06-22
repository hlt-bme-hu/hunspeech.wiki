# Cut audio

Cut first two seconds of an mp3 (works only if mp3 handler is installed - I don't know which package is needed):

    sox in.mp3 out.mp3 trim 0 2

ffmpeg works on the Weasleys:

    ffmpeg -ss 0 -t 300 -i /mnt/store/home/hlt/Speech/Radio/kossuth/20160621_120000_1.mp3 /mnt/store/home/judit/speech/tmp/kossuth_5m.mp3

# Length of audio

This works for mp3 too. The output is in seconds.

    soxi -D in.wav

# Convert mp3/wav to raw (SHOUT requires these exact parameters)

    sox in.wav -c 1 -r 16000 --bits 16 --endian little out.raw

# Convert mp3 to wav and vica-versa

    ffmpeg -i in.mp3 out.wav