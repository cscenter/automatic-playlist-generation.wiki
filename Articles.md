### [A Comparative Study on Content-Based Music Genre Classification (Tao Li, Mitsunori Ogihara, Qi Li)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/A%20Comparative%20Study%20on%20Content-Based%20Music%20Genre%20Classification%20(Tao%20Li%2C%20Mitsunori%20Ogihara%2C%20Qi%20Li).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Automatic Generation of Social Tags for Music Recommendation (Douglas Eck, Paul Lamere, Thierry Bertin-Mahieux, Stephen Green)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Automatic%20Generation%20of%20Social%20Tags%20for%20Music%20Recommendation%20(Douglas%20Eck%2C%20Paul%20Lamere%2C%20Thierry%20Bertin-Mahieux%2C%20Stephen%20Green).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Evaluating the Quality of Playlists Based on Hand-Crafted Samples (Geoffray Bonnin, Dietmar Jannach)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Evaluating%20the%20Quality%20of%20Playlists%20Based%20on%20Hand-Crafted%20Samples%20(Geoffray%20Bonnin%2C%20Dietmar%20Jannach).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Generating Music Playlists with Hierarchical Clustering and Q-Learning (James King, Vaiva Imbrasaite)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Generating%20Music%20Playlists%20with%20Hierarchical%20Clustering%20and%20Q-Learning%20(James%20King%2C%20Vaiva%20Imbrasaite).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Learning a Gaussian Process Prior for Automatically GeneratingMusic Playlists (John C. Platt, Christopher J. C. Burges, Steven Swenson, Christopher Weare, Alice Zheng)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Learning%20a%20Gaussian%20Process%20Prior%20for%20Automatically%20GeneratingMusic%20Playlists%20(John%20C.%20Platt%2C%20Christopher%20J.%20C.%20Burges%2C%20Steven%20Swenson%2C%20Christopher%20Weare%2C%20%20Alice%20Zheng).pdf)
#### Overview
Authors introduced the new method of generating a kernel for use on Gaussian Process Regression adding the meta-training phase.
#### Features used
 - Genre, 1 value (e.g. Jazz, Reggae, Hip-Hop)
 - Subgenre, 1 value (e.g. Heavy Metal, I’m So Sad and Spaced Out)
 - Style, 1 value (e.g. East Coast Rap, Gangsta Rap, West Coast Rap)
 - Mood, 1 value (e.g. Dreamy, Fun, Angry)
 - Rhythm Type, 1 value (e.g. Straight, Swing, Disco)
 - Rhythm Description, 1 value (e.g. Frenetic, Funky, Lazy)
 - Vocal Code, 1 value (e.g. Instrumental,Male, Female, Duet)

#### Learning method
Meta-learning phase is being done over a large set of existing playlists. Similarity of song in kernel is being measured by equality of features
#### Playlist generation algorithm
Kernel is being learned on large set of predefined playlists. First step is to compute the Gaussian statistics over a set of functions related to one's target. Secondly, one compute the estimation for the kernel parameters
After learning the kernel and achieving the seed vector one computes the hyperparameter for noise, and after that the best-of-n tracks represents the playlist
#### Relevance to our needs
We are not using the existing playlists for learning, and features were assigned by the editors.
#### Useful references
  - T. Minka and R. Picard - Learning how to learn is learning with points sets (fitting the Gaussian Process)

### [Learning a Music Similarity measure on Automatic Annotations with Application to Playlist Generation (Linxing Xiao, Lie Lu, Frank Seide, Jie Zhou)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Learning%20a%20Music%20Similarity%20measure%20on%20Automatic%20Annotations%20with%20Application%20to%20Playlist%20Generation%20(Linxing%20Xiao%2C%20Lie%20Lu%2C%20Frank%20Seide%2C%20Jie%20Zhou).pdf)
#### Overview
Authors introduced the learning similarity measuring technique with kernel-based similarity being optimized with **Non-Negative Quadratic Optimization** (which is mainly based on Gradient Projection)
#### Features used
Authors used annotation techniques from their previous work (Collective annotation of music from multiple semantic categories):
 - Genre, 1-2 values from [Blues, Country, Electronica, Folk, Funk, Gospel, HardRock, Jazz, Pop, Punk, Rap, R&B, Rock-roll, SoftRock]
 - Instrument, 1-5 values from [Acoustic Guitar, Acoustic Piano, Bass, Drum, Electric Guitar, Electric Piano, Harmonica, Horn, Organ, Percussion, Sax, String]
 - Texture, 1-2 values from [Acoustic, Electric, Synthetic]
 - Vocal, 1-2 values from [Group, Male, Female, None]
 - Affective, 1 value from [Positive, Neutral, Negative]
 - Arousal, 1 value from [Strong, Middle, Weak]
 - Rhythm, 1 value from [Strong, Middle, Weak]
 - Tempo, 1 value from [Fast, Moderato, Slow]
 - Tonality, 1 value from [Major, Mixed, Minor]
 - Production, 1 value from [Studio, Live]  

#### Learning method
Kernel based similarity measure
#### Playlist generation algorithm
Rank each track with weighted sum of similarities
#### Relevance to our needs
Should use their previous work for feature extraction
#### Useful references
  - Z. Y. Duan, L. Lu, and C. S Zhang - "Collective annotation of music from multiple semantic categories" (feature extraction)
  - K. Kaji, K. Hirata, and Nagao K. - "A music recommendation system based on annotations about listeners’ preferences and situations" (cousine measure as base line)
  - E. Pampalk, S Dixon, and G. Widmer - "On the evaluation of perceptual similarity measures for music" (low-level song features)
  - Other articles from references section regarding the mid-level music attributes

### [Learning to Embed Songs and Tags for Playlist Prediction (Shuo Chen, Joshua L. Moore, Thorsten Joachims, Douglas Turnbull)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Learning%20to%20Embed%20Songs%20and%20Tags%20for%20Playlist%20Prediction%20(Shuo%20Chen%2C%20Joshua%20L.%20Moore%2C%20Thorsten%20Joachims%2C%20Douglas%20Turnbull).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Playlist Prediction via Metric Embedding (Shuo Chen, Joshua L. Moore, Thorsten Joachims, Douglas Turnbull)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Playlist%20Prediction%20via%20Metric%20Embedding%20(Shuo%20Chen%2C%20Joshua%20L.%20Moore%2C%20Thorsten%20Joachims%2C%20Douglas%20Turnbull).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references

### [Steerable Playlist Generation by Learning Song Similarity From Radio Station Playlists (Franc¸ois Maillet, Douglas Eck, Guillaume Desjardins, Paul Lamere)](https://github.com/cscenter/automatic-playlist-generation/blob/master/Articles/Steerable%20Playlist%20Generation%20by%20Learning%20Song%20Similarity%20From%20Radio%20Station%20Playlists%20(Franc%C2%B8ois%20Maillet%2C%20Douglas%20Eck%2C%20Guillaume%20Desjardins%2C%20Paul%20Lamere).pdf)
#### Overview
#### Features used
#### Learning method
#### Playlist generation algorithm
#### Relevance to our needs
#### Useful references
