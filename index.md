---
layout: default
title: Beyond the Beat
---


<p class="eyebrow">AUDIO FEATURES · FIVE MUSIC GENRES</p>
<p class="lede">I wanted to see whether a song's audio features can help predict its genre.
I compared five genres, built two models, and checked them on songs by artists that were not in training.</p>
<p class="byline">By tunabenson · DSC 80, UC San Diego</p>
<div class="findings"><div><strong>4,887</strong><span>songs after cleaning</span></div>
<div><strong>0.735</strong><span>final model test macro F1</span></div>
<div><strong>+0.267</strong><span>macro F1 improvement</span></div></div>
<nav class="contents" aria-label="Report sections"><a href="#introduction">Introduction</a><a href="#data-cleaning-and-exploratory-data-analysis">Data Cleaning and Exploratory Data Analysis</a><a href="#assessment-of-missingness">Assessment of Missingness</a><a href="#hypothesis-testing">Hypothesis Testing</a><a href="#framing-a-prediction-problem">Framing a Prediction Problem</a><a href="#baseline-model">Baseline Model</a><a href="#final-model">Final Model</a><a href="#fairness-analysis">Fairness Analysis</a></nav>

<section id="introduction"><h2>Introduction</h2>
<p><strong>How do energy and acousticness differ across classical, jazz, hip-hop, metal,
and techno? Can audio features predict the genre of songs by artists the model has not seen before?</strong></p>
<p>I picked these five genres because they give me different kinds of music to compare.
I expected differences in intensity, acoustic sound, and rhythm. This could be useful
for music discovery, but these are starting ideas, not rules for every song in a genre.</p>
<p>I use the Spotify files provided by the course. The track file has
114,000 rows and 114 genre labels. The artist file has
1,162,095 rows. My five genres start with 5,000 track rows and end
with <strong>4,887 different track IDs</strong> after cleaning.</p>
<p>The main columns are <code>track_id</code>, which identifies recordings, and
<code>track_genre</code>, the label I predict. <code>energy</code> measures how intense
a song sounds, and <code>acousticness</code> estimates how likely it is acoustic; both
use a 0-1 scale. I also look at danceability, tempo in BPM, song length, and other audio
scores. These scores describe songs, not how good the songs are.</p>
<p>Each raw genre has 1,000 rows. That does not tell me which genres are most popular
on Spotify. The labels may also be imperfect: for example, the classical category
includes more than Western orchestral music. My conclusions apply to these five
labels in this dataset, not all music.</p></section>

<section id="data-cleaning-and-exploratory-data-analysis"><h2>Data Cleaning and Exploratory Data Analysis</h2>
<p>I want one row per recording with one genre label. I leave out
17 IDs that have more than one of my selected
genre labels (34 rows). Instead of choosing
a label at random, I keep the task to songs with one clear label. A song can still
belong to multiple genres in real life. I also remove
79 extra copies of IDs that have
the same label, after checking that their audio values agree.</p>
<p>I remove the extra CSV index column and mark blank text as missing. I keep valid
zero scores, such as a popularity score of zero. I treat zero tempo or meter estimates
as unavailable, convert song length to minutes, and keep long songs rather than
dropping them just because they are unusual. I keep the original release dates and
record whether each gives a year, month, or full date. I do not assume a year-only
date gives an exact release day.</p>
<p>To add artist information, I match the first listed artist after making names
consistent in capitalization, spaces, and text format. I only use a match if the name
points to one artist ID. If it points to two different IDs, I cannot tell which one
to use. A left join keeps all cleaned songs even when the match fails:
4,601 songs match,
250 have more than one possible artist ID,
and 36 have no matching name.
I keep the missing information and do not give artist details to the prediction model.</p>
<h3>The cleaned data</h3><div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>Song</th>
      <th>Genre</th>
      <th>Energy</th>
      <th>Acousticness</th>
      <th>Minutes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Zara Zara</td>
      <td>classical</td>
      <td>0.268</td>
      <td>0.593</td>
      <td>4.971</td>
    </tr>
    <tr>
      <td>Zara Zara - Lofi</td>
      <td>classical</td>
      <td>0.638</td>
      <td>0.581</td>
      <td>3.657</td>
    </tr>
    <tr>
      <td>Vaseegara</td>
      <td>classical</td>
      <td>0.293</td>
      <td>0.596</td>
      <td>4.986</td>
    </tr>
    <tr>
      <td>Zara Zara - LoFi Chill</td>
      <td>classical</td>
      <td>0.308</td>
      <td>0.581</td>
      <td>6.462</td>
    </tr>
    <tr>
      <td>Zara Zara</td>
      <td>classical</td>
      <td>0.268</td>
      <td>0.593</td>
      <td>4.971</td>
    </tr>
  </tbody>
