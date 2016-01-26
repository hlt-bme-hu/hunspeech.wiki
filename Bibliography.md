# Courses

online http://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-345-automatic-speech-recognition-spring-2003/

Digital signal processing (if you're interested in the basics)
https://www.coursera.org/course/dsp

offline http://www.inf.ed.ac.uk/teaching/courses/asr/

# Papers

For notes on most of these, see nessi6:/home/makrai/olvasmany. By now, the list below is sorted by the first author but feel free to sort it in order of importance.

* Yoshua Bengio, Aaron Courville, and Pascal Vincent (2014) Representation Learning: A Review and New Perspectives
Section 2.1 Speech Recognition and Signal Processing

* Christian Gaida, Patrick Lange, Rico Petrick, Patrick Proba, Ahmed Malatawy... (2014) Comparing Open-Source Speech Recognition **Toolkits**

> HTK in association with the decoders HDecode and Julius, CMU Sphinx with the
decoders pock- etsphinx and Sphinx-4, and the Kaldi toolkit are compared
usability and expense of recognition accuracy

> German and English

> Kaldi providing the most advanced training recipes gives outstanding results
out of the box, the Sphinx toolkit also containing recipes enables good
results in short time. HTK provides the least support and requires much more
time, knowledge and effort to obtain results of the order of the other
toolkits.

* One brief introduction that is available online and **recommended in the Kaldi tutorial** is: M. Gales and S. Young (2007) The Application of Hidden Markov Models in Speech Recognition" Foundations and Trends in Signal Processing 1(3): 195-304

* Mark J. F. Gales, Kate M. Knill, Anton Ragni and Shakti P. Rath (2014) Speech recognition and keyword spotting **for low resource languages**: babel project research at cued

* Gray, A. Jr. and Markel, J. (1976) Distance measures for speech processing

* Gray, Robert M. and Buzo, Andres and Grau, Augustine H. JR. and Matsuyama, Yasuo (1980) Distortion measures for speech processing

* Hynek Hermansky (1994) RASTA processing of speech
for unexpected comunications environment

* Geoffrey Hinton, Li Deng, Dong Yu, George Dahl, Abdel-rahman Mohamed (2012) Deep **Neural** Networks for Acoustic Modeling in Speech Recognition
An overview by four groups: Toronto, Microsoft, Google, IBM


* Le, H.-S., Oparin, I., Allauzen, A., Gauvin, J.-L., and Yvon, F. (2013) Structured output layer neural network language models for speech recognition

* [memkite.com/blog/2015/02/11/deep-learning-for-speech-recognition/](http://memkite.com/blog/2015/02/11/deep-learning-for-speech-recognition/)

* Jose M. Tribolet and Ronald E. Crochiere (1979) Frequency Domain Coding of Speech

## Books


* András **Kornai** (2007) Mathematical Linguistics
chapter 8 Linguistic pattern recognition

* Daniel **Jurafsky** and James H. Martin (2008) Speech and Language Processing, 2nd Edition
Chapter 9: Automatic Speech Recognition (Formerly 7)
Chapter 10: Speech Recognition: Advanced Topics (New Chapter) 

* Dong Yu, Li Deng (2014-15) Automatic Speech Recognition (claims to be the first book on ASR from a DNN perspective)

## Automatic Speech Recognition for Finno-Ugric Languages

[Peter Smit, Juho Leinonen, Kristiina Jokinen, Mikko Kurimo (2016) Automatic Speech Recognition for Northern Sámi with comparison to other Uralic Languages](https://aaltodoc.aalto.fi/bitstream/handle/123456789/19449/A4_smit_peter_2016.pdf?sequence=1)

## Acoustic language identification

* Bing Jiang, Yan Song, Si Wei, Jun-Hua Liu at al (2014) Deep Bottleneck Features for Spoken Language Identification

* Torres-Carrasquillo PA, Singer E, Kohler MA, et al.. (2002) Approaches to language identification using Gaussian mixture models and **shifted delta cepstral features**. In: Proceedings of the Annual Conference of the ISCA         

* L.F. Lamel and J.L. Gauvain (1994) Language Identification Using Phone-based Acoustic Likelihoods

* Wei-Wei Liu (2014) Phonotactic language recognition based on DNN-HMM acoustic model

* Grégoire Montavon (2009) Deep learning for spoken language identification

* M. Sugiyama (1991) Automatic language recognition using acoustic features

* Marc A Zissman and Kay M Berkling (2001) Automatic language identification

## Speaker diarization

https://en.wikipedia.org/wiki/Speaker_diarisation
``Speaker diarisation (or diarization) is the process of partitioning an input audio stream into homogeneous segments according to the speaker identity.``

Speaker diarization includes speech detection and speaker id as well.

A survey paper from 2010: http://www1.icsi.berkeley.edu/~vinyals/Files/taslp2011a.pdf Anguerra et al. 2010

A tool called Lium for diarization: www-lium.univ-lemans.fr/diarization