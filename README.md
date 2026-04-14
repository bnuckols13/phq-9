# Patient Health Questionnaire-9 (PHQ-9)

Open-source implementation of the PHQ-9, a 9-item self-report measure of depressive symptom severity.

**[Live tool →](https://bnuckols13.github.io/phq-9/)**

## About

- **Authors**: Kurt Kroenke, Robert L. Spitzer, Janet B.W. Williams (2001)
- **Items**: 9 items, 4-point Likert scale (0-3)
- **Time**: ~2 minutes
- **Scoring**: Simple sum of all items (range 0-27)
- **License**: Free use (Pfizer copyright, blanket permission granted for all uses)

## Scoring

| Score Range | Severity |
|-------------|----------|
| 0-4 | Minimal |
| 5-9 | Mild |
| 10-14 | Moderate |
| 15-19 | Moderately severe |
| 20-27 | Severe |

A cutoff score of 10 has 88% sensitivity and 88% specificity for major depressive disorder.

## Psychometric Properties

- **Internal consistency**: Cronbach's α = 0.89 (primary care), 0.86 (OB-GYN)
- **Test-retest reliability**: r = 0.84 (48-hour interval)
- **Sensitivity/Specificity**: 88%/88% at cutoff of 10 (vs. structured clinical interview)

## Safety

Item 9 ("Thoughts that you would be better off dead, or of hurting yourself in some way") is a safety-sensitive item. Any endorsement above "Not at all" triggers a visible crisis resource card on the results screen. The PHQ-9 is not a suicide risk assessment tool. A positive Item 9 requires follow-up with a structured risk assessment (e.g., C-SSRS).

## Citation

Kroenke K, Spitzer RL, Williams JBW. The PHQ-9: Validity of a brief depression severity measure. *Journal of General Internal Medicine*. 2001;16(9):606-613.

## Privacy

All scoring happens in the browser. No data is stored on any server. The assessment can be taken anonymously.