</table></div>
<h3>Looking at one variable at a time</h3>
<figure class="chart"><iframe src="assets/energy_distribution.html"
      title="Energy covers almost the whole 0-1 scale. This plot combines my five genres, so it does not describe all Spotify songs." loading="lazy" height="520"></iframe>
      <figcaption>Energy covers almost the whole 0-1 scale. This plot combines my five genres, so it does not describe all Spotify songs.</figcaption></figure>
<figure class="chart"><iframe src="assets/acousticness_distribution.html"
      title="Many songs have acousticness near either 0 or 1. One average would hide that split, so I also compare genres." loading="lazy" height="520"></iframe>
      <figcaption>Many songs have acousticness near either 0 or 1. One average would hide that split, so I also compare genres.</figcaption></figure>
<h3>Comparing variables</h3>
<figure class="chart"><iframe src="assets/energy_by_genre.html"
      title="Metal and techno tend to have higher energy, while classical and jazz have lower medians. There is still plenty of variation within each genre." loading="lazy" height="520"></iframe>
      <figcaption>Metal and techno tend to have higher energy, while classical and jazz have lower medians. There is still plenty of variation within each genre.</figcaption></figure>
<figure class="chart"><iframe src="assets/energy_vs_acousticness.html"
      title="Classical and jazz tend to be more acoustic and lower-energy, while metal and techno tend toward the opposite. The overlap shows that two features will not perfectly identify every genre." loading="lazy" height="520"></iframe>
      <figcaption>Classical and jazz tend to be more acoustic and lower-energy, while metal and techno tend toward the opposite. The overlap shows that two features will not perfectly identify every genre.</figcaption></figure>
<h3>Averages by genre</h3><div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>Genre</th>
      <th>Songs</th>
      <th>Mean energy</th>
      <th>Mean acousticness</th>
      <th>Mean danceability</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>classical</td>
      <td>917</td>
      <td>0.189</td>
      <td>0.924</td>
      <td>0.380</td>
    </tr>
    <tr>
      <td>jazz</td>
      <td>988</td>
      <td>0.353</td>
      <td>0.715</td>
      <td>0.509</td>
    </tr>
    <tr>
      <td>hip-hop</td>
      <td>991</td>
      <td>0.682</td>
      <td>0.195</td>
      <td>0.736</td>
    </tr>
    <tr>
      <td>techno</td>
      <td>999</td>
      <td>0.747</td>
      <td>0.081</td>
      <td>0.684</td>
    </tr>
    <tr>
      <td>metal</td>
      <td>992</td>
      <td>0.841</td>
      <td>0.037</td>
      <td>0.465</td>
    </tr>
  </tbody>
</table></div>
<p>Metal has the highest average energy, and classical has the highest average
acousticness. Hip-hop and techno are more danceable on average than metal, even though
all three tend to be energetic. This gives me a reason to try combinations of rhythm
and energy in the final model.</p></section>

