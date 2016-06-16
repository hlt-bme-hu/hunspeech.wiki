* [Odyssey:](http://www.speakerodyssey.com/) The Speaker and Language Recognition Workshop

# i-Vector

* NIST 2015 Language Recognition i-Vector Machine Learning Challenge [page 1](http://www.signalprocessingsociety.org/technical-committees/list/sl-tc/spl-nl/2015-11/2015-11-iVector/), [page 2](https://ivectorchallenge.nist.gov/)
* bib
  * D. Martinez, Oldricht Plchot, Lukas Burget, Ondrej Glembek and Pavel Matejka (Interspeech, 2011) Language Recognition in iVectors Space
  * seminal paper (behind paywall): Dehak et al.: Front-End Factor Analysis for Speaker Verification (2011) http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5545402

## tool

* [alize](http://www1.i2r.a-star.edu.sg/~alarcher/Softwares.html)
* [MSR Identity Toolbox (With Binaries), matlab](http://research.microsoft.com/en-us/downloads/2476c44a-1f63-4fe0-b805-8c2de395bb2c/)
  * it can also be used for other speech related applications such as language, dialect, and accent identification
  * Seyed Omid Sadjadi, Malcolm Slaney, and Larry Heck, MSR Identity Toolbox v1.0: A MATLAB Toolbox for Speaker-Recognition Research, in Speech and Language Processing Technical Committee Newsletter, IEEE, November 2013
* https://pypi.python.org/pypi/bob.bio.spear
* https://www.idiap.ch/scientific-research/resources/kaldi-ivector

## bob.bio.spear

* mailing list https://groups.google.com/forum/#!forum/bob-devel
* notes following the structure of the [Stable](http://pythonhosted.org/bob.bio.spear/index.html) Version or the [Latest](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.spear/master/index.html) Version of the documentation
  * baselines
    * Setting up your Database
      * [installation.html#databases](https://pythonhosted.org/bob.bio.base/installation.html#databases)
        * [Databases that Implement the Database Interface](https://pythonhosted.org/bob.db.verification.utils/implemented.html#speaker-recognition-databases)
          * MOBIO
          * NIST SRE 2012 Database
          * Voxforge https://github.com/bioidiap/bob.db.voxforge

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