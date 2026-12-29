# Gestinfant (ongoing project)

Collaborators: Lucie Greco, Clément François, Judit Gervain, Isabelle Dautriche

## Objective: The goal of this project is to 
(i) examine the neural basis associated with the gesture processing (e.g., pointing and iconic gestures) in infancy, and 
(ii) determine the neurodevelopmental trajectory of gesture processing during the first two years of life using a cross-sectional design.

## Background

The ability to detect communicative signals and distinguish them from other events in the environment is fundamental to social, communicative and language development. Behavioural studies have demonstrated a preference for speech over acoustically comparable non-speech sounds from birth (Vouloumanos & Werker, 2007). Neuroimaging studies further reveal that the newborn brain responds differentially to speech and non-speech signals and is already sensitive to structural regularities within speech (Gervain et al., 2008, 2012; May et al., 2018). Early neural sensitivity to speech is also associated with subsequent vocabulary development (François et al., 2017).

However, human communication is inherently multimodal. Gestures are among the earliest means through which infants communicate referential information, even before the emergence of spoken words, and subsequently become integrated with speech. Caregivers' gesture use is associated with infants' pointing production, which, in turn, predicts subsequent vocabulary development (Liszkowski et al., 2012; Rowe & Goldin-Meadow, 2009). Despite extensive evidence of early neural sensitivity to speech, **when and how the developing brain begins to distinguish gestures from non-communicative bodily movements remains poorly understood.**

In adults, neuroimaging studies have identified partially overlapping neural networks underlying gesture, action and language processing. While the perception of gestures and instrumental actions recruits premotor and inferior parietal regions, the comprehension of symbolic gestures additionally engages inferior frontal and temporal regions implicated in language processing (Xu et al., 2009; Andric et al., 2013). Studies of co-speech gestures further highlight the involvement of inferior frontal and posterior temporal regions in integrating semantic information across gesture and speech (Willems et al., 2007; Özyürek et al., 2007).

In children, similar frontotemporal and parietal networks are recruited during gesture–speech comprehension (Dick et al., 2012). Greater activation in inferior frontal and temporal regions when gestures provide information absent from accompanying speech, compared with redundant gestural information, demonstrates that the developing brain integrates semantic information conveyed through gestures (Demir-Lira et al., 2018).

In infants, fNIRS studies have revealed differential cortical responses to facial and manual movements as early as five months (Lloyd-Fox et al., 2011). EEG studies have demonstrated sensitivity to the referential properties of pointing at eight months (Gredebäck & Melinder, 2010) and evidence of semantic processing of symbolic gestures at 18 months (Sheehan et al., 2007). At two years, communicative and non-communicative gestures elicit differential frontal cortical responses, with neural sensitivity to communicative gestures predicting subsequent receptive language abilities (Smith et al., 2020).

Nevertheless, existing developmental studies have predominantly investigated biological motion, pointing, gesture–referent associations or gesture–speech integration. Few studies have directly examined whether the infant brain differentiates gestures from non-communicative manual actions independently of contextual communicative cues. Furthermore, the neural correlates of iconic gesture perception remain particularly understudied in infancy.

**Our study addresses this gap by investigating the neural correlates of referential gesture perception in 8- and 24-month-old infants using functional near-infrared spectroscopy (fNIRS).**

## Research question
When do infants begin to recognise gestures as signals of social communication?

## Hypotheses
**H1:** Gesture perception recruits both motor and temporoparietal cortices, whereas the perception of non-communicative manual actions recruits motor cortices only.
**H2:** These cortical activation patterns increase with age.


## Participants

We employed a cross-sectional design involving two age groups:

8-month-old infants (n = 30)

24-month-old infants (n = 21)

## Stimuli

The experimental stimuli comprised video recordings of three categories of referential gestures and their corresponding matched non-communicative manual actions:

- Deictic gestures

- Familiar iconic gestures

- Unfamiliar iconic gestures

All stimuli were silent and lasted four seconds each. Gestures and actions were presented in the absence of speech, visible referent objects and recipients to examine whether infants differentiate communicative gestures from non-communicative actions based on the observed bodily movements themselves.

## Experimental design and procedure

The video stimuli were presented in a block design consisting of two experimental conditions: Gesture and Action.

Each block lasted 12 seconds and comprised three consecutive four-second videos.

Participants watched three gesture blocks alternating with three matched action blocks.

The six-block sequence was repeated four times, resulting in a total of 24 experimental blocks.

Experimental blocks were separated by a 12–15-second baseline period featuring an animated video.

