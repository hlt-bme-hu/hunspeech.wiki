# Low-level libraries
* collection of Python audio manipulation libraries: https://wiki.python.org/moin/Audio/
* Aquila
  * C++11 library, raw feature extraction
  * MFCC, FFT etc. supported
* python libraries
  * haven't found any fullm usable libraries
* [sox](http://sox.sourceforge.net/)
* [FFmpeg](https://www.ffmpeg.org/)

# Digital signal processing
* openSMILE
  * http://www.audeering.com/research/opensmile
  * huge software pack written in C++ by a German group
  * large documentation: http://www.audeering.com/research-and-open-source/files/openSMILE-book-latest.pdf
  * the free license is research-only, there is a paying commercial license
  * command line interface seems to be enough for anything, no need to write code
  * everything neeed for ASR seems to be supported
* scipy
  * <a href="https://github.com/jameslyons/python_speech_features" target="_blank">MFCC</a>
  * <a href="http://docs.scipy.org/doc/scipy/reference/tutorial/signal.html" target="_blank">scipy.signal</a>

# Speaker diarization
* [SHoUT](shout-toolkit.sourceforge.net/) speech recognition toolkit
* Lium
  * http://www-lium.univ-lemans.fr/diarization/doku.php/download
  * big software pack written in Java by a French group
  * last updated in 2013, that is not a good sign
  * optimized for broadcast data