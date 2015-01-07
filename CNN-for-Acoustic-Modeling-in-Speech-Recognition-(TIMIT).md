## Prepare corpus and wav.scp
For TIMIT, `wav.scp` looks like:
```
test-dr1-faks0-si0943 /share/corpus/timit/wavfile/test-dr1-faks0-si943.wav  
test-dr1-faks0-si1573 /share/corpus/timit/wavfile/test-dr1-faks0-si1573.wav 
test-dr1-faks0-si2203 /share/corpus/timit/wavfile/test-dr1-faks0-si2203.wav 
test-dr1-faks0-sx0043 /share/corpus/timit/wavfile/test-dr1-faks0-sx43.wav   
test-dr1-faks0-sx0133 /share/corpus/timit/wavfile/test-dr1-faks0-sx133.wav  
test-dr1-faks0-sx0223 /share/corpus/timit/wavfile/test-dr1-faks0-sx223.wav  
train-dr8-mtcs0-sx0442 /share/corpus/timit/wavfile/train-dr8-mtcs0-sx442.wav
```

## Prepare fbank features in KALDI
Use `compute-fbank-feats` to extract fbank features. In this example, I choose `--num-mel-bins` to be 64:

```zsh
ls -al
FEAT_DIR="/share/corpus/timit/feature/kaldi/fbank.64/"
mkdir $FEAT_DIR
compute-fbanks-feats --num-mel-bins=64 scp:wav.scp ark,scp:$FEAT_DIR/feat.ark,$FEAT_DIR/feat.scp
```

## Start training
Prepare the following files:
* In `scp/`
  * train.fbank.64.scp
  * dev.fbank.64.scp
* In `pdf/`
  * train.pdf.txt
  * dev.pdf.txt
* In `$FEAT_DIR` 
  * feat.scp
  * feat.ark

### Note that
* The input acoustic feature is **3 x 64 x 16** dimension per frame, because I use
  * `add-deltas scp:- ark:-`  (**3 x** ... )
  * `splice-feats --left-context=10 --right-context=5 ark:- ark:-`  (... **x 16**)
* I split 64-dimensional fbank into 4 separate frequency bands (**3 x 64** => **12 x 16**).
But one need to `select-feats` and `splice-feats` first, and then `add-deltas`.
Therefore, in the following script, I use `--input-dim 12x16x16`.
* `data-statistics --input-dim 3072 "ark:$ark1" $norm --normalize 2` should be run once.
It collects mean and variance for each dimension. (3072 = 12 x 16 x 16)
* I use `--output-dim 2425` since the number of senones in HMM is `2425`.
* Must use 64-bit version of `paste-feats`. 32-bit version of it will somehow crash when data is too big.

```bash
#!/bin/bash -e
dir=exp/new-cnn-6
mkdir -p $dir

# small="| head -n 1"
ctx="--left-context=10 --right-context=5"
noargs="--print-args=false"

# dimension of fbank = 64
GetFeats="cat scp/__SET__.fbank.64.scp $small"
SelectFeats="select-feats $noargs"
SpliceFeats="splice-feats $noargs $ctx ark:- ark:-"
AddDeltas="add-deltas $noargs ark:- ark:-"
Paste="/share/tools/kaldi-trunk/src/featbin/paste-feats $noargs"

band_1="$GetFeats | $SelectFeats  0-15 scp:- ark:- | $SpliceFeats | $AddDeltas"
band_2="$GetFeats | $SelectFeats 16-31 scp:- ark:- | $SpliceFeats | $AddDeltas"
band_3="$GetFeats | $SelectFeats 32-47 scp:- ark:- | $SpliceFeats | $AddDeltas"
band_4="$GetFeats | $SelectFeats 48-63 scp:- ark:- | $SpliceFeats | $AddDeltas"

feats="exec bash -c '$Paste $noargs ark:<($band_1) ark:<($band_2) ark:<($band_3) ark:<($band_4) ark:-'"

pdfs="cat pdf/__SET__.pdf.txt $small"

ark1=${feats//__SET__/train}
ark2=${feats//__SET__/dev}

pdf1=${pdfs//__SET__/train}
pdf2=${pdfs//__SET__/dev}

model_init=$dir/cnn.init.xml
# model_out=$dir/cnn.mature.xml.1
# model_init=$dir/cnn.mature.xml.1
model_out=$dir/cnn.mature.xml.1

struct="--struct 30x3x3-30x3x3-30x3x3-2s-2047-2047"
dim="--input-dim 12x16x16"
norm=material/timit.12x16x16.norm
data-statistics --input-dim 3072 "ark:$ark1" $norm --normalize 2

# ===================
# ===== nn-init =====

nn-init $struct $dim --output-dim 2425 -o $model_init

# ====================
# ===== nn-train =====

echo "additional args: $@"

opts="$dim --batch-size 256 --cache 1024 --learning-rate 0.1 --normalize 2 --nf $norm"
nn-train "ark:$ark1,$pdf1" $model_init "ark:$ark2,$pdf2" $model_out $opts --save-model-per-epoch true $@

# ======================
# ===== nn-predict =====

nn-predict $dim "ark:$ark1,$pdf1" $model_mature --silent true --output 2
```

Example2

```bash
#!/bin/bash -e

PATH=$PATH:/home/boton/libdnn/bin/

# dir=/share/Research/2014.1127.timit.libdnn/
dir=exp/new-cnn-7
mkdir -p $dir

# small="| head -n 1"
ctx="--left-context=39 --right-context=24"
noargs="--print-args=false"

# dimension of fbank = 64
GetFeats="cat scp/__SET__.fbank.64.scp $small"
SelectFeats="select-feats $noargs"
SpliceFeats="splice-feats $noargs $ctx scp:- ark:-"
AddDeltas="add-deltas $noargs ark:- ark:-"
Paste="/share/tools/kaldi-trunk/src/featbin/paste-feats $noargs"

feats="$GetFeats | $SpliceFeats | $AddDeltas"

pdfs="cat pdf/__SET__.pdf.txt $small"

ark1=${feats//__SET__/train}
ark2=${feats//__SET__/dev}

pdf1=${pdfs//__SET__/train}
pdf2=${pdfs//__SET__/dev}

model_init=$dir/cnn.init.xml
model_out=$dir/cnn.mature.xml.1

struct="--struct 40x5x5-40x5x5-2s-40x3x3-40x3x3-2s-40x3x3-40x3x3-2s-4095-4095"
dim="--input-dim 3x64x64"
norm=material/timit.3x64x64.norm
data-statistics --input-dim 12288 "ark:$ark1" $norm --normalize 2

# ===================
# ===== nn-init =====

nn-init $struct $dim --output-dim 2425 -o $model_init

# ====================
# ===== nn-train =====

echo "additional args: $@"

opts="$dim --batch-size 256 --cache 1024 --learning-rate 0.1 --normalize 2 --nf $norm"
nn-train "ark:$ark1,$pdf1" $model_init "ark:$ark2,$pdf2" $model_out $opts --save-model-per-epoch true $@

# ======================
# ===== nn-predict =====

# model_mature=$dir/$dir/cnn.mature.dropout.xml.3
# nn-predict $dim "ark:$ark1,$pdf1" $model_mature --silent true --output 2
```