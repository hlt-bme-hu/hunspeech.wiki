# workshop and shared task

* [Odyssey:](http://www.speakerodyssey.com/) The Speaker and Language Recognition Workshop
* NIST 2015 Language Recognition i-Vector Machine Learning Challenge [page 1](http://www.signalprocessingsociety.org/technical-committees/list/sl-tc/spl-nl/2015-11/2015-11-iVector/), [page 2](https://ivectorchallenge.nist.gov/)
* NIST Language Recognition Evaluation [1996--2009](http://www.itl.nist.gov/iad/mig/tests/lre/), [2011](http://www.nist.gov/itl/iad/mig/lre11.cfm), [2015](http://www.nist.gov/itl/iad/mig/lre15.cfm)

# bib

* iVector, seminal paper (behind paywall): 
Dehak et al.: [Front-End Factor Analysis for Speaker Verification (2011)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5545402)
* more readable: D. Martinez, Oldricht Plchot, Lukas Burget, Ondrej Glembek and Pavel Matejka (Interspeech, 2011) Language Recognition in iVectors Space
* Najim Dehak, Pedro A. Torres-Carrasquillo, Douglas Reynolds, Reda Dehak (2011) 
_**Language** recognition via ivectors and dimensionality reduction_ 

# tool

* posts with lists of tools:
  * [quora](https://www.quora.com/What-are-some-speaker-recognition-toolkits)
  * [researchgate](https://www.researchgate.net/post/Can_someone_introduce_me_to_i_vector_approach_for_speaker_recognition)

|                                                                      |             | con            |
|----------------------------------------------------------------------|-------------|----------------|
| [bob](http://idiap.github.io/bob/)                                   | python      |                |
| [kaldi](https://github.com/idiap/kaldi)                              | C++         |                |
| [HTK](http://htk.eng.cam.ac.uk/)                                     | C           |                |
| [CMU-Sphinx](http://cmusphinx.sourceforge.net/)                      | C, Java,... | for developers |
| [sidekit](http://lium.univ-lemans.fr/sidekit/)                       | python      | 2014           |
| [ALIZE](http://www1.i2r.a-star.edu.sg/~alarcher/Softwares.html)      | C++         | 2011           |
| [MSR](https://www.microsoft.com/en-us/download/details.aspx?id=52279) | matlab     | no distribute  |

## table detailed

* [bob](http://idiap.github.io/bob/) -- see the section bellow
* kaldi: see section below
* [HTK](http://htk.eng.cam.ac.uk/)
* [CMU-Sphinx](http://cmusphinx.sourceforge.net/wiki/tutorial)
  * langid by transcribing the signal and calculating a confidence measure
  * not for researches
* sidekit
  * tutorial under construction e.g. http://lium.univ-lemans.fr/sidekit/tutorial/ubmTraining.html
  * Compatibilities: ALIZE, BOSARIS, HTK, LIBSVM
* alize [ivector tutor](https://github.com/dxmtb/speaker-verification-with-style/tree/master/ivector-system)
    * some of the binaries are 32-bit
* [MSR Identity Toolbox (With Binaries), matlab](https://www.microsoft.com/en-us/download/details.aspx?id=52279)
  * you may not distribute the software or derivative works in any form
  * it can also be used for other speech related applications such as language, dialect, and accent identification
  * entire toolbox (Matlab sources, documentation, and windows executables)
  * Seyed Omid Sadjadi, Malcolm Slaney, and Larry Heck, MSR Identity Toolbox v1.0: A MATLAB Toolbox for Speaker-Recognition Research, in Speech and Language Processing Technical Committee Newsletter, IEEE, November 2013

## only speaker

* [GMM speaker identification in matlab](https://github.com/codyaray/speaker-recognition)
* [Speaker recognition in Java](https://github.com/amaurycrickx/recognito)

# [bob](http://idiap.github.io/bob/)

* installed on all Weasley servers
* mailing list https://groups.google.com/forum/#!forum/bob-devel

## [tutor](https://github.com/idiap/bob/wiki/Tutorials)

* audio processing
  * https://github.com/idiap/bob/wiki/Tutorials#audio-signals HDF5, wav
  * Audio Processing User's Guide of bob.ap
* machine learning: Total Variability modeling ... is implemented in
  * deprecated? [bob.learn.em](https://github.com/bioidiap/bob.learn.em) with a nice introduction into these techniques
  * now bob.bio.gmm: [repo](https://github.com/bioidiap/bob.bio.gmm), [documentation](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.gmm/master/index.html). This documentation is still under development.
* bob.bio.spear: [repo](https://github.com/bioidiap/bob.bio.spear), the [Stable](http://pythonhosted.org/bob.bio.spear/index.html) or the [Latest](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.spear/master/index.html) Version of the documentation
* experiment design: see section below
* evaluate error of classification: Methods in the bob.measure module can be used

## experiment design 

* https://groups.google.com/forum/#!searchin/bob-devel/train$20devel$20eval/bob-devel/4XRsQjqYvX8/h3rE4_23_C4J
* [overview](https://pypi.python.org/pypi/bob.spear/1.1.2)

1. Preprocessing (Voice Activity Detection)
2. Feature Extraction
3. UBM Training and Projection (computation of sufficient statistics)
4. Subspace Training and Projection (for ISV, JFA and I-Vector modeling)
5. Conditioning and Compensation (for I-Vector modeling)
6. **Model** Enrollment. Model enrollment defines the stage, where several (projected or compensated) features of one identity are used to enroll the model for that identity. In the easiest case, the features are simply averaged, and the average feature is used as a model.
7. Scoring. In the final scoring stage, the models are compared to **probe** features and a similarity score is computed for each pair of model and probe. (In most protocols of most databases, all models are compared with all probe files and, hence, the model_id is ignored in bob.db.verification.utils.Database.probe_files().) Some of the models (the so-called **T-Norm-Model**) and some of the probe features (so-called **Z-Norm-probe-features**) are split up, so they can be used to normalize the scores later on. (ZT score normalization is described in Roland Auckenthaler, Michael Carey, Harvey Lloyd-Thomas (2000) _Score Normalization for Text-Independent Speaker Verification Systems_)
8. Fusion. The fusion of scores from different systems is done using logistic regression that should be trained normally on the **development** scores.

## bob.bio.base ([repo](https://github.com/bioidiap/bob.bio.base), [documentation](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.base/master/index.html))

Running Biometric Recognition Experiments

## database

* [database interfaces](https://github.com/idiap/bob/wiki/Tutorials#database-interfaces)

### implemented in bob.db

* [Databases that Implement the Database Interface](https://pythonhosted.org/bob.db.verification.utils/implemented.html#speaker-recognition-databases)
  * MOBIO -- bimodal (audio and video) -- [pythonhosted](http://pythonhosted.org/bob.db.mobio/) [github](https://github.com/bioidiap/bob.db.mobio)
  * NIST SRE 2012 Database [pythonhosted](http://pythonhosted.org/bob.db.nist_sre12/) [github](https://github.com/bioidiap/bob.db.nist_sre12)
  * Voxforge [pythonhosted](http://pythonhosted.org/bob.db.voxforge/) github](https://github.com/bioidiap/bob.db.voxforge)
    * transcribed speech for use with Free and  Open Source Speech Recognition Engines (on Linux, Windows and Mac)

`~/.bob_bio_databases.txt` should contain 

    [YOUR_VOXFORGE_WAV_DIRECTORY] = /mnt/store/hlt/Speech/VoxForge/bob.bio.spear

### custom

* https://groups.google.com/forum/#!topic/bob-devel/e4kNR-WCTQE
* the [configuration file](http://pythonhosted.org/bob.bio.base/implementation.html#configuration-files) works as command line option as well. This is documented in [bob.bio.base](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.base/master/index.html)
* http://pythonhosted.org/bob.db.verification.filelist/guide.html
* [three different options](http://pythonhosted.org/bob.bio.base/more.html#running-experiments-part-ii)

## baseline experiments

```bash
makrai@ron:~$ source ~/tool/python/venv/bin/activate
(venv)makrai@ron:~$ time python -m bob.bio.base.script.verify -d voxforge -p energy-2gauss -e mfcc-60 -a ivec-plda-voxforge -s /mnt/store/makrai/project/speech/data/spear/ -L
```

* [bob.bio.base/experiments](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.base/master/experiments.html)
* [bob.bio.spear/baselines](http://pythonhosted.org/bob.bio.spear/baselines.html)
* Running in Parallel 
  * [base, long](https://pythonhosted.org/bob.bio.base/experiments.html#running-in-parallel) 
  * [spear, short](http://pythonhosted.org/bob.bio.spear/baselines.html#running-in-parallel)
* bob.bio.base/experiments
  * Command Line Options to change Default Behavior
    * Re-using Parts of Experiments
    * Database-dependent Arguments: development and evaluation set; ZT score normalization
    * Calibration: training the score calibration on the scores of the 'dev' group and execute it to all available groups
    * Unsuccessful Preprocessing
  * [score-level-fusion](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.base/master/more.html#score-level-fusion-of-different-algorithms-on-the-same-database)
  * Finding the Optimal Configuration with bin/grid_search.py

# Kaldi

## Why Kaldi?

Among existing speech tools, Kaldi seems to be the best choice
* it performs best in Gaida et al (2014) who compare it to HTK (in association with the decoders HDecode and Julius) and CMU Sphinx (with the decoders pockets phinx and Sphinx-4). HTK is mentioned in the Kaldi documentation as a serious alternative.
* it is C++ (the others are in C or seem to be mixed)

## tutor
  * http://kaldi-asr.org/doc/tutorial.html, especially
    * http://kaldi-asr.org/doc/io_tut.html
    * http://kaldi-asr.org/doc/data_prep.html

## installation

* official site of Kaldi is http://kaldi-asr.org/
* code https://github.com/kaldi-asr/kaldi 
* Software required to install and run Kaldi: http://kaldi-asr.org/doc/dependencies.html

## kaldi-ivector

* [repo](https://github.com/idiap/kaldi-ivector) (or https://www.idiap.ch/scientific-research/resources/kaldi-ivector)

* speaker recognition, ivector: https://groups.google.com/forum/#!topic/kaldi-help/FwTH0WMuGFc

## neural speech recognition 

* http://www.cs.cmu.edu/~ymiao/kaldipdnn.html
* http://kaldi-asr.org/doc/dnn.html
* nnet3
* I don't know what the relation between these is

# shifted delta cepstra (SDC) in matlab

<a href="http://www.mathworks.com/matlabcentral/fileexchange/31478-shifted-delta-coefficients--sdc--computation-from-mel-frequency-cepstral-coefficients--mfcc-" target="_blank">SDC</a> based on the <a href="http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/voicebox.html" target="_blank">VOICEBOX</a> Speech Processing Toolbox for MATLAB

# Bibliography

* Bing Jiang, Yan Song, Si Wei, Jun-Hua Liu at al (2014) Deep Bottleneck Features for Spoken Language Identification

* L.F. Lamel and J.L. Gauvain (1994) Language Identification Using Phone-based Acoustic Likelihoods

* Wei-Wei Liu (2014) Phonotactic language recognition based on DNN-HMM acoustic model

* Grégoire Montavon (2009) Deep learning for spoken language identification

* M. Sugiyama (1991) Automatic language recognition using acoustic features

* Marc A Zissman and Kay M Berkling (2001) Automatic language identification

### Shifted delta cepstral features

* Torres-Carrasquillo PA, Singer E, Kohler MA, et al.. (2002) Approaches to language identification using Gaussian mixture models and shifted delta cepstral features. In: Proceedings of the Annual Conference of the ISCA         

* W.M. Campbell, J.P. Campbell, D.A. Reynolds, E. Singer, P.A. Torres-Carrasquillo (2004) Support vector machines for speaker and language recognition