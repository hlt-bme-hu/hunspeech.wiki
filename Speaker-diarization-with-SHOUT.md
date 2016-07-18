# Manual evaluation

## Jewel data:
* /mnt/store/home/hlt/Speech/SHOUT_eval/data/CD_4_Track_04.wav
* 8 min, runtime: 1.41 min
* segments: /mnt/store/home/hlt/Speech/SHOUT_eval/joined_segments/CD_4_Track_04
* SAD: accurate, segmentation: 2*5 seconds false new speakers, 3min + 10 sec correct

## Nemzetiség rádió
* ~/Proj/diarization/shout/data2/20160301_120000_4_process_0_20.wav
* 20 min
* Fairly accurate (with 10-15 seconds of random mixed groups + some dialog with similar voices get grouped together)

# Evaluation on annotated data

* Annotation is performed using Praat
* Evaluation is performed using md-eval-v12.pl (NIST MD-eval-v21 DER evaluation script, 2006), after converting Praat-Textgrid to RTTM format
