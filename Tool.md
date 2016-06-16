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

# i-Vectors

* [alize](http://www1.i2r.a-star.edu.sg/~alarcher/Softwares.html)
* [MSR Identity Toolbox (With Binaries), matlab](http://research.microsoft.com/en-us/downloads/2476c44a-1f63-4fe0-b805-8c2de395bb2c/)
  * it can also be used for other speech related applications such as language, dialect, and accent identification
  * Seyed Omid Sadjadi, Malcolm Slaney, and Larry Heck, MSR Identity Toolbox v1.0: A MATLAB Toolbox for Speaker-Recognition Research, in Speech and Language Processing Technical Committee Newsletter, IEEE, November 2013
* https://pypi.python.org/pypi/bob.bio.spear
  * https://groups.google.com/forum/#!forum/bob-devel
* https://www.idiap.ch/scientific-research/resources/kaldi-ivector

#speech recognition
##Kaldi
### Why Kaldi?

Among existing speech tools, Kaldi seems to be the best choice
* it performs best in Gaida et al (2014) who compare it to HTK (in association with the decoders HDecode and Julius) and CMU Sphinx (with the decoders pockets phinx and Sphinx-4). HTK is mentioned in the Kaldi documentation as a serious alternative.
* it is C++ (the others are in C or seem to be mixed)


### How to get Kaldi?

* After the sourceforge outage, the official site of Kaldi is http://kaldi-asr.org/ with the conde hosted at https://github.com/kaldi-asr/kaldi 
* Software required to install and run Kaldi: http://kaldi-asr.org/doc/dependencies.html

## neural

* http://www.cs.cmu.edu/~ymiao/kaldipdnn.html
* http://kaldi-asr.org/doc/dnn.html
* nnet3
* I don't know what the relation between these is