* [Odyssey:](http://www.speakerodyssey.com/) The Speaker and Language Recognition Workshop

# i-Vector challange and bibliography

* NIST 2015 Language Recognition i-Vector Machine Learning Challenge [page 1](http://www.signalprocessingsociety.org/technical-committees/list/sl-tc/spl-nl/2015-11/2015-11-iVector/), [page 2](https://ivectorchallenge.nist.gov/)
* bib
  * D. Martinez, Oldricht Plchot, Lukas Burget, Ondrej Glembek and Pavel Matejka (Interspeech, 2011) Language Recognition in iVectors Space
  * seminal paper (behind paywall): Dehak et al.: Front-End Factor Analysis for Speaker Verification (2011) http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5545402

# tool

|                                                                      |             | con            |
|----------------------------------------------------------------------|-------------|----------------|
| [bob](http://idiap.github.io/bob/)                                   | python      |                |
| [kaldi](https://github.com/idiap/kaldi)                              | C++         |                |
| [HTK](http://htk.eng.cam.ac.uk/)                                     | C           |                |
| [CMU-Sphinx](http://cmusphinx.sourceforge.net/)                      | C, Java,... | for developers |
| [sidekit](http://lium.univ-lemans.fr/sidekit/)                       | python      | 2014           |
| [ALIZE](http://www1.i2r.a-star.edu.sg/~alarcher/Softwares.html)      | C++         | 2011           |
| [MSR](https://www.microsoft.com/en-us/download/details.aspx?id=52279) | matlab      | no distribute  |

* posts with lists of tools:
  * [quora](https://www.quora.com/What-are-some-speaker-recognition-toolkits)
  * [researchgate](https://www.researchgate.net/post/Can_someone_introduce_me_to_i_vector_approach_for_speaker_recognition)
* [kaldi-ivector](https://github.com/idiap/kaldi-ivector) (or https://www.idiap.ch/scientific-research/resources/kaldi-ivector)
  * tutor
    * http://kaldi-asr.org/doc/tutorial.html, especially
      * http://kaldi-asr.org/doc/io_tut.html
      * http://kaldi-asr.org/doc/data_prep.html
  * speaker recognition, ivector: https://groups.google.com/forum/#!topic/kaldi-help/FwTH0WMuGFc
* bob
  * gmm: [github](https://github.com/bioidiap/bob.bio.gmm), https://pythonhosted.org/bob.bio.gmm/
  * [bio](https://pypi.python.org/pypi/bob.bio.spear)
* alize [ivector tutor](https://github.com/dxmtb/speaker-verification-with-style/tree/master/ivector-system)
    * some of the binaries are 32-bit
* sidekit
  * tutorial under construction e.g. http://lium.univ-lemans.fr/sidekit/tutorial/ubmTraining.html
  * Compatibilities: ALIZE, BOSARIS, HTK, LIBSVM
* [CMU-Sphinx](http://cmusphinx.sourceforge.net/wiki/tutorial) -- not for researches
* [HTK](http://htk.eng.cam.ac.uk/)
* [MSR Identity Toolbox (With Binaries), matlab](https://www.microsoft.com/en-us/download/details.aspx?id=52279)
  * you may not distribute the software or derivative works in any form
  * it can also be used for other speech related applications such as language, dialect, and accent identification
  * entire toolbox (Matlab sources, documentation, and windows executables)
  * Seyed Omid Sadjadi, Malcolm Slaney, and Larry Heck, MSR Identity Toolbox v1.0: A MATLAB Toolbox for Speaker-Recognition Research, in Speech and Language Processing Technical Committee Newsletter, IEEE, November 2013

# Attic

## shifted delta cepstra (SDC) in matlab

<a href="http://www.mathworks.com/matlabcentral/fileexchange/31478-shifted-delta-coefficients--sdc--computation-from-mel-frequency-cepstral-coefficients--mfcc-" target="_blank">SDC</a> based on the <a href="http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/voicebox.html" target="_blank">VOICEBOX</a> Speech Processing Toolbox for MATLAB

## Bibliography

* Bing Jiang, Yan Song, Si Wei, Jun-Hua Liu at al (2014) Deep Bottleneck Features for Spoken Language Identification

* L.F. Lamel and J.L. Gauvain (1994) Language Identification Using Phone-based Acoustic Likelihoods

* Wei-Wei Liu (2014) Phonotactic language recognition based on DNN-HMM acoustic model

* Grégoire Montavon (2009) Deep learning for spoken language identification

* M. Sugiyama (1991) Automatic language recognition using acoustic features

* Marc A Zissman and Kay M Berkling (2001) Automatic language identification

### Shifted delta cepstral features

* Torres-Carrasquillo PA, Singer E, Kohler MA, et al.. (2002) Approaches to language identification using Gaussian mixture models and shifted delta cepstral features. In: Proceedings of the Annual Conference of the ISCA         

* W.M. Campbell, J.P. Campbell, D.A. Reynolds, E. Singer, P.A. Torres-Carrasquillo (2004) Support vector machines for speaker and language recognition