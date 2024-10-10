# Patient-reported outcomes - Questionnaires

The subjects in the study are requested to answer 3 quality of life (QoL) and 1 diet questionnaire. In theory they fill them at least at each clinical visit and then freely through the phone app. 

The questionnaires are:
- EORTC-QLQ30
- GHQ28
- PRO-CTCAE
- Mediterranean diet questionnaire

## EORTC QLQC30
There are two scores reported by eB2: one which computes the average from questions 1 to 28 and then scales to 0-100 ("score.sintomas.score") and another one which is the average of q28 and q29 scaled to 0-100 ("score.calidad_de_vida.score").

We are actually supposed to compute scores for different blocks of questions, and to interpret the values on the questions related to functional scores and symptoms differently (see the [QLQC30manual](https://qol.eortc.org/manual/scoring-manual/). I added columns with the score of each functional/symptom block and then computed the "EORTC QLQ-C30 Summary Score" using 13 of these blocks, according to [the manual instructions](https://qol.eortc.org/app/uploads/sites/2/2018/02/scoring_of_the_qlq-c30_summary_score.pdf).

## GHQ28
The score is computed by summing answers with choices equal to 3 or 4. Any score above 4 indicates distress.

The score can also be computed as the sum of all answers, and and we can consider four subscales separately: somatic symptoms (items 1–7); anxiety/insomnia (items 8–14); social dysfunction (items 15–21), and severe depression (items 22–28).
I added columns at the end of the table with the score (as a sum) for each subscale and for the global one.
See: [https://core.ac.uk/download/pdf/82020791.pdf](https://core.ac.uk/download/pdf/82020791.pdf)

## Mediterranean diet adherence
The score is computed as the sum of answers in which the first option was chosen (coded as 0 in the data). In other words, 14 minus the sum across the 14 questions.

# Prospectivo

Data is sent in batches from eB2. 

# Piloto

All the data collected is already available.

# Retrospectivo

No questionnaires were used in the retrospective study. 