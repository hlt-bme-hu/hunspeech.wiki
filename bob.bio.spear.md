This page is about the python2 package bob.bio.spear that implements iVectors i.a. that are mainstream both in speaker and language recognition. The package is installed on all Weasley servers.

* mailing list https://groups.google.com/forum/#!forum/bob-devel

# notes

following the structure of the [Stable](http://pythonhosted.org/bob.bio.spear/index.html) Version or the [Latest](https://www.idiap.ch/software/bob/docs/latest/bioidiap/bob.bio.spear/master/index.html) Version of the documentation

## baselines

* Setting up your Database
  * [installation.html#databases](https://pythonhosted.org/bob.bio.base/installation.html#databases) `~/.bob_bio_databases.txt` should be `[YOUR_VOXFORGE_WAV_DIRECTORY] = /mnt/store/hlt/Speech/VoxForge/bob.bio.spear`
    * [Databases that Implement the Database Interface](https://pythonhosted.org/bob.db.verification.utils/implemented.html#speaker-recognition-databases)
      * MOBIO
      * NIST SRE 2012 Database
      * Voxforge https://github.com/bioidiap/bob.db.voxforge `/mnt/store/hlt/Speech/**VoxForge**/`, transcribed speech for use with Free and  Open Source Speech Recognition Engines (on Linux, Windows and Mac)
* [Running Baseline Experiments](http://pythonhosted.org/bob.bio.spear/baselines.html#running-baseline-experiments)
`ron:/usr/local/lib/python2.7/dist-packages$ python -m bob.bio.base.script.verify`
* [The Algorithms](http://pythonhosted.org/bob.bio.spear/baselines.html#the-algorithms)
  * [Evaluation Results](http://pythonhosted.org/bob.bio.spear/baselines.html#evaluation-results)
  * Experiments on different databases

## [experiments](https://pythonhosted.org/bob.bio.base/experiments.html)

* [Biometric](https://pythonhosted.org/bob.bio.base/experiments.html#bob-bio-base-experiments)
  * Running in Parallel TODO. Two descriptions: [long](https://pythonhosted.org/bob.bio.base/experiments.html#running-in-parallel) [short](http://pythonhosted.org/bob.bio.spear/baselines.html#running-in-parallel)
  * Command Line Options to change Default Behavior
    * Re-using Parts of Experiments
    * Database-dependent Arguments: development and evaluation set; ZT score normalization
  * Other Arguments
    * Calibration: training the score calibration on the scores of the 'dev' group and execute it to all available groups
    * Unsuccessful Preprocessing
* [evaluate](https://pythonhosted.org/bob.bio.base/experiments.html#bob-bio-base-evaluate)