An additional 30-second animation was presented after every five or seven blocks to maintain participant engagement.


## fNIRS data acquisition

We used an NIRx NIRScout 8-8 system with a source–detector separation of 3 cm and two wavelengths (760 nm and 850 nm).

The sources and detectors were arranged bilaterally according to the international 10–20 system, forming 20 measurement channels that approximately targeted the motor and temporoparietal cortices.

Raw light intensity signals were recorded at a sampling frequency of 7.81 Hz.


## Preprocessing

The fNIRS data were processed using MNE-Python (version 1.9.0; Larson et al., 2022).

The preprocessing pipeline comprised the following steps:

Conversion of raw light intensity signals to optical density.

Assessment of scalp coupling using the scalp coupling index (SCI ≥ 0.7).

Wavelet-based motion correction.

Conversion of optical density into oxyhaemoglobin (HbO) and deoxyhaemoglobin (HbR) concentrations using the modified Beer–Lambert law.

Band-pass filtering (0.01–0.2 Hz).

Haemodynamic signal enhancement.

Baseline correction using the five-second pre-stimulus period.

Extraction of mean haemodynamic responses over the 17-second post-stimulus-onset period.

**MNE-Python preprocessing script: Coming soon.**

## Data analyses

Task-evoked changes in HbO and HbR concentrations were examined across the 20 measurement channels for each experimental condition and age group.

Channel-wise permutation tests were conducted to assess significant haemodynamic responses relative to baseline. P-values were corrected for multiple comparisons using the false discovery rate (FDR) procedure.

## Results

- Gesture perception at 24 months

Gesture perception elicited a significant haemodynamic response in a channel approximately corresponding to the left temporoparietal cortex (Channel 8; S3_D4; Figure 1), characterised by:

A significant increase in HbO (mean = 2.46, t = 3.85, FDR-corrected p = .02).

A significant decrease in HbR (mean = −1.20, t = −3.18, FDR-corrected p = .04).

Non-communicative actions did not elicit significant activation in the motor or temporoparietal regions examined at 24 months.

- Gesture and action perception at 8 months

Neither gestures nor non-communicative actions elicited significant haemodynamic responses in the motor and temporoparietal regions examined at eight months.

<img width="2260" height="1910" alt="image" src="https://github.com/user-attachments/assets/73ebebe4-8b9d-4f02-a8d7-b84966feb23e" />

**Figure 1.** Grand-averaged haemodynamic responses (HbO in red
and HbR in blue) in 8- and 24-month-old infants during action
and gesture perception at Channel 8 (S3_D4), highlighted in
red in the optode layout. Asterisks indicate significant HbO
increase and HbR decrease relative to baseline in the gesture
condition at 24 months.

## Discussion

**Developmental implications**

The significant left temporoparietal response to gestures at 24 months, but not at eight months, may reflect the development of social-perceptual mechanisms underlying sensitivity to the communicative and semantic properties of bodily movements during early language development.

**Social relevance of gestures**

Previous developmental studies have highlighted the involvement of posterior temporal and temporoparietal regions in processing gestures, social interactions and joint actions (Melinder et al., 2015; Salo et al., 2023; Mateus et al., 2026; Mello et al., 2026).

Our findings suggest that, by 24 months, gestures presented independently of speech, visible referent objects and recipients may nevertheless be perceived as socially relevant signals.

**Semantic relevance of gestures**

In adults, posterior temporal regions have been implicated in the processing of meaningful actions (Binkofski & Buxbaum, 2013).

By 24 months, infants may draw upon their previous experiences with gestures to recognise familiar and potentially unfamiliar gesture forms as communicative movements. Further analyses comparing gesture categories are necessary to determine the contribution of gesture familiarity to this neural response.

**Absence of action-related motor activation**

Previous infant neuroimaging studies have reported motor cortex involvement during the observation of predictable, goal-directed actions, particularly when presented live (Shimada & Hiraki, 2006; Southgate & Vernetti, 2014; Biondi et al., 2016).

In our study, the absence of objects, explicit external goals and live interaction may have limited infants' engagement with the observed actions, potentially explaining the absence of significant action-related motor activation in both age groups.

## Conclusion

Our findings provide evidence consistent with emerging neural sensitivity to referential gestures during the first two years of life. The results highlight a potential role of the left temporoparietal cortex in the perception of communicative bodily movements during early language development.

However, direct comparisons between conditions and age groups are necessary to establish gesture-specific neural activation and its developmental changes.