<section id="assessment-of-missingness"><h2>Assessment of Missingness</h2>
<div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>Column</th>
      <th>Missing values</th>
      <th>Missing (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>tempo</td>
      <td>1063</td>
      <td>21.752</td>
    </tr>
    <tr>
      <td>time_signature</td>
      <td>1</td>
      <td>0.020</td>
    </tr>
    <tr>
      <td>artist_id</td>
      <td>286</td>
      <td>5.852</td>
    </tr>
    <tr>
      <td>artist_followers</td>
      <td>286</td>
      <td>5.852</td>
    </tr>
    <tr>
      <td>artist_popularity</td>
      <td>286</td>
      <td>5.852</td>
    </tr>
    <tr>
      <td>artist_genres</td>
      <td>286</td>
      <td>5.852</td>
    </tr>
  </tbody>
</table></div>
<p>I check every column with missing values among the songs I kept. The four artist
columns are missing on exactly the same rows because the join did not work. I test
that set of missing rows once, rather than counting the same result four times. An
empty artist-genre list is kept as a list; it is not the same as a failed join.</p>
<p><strong>Tempo:</strong> its missingness depends on genre in the tests below. This
is consistent with <strong>MAR</strong>, where missingness is related to information
I can observe. But <strong>NMAR</strong> is possible too: a song with an unclear beat
may be harder to give a tempo estimate. Missingness could then depend on the rhythm
I cannot measure. A confidence score for beat detection could help explain it.</p>
<p><strong>Time signature:</strong> there is only one missing estimate, so I cannot
say much about its mechanism. An unclear meter could be an NMAR reason for an unavailable
estimate. I would want a measure of confidence in the meter estimate. A large p-value
with one missing value does not prove <strong>MCAR</strong>, which would mean missingness
is unrelated to observed or missing values.</p>
<p><strong>Artist columns:</strong> missingness comes from the matching rule and can
be explained using the artist name and join result. It is missing by design after
the join, or MAR when I account for that observed information. I cannot conclude
that unknown follower counts caused the join to fail. Artist IDs in both files
would help avoid this problem.</p>
<p>For each of the three sets of missing rows, I compare genre, release-date detail,
and song length. <strong>H0:</strong> the comparison variable has the same distribution
in missing and present rows. <strong>H1:</strong> they differ. I use <strong>TVD</strong>
to compare category proportions and the <strong>absolute difference in means</strong>
for song length. I shuffle missing/present labels 5,000 times, keep group sizes fixed,
and use alpha 0.05. I also apply a <strong>Holm adjustment</strong> because running nine
tests increases the chance of finding a difference by accident.</p>
<figure class="chart"><iframe src="assets/tempo_missingness.html"
      title="Missing tempo is more common in some genres than others. This shows a pattern, but not the reason the values went missing." loading="lazy" height="520"></iframe>
      <figcaption>Missing tempo is more common in some genres than others. This shows a pattern, but not the reason the values went missing.</figcaption></figure>
<p>Tempo versus genre has <strong>TVD = 0.252</strong> and adjusted
<strong>p = 0.00180</strong>. Release-date detail also has evidence of a relationship
(adjusted <strong>p = 0.00180</strong>). The song-length comparison does not reject
H0 after adjustment (<strong>p = 0.11898</strong>). That means I do not have
enough evidence of a relationship with song length using this statistic, not that
I have proved independence. Artist-column missingness versus genre has adjusted
<strong>p = 0.00180</strong>.</p>
<details><summary>All missingness test results</summary><div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>missing_column</th>
      <th>comparison</th>
      <th>statistic</th>
      <th>observed</th>
      <th>p_value</th>
      <th>p_holm</th>
      <th>reject_0.05</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>tempo</td>
      <td>track_genre</td>
      <td>TVD</td>
      <td>0.252</td>
      <td>0.000</td>
      <td>0.002</td>
      <td>True</td>
    </tr>
    <tr>
      <td>tempo</td>
      <td>release_precision</td>
      <td>TVD</td>
      <td>0.082</td>
      <td>0.000</td>
      <td>0.002</td>
      <td>True</td>
    </tr>
    <tr>
      <td>tempo</td>
      <td>duration_minutes</td>
      <td>absolute mean difference</td>
      <td>0.172</td>
      <td>0.024</td>
      <td>0.119</td>
      <td>False</td>
    </tr>
    <tr>
      <td>time_signature</td>
      <td>track_genre</td>
      <td>TVD</td>
      <td>0.798</td>
      <td>0.390</td>
      <td>0.986</td>
      <td>False</td>
    </tr>
    <tr>
      <td>time_signature</td>
      <td>release_precision</td>
      <td>TVD</td>
      <td>0.498</td>
      <td>1.000</td>
      <td>1.000</td>
      <td>False</td>
    </tr>
    <tr>
      <td>time_signature</td>
      <td>duration_minutes</td>
      <td>absolute mean difference</td>
      <td>1.559</td>
      <td>0.329</td>
      <td>0.986</td>
      <td>False</td>
    </tr>
    <tr>
      <td>artist_followers</td>
      <td>track_genre</td>
      <td>TVD</td>
      <td>0.262</td>
      <td>0.000</td>
      <td>0.002</td>
      <td>True</td>
    </tr>
    <tr>
      <td>artist_followers</td>
      <td>release_precision</td>
      <td>TVD</td>
      <td>0.109</td>
      <td>0.000</td>
      <td>0.002</td>
      <td>True</td>
    </tr>
    <tr>
      <td>artist_followers</td>
      <td>duration_minutes</td>
      <td>absolute mean difference</td>
      <td>0.215</td>
      <td>0.112</td>
      <td>0.448</td>
      <td>False</td>
    </tr>
  </tbody>
</table></div></details>
<p>The course changed parts of this dataset, and I do not know exactly why values
were removed. The explanations above are possibilities. Permutation tests alone
cannot prove MAR or rule out NMAR.</p></section>

<section id="hypothesis-testing"><h2>Hypothesis Testing</h2>
<p>I test whether metal has higher mean energy than techno. <strong>H0:</strong> the
two genres have the same energy distribution, including the same mean, so shuffling
their labels is reasonable. <strong>H1:</strong> metal has higher mean energy.
The statistic is <strong>mean metal energy minus mean techno energy</strong>.
Larger positive differences support H1.</p>
<p>I use 5,000 permutations, seed 80, and alpha 0.05. The observed difference is
<strong>0.0938</strong> and <strong>p = 0.00020</strong>,
so I <strong>reject H0</strong>. I add 1 to the count of shuffled differences at least
as large as the observed difference and divide by 5,001. This stops me from reporting
a simulated p-value of zero.</p>
<figure class="chart"><iframe src="assets/energy_permutation.html"
      title="The line shows the actual metal-minus-techno difference. The histogram shows the differences after shuffling genre labels under H0." loading="lazy" height="520"></iframe>
      <figcaption>The line shows the actual metal-minus-techno difference. The histogram shows the differences after shuffling genre labels under H0.</figcaption></figure>
<p>Songs by the same artist may be related. As an extra check, I average energy within
454 artist groups and give each group equal weight. I use groups
that have only metal or only techno songs in this comparison. The difference is
<strong>0.0491</strong> with <strong>p = 0.00020</strong>.
This supports the same pattern, but it compares artist groups rather than songs.
I chose the question after looking at the plots, and neither test shows that genre
causes energy.</p></section>

<section id="framing-a-prediction-problem"><h2>Framing a Prediction Problem</h2>
<p>I predict <code>track_genre</code> for the five selected genres. This is
<strong>multiclass classification</strong>, since the categories have no numeric order.
At prediction time, the song's audio has been measured but its genre is unknown.
I use audio features and song length, and leave out artist names, IDs, titles,
artist genre tags, popularity, release information, and join results.</p>
<p>My main metric is <strong>macro F1</strong>. It gives each genre equal weight and
considers both incorrect predictions and songs from a genre that the model misses.
I also report accuracy, recall by genre, and a confusion matrix.</p>
<p>I keep all credited artists, including connected collaborators, on one side of the
train/test split. This checks whether the model works on artists it has not seen,
rather than recognizing artists from training. The final split has
<strong>4,113 training songs</strong> and
<strong>774 test songs</strong>, with no credited artist-name
overlap. I aimed for about 20% in testing, but large artist groups make an even split
hard. I chose the closest of 200 seeded candidates using label counts, not model scores.</p>
<div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>genre</th>
      <th>train</th>
      <th>test</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>classical</td>
      <td>857</td>
      <td>60</td>
    </tr>
    <tr>
      <td>jazz</td>
      <td>731</td>
      <td>257</td>
    </tr>
    <tr>
      <td>hip-hop</td>
      <td>852</td>
      <td>139</td>
    </tr>
    <tr>
      <td>techno</td>
      <td>847</td>
      <td>152</td>
    </tr>
    <tr>
      <td>metal</td>
      <td>826</td>
      <td>166</td>
    </tr>
  </tbody>
</table></div>
<p>I use three-fold cross-validation within training to choose settings: I train on
two parts and check predictions on the third, repeating this for all three parts.
Artist groups stay separate in those folds too. Filling missing values and encoding categories
happen inside each training fold. Both models use the same test set, and I only
check it after choosing the final settings. Name matching can still miss aliases
or group two different artists who share a name.</p></section>

<section id="baseline-model"><h2>Baseline Model</h2>
<p>I start with <strong>energy and acousticness</strong>: two quantitative, or number-valued, inputs,
with no ordinal or nominal inputs. The Pipeline selects the columns, fills missing
values with training medians if needed, scales the inputs, and fits logistic regression.
Scaling helps put the features on a comparable scale for this regularized model.
I use C = 1 and allow up to 2,000 iterations.</p>
<p>The mean training-fold macro F1 is
<strong>0.323</strong>.
Test macro F1 is <strong>0.468</strong>, and test accuracy is
<strong>0.499</strong>. This is a useful starting point, but two
features do not separate all five genres well. The model comparison below also
includes a dummy that always picks the most common training genre.</p></section>

<section id="final-model"><h2>Final Model</h2>
<p>The final model is a <strong>random forest with 160 trees</strong>. I use ten
quantitative audio/length variables and create five more, giving
<strong>15 quantitative features</strong>, meaning number-valued inputs. I also use
<strong>two nominal features</strong>, mode and time signature, which I treat as categories
with no ranking. There are no ordinal, or ordered-category, features.</p>
<ul><li><strong>Non-acoustic energy = energy * (1 - acousticness).</strong> This combines
high energy with a low chance of being acoustic.</li>
<li><strong>Rhythmic energy = danceability * energy.</strong> This helps describe songs
that are energetic and danceable, rather than just energetic.</li>
<li><strong>Vocal speech = speechiness * (1 - instrumentalness).</strong> This combines
speech-like audio with the estimated presence of vocals.</li>
<li><strong>Key sine and cosine.</strong> These place musical keys around a circle,
so keys 11 and 0 are close rather than far apart.</li></ul>
<p>I fill numeric missing values with training medians and add missing-value indicators.
For the nominal columns, I use the most common training value and one-hot encoding,
ignoring new test categories. All feature creation, preprocessing, and the classifier
are in one sklearn Pipeline.</p>
<p>Before tuning, I set up eight combinations: maximum depth 8 or no fixed limit,
minimum leaf size 1 or 4, and either the square root or 80% of features considered
at a split. These control how detailed the trees can be and how much they can differ.
Three-fold grouped GridSearchCV chose <strong>no fixed depth limit</strong>, a minimum leaf size of
<strong>1</strong>, and <strong>80% of the features</strong>
at each split. The best mean training-fold macro F1 is
<strong>0.713</strong>. I then fit that Pipeline on all training rows.</p>
<div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>Model</th>
      <th>Test macro F1</th>
      <th>Test accuracy</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Dummy</td>
      <td>0.029</td>
      <td>0.078</td>
    </tr>
    <tr>
      <td>Baseline</td>
      <td>0.468</td>
      <td>0.499</td>
    </tr>
    <tr>
      <td>Final</td>
      <td>0.735</td>
      <td>0.753</td>
    </tr>
  </tbody>
</table></div>
<p>The final model improves test macro F1 by <strong>+0.267</strong>.
To check how much that difference might vary, I resample the test artist groups
1,000 times, keeping each group's songs together. The middle 95% of the differences
is <strong>[+0.164, +0.315]</strong>.
The model has more information and can learn more complicated relationships, but I
changed several things together. I cannot say how much each new feature helped on its own.</p>
<figure class="chart"><iframe src="assets/confusion_matrix.html"
      title="Rows are actual genres and columns are predictions. These are results on the same test set of artists that were not in training." loading="lazy" height="520"></iframe>
      <figcaption>Rows are actual genres and columns are predictions. These are results on the same test set of artists that were not in training.</figcaption></figure>
<p>The lowest recall is for <strong>jazz</strong>
(0.599), and the highest is for <strong>metal</strong>
(0.880). The model still makes mistakes. The labels, unresolved artist
aliases, and limited selection of genres also limit how broadly I can apply the results.</p></section>

<section id="fairness-analysis"><h2>Fairness Analysis</h2>
<p>I check whether the final model does worse on songs with <strong>missing tempo</strong>
than on songs with <strong>available tempo</strong>. This compares prediction performance,
not demographic groups. Missing audio information could make the model less useful
for some types of songs.</p>
<div class="table-wrap"><table class="dataframe data-table">
  <thead>
    <tr style="text-align: right;">
      <th>Tempo information</th>
      <th>Test songs</th>
      <th>Macro F1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Missing tempo</td>
      <td>164</td>
      <td>0.692</td>
    </tr>
    <tr>
      <td>Observed tempo</td>
      <td>610</td>
      <td>0.738</td>
    </tr>
  </tbody>
</table></div>
<p><strong>H0:</strong> after accounting for the actual genre, missing/available tempo
labels can be shuffled without changing their relationship with the fixed predictions.
<strong>H1:</strong> songs with missing tempo have lower macro F1.
The statistic is <strong>F1(available tempo) - F1(missing tempo)</strong>, using the
same five genres for each group. The observed gap is <strong>+0.0465</strong>.</p>
<p>I keep the model and predictions fixed and shuffle the group labels 5,000 times
<strong>within each actual genre</strong>. This keeps the genre counts in each group
the same. Otherwise, a gap could come from one group having more songs from harder
genres. At alpha 0.05, <strong>p = 0.54649</strong>, so I
<strong>fail to reject H0</strong>.</p>
<figure class="chart"><iframe src="assets/fairness_permutation.html"
      title="The line shows the actual score gap. The histogram shows shuffled gaps while keeping the number of songs from each genre in each group the same." loading="lazy" height="520"></iframe>
      <figcaption>The line shows the actual score gap. The histogram shows shuffled gaps while keeping the number of songs from each genre in each group the same.</figcaption></figure>
<p>I do not have enough evidence of a lower score for missing-tempo songs after
accounting for genre. This does not prove that the scores are equal or that the model
is fair in every way. Songs by the same artist may still be related, so this song-level
test may make the result look more certain than it is. It also does not show that
missing tempo causes prediction errors.</p></section>

<footer class="report-sources"><h3>Sources and saved work</h3>
<p><a href="https://dsc80.com/proj04/project4-music/">Column descriptions</a> ·
<a href="https://drive.google.com/drive/folders/12YLD_cnfUL_aQjhGifckIcCIrWtt6D7H">Course data</a> ·
<a href="https://dsc80.com/proj04/">Assignment</a></p>
<p>I use seed 80 and 5,000 permutations. The notebook, raw data, model code, and split
records stay outside this public website folder.</p></footer>
