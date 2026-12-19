# IMMOONITY

English · [Русский](README.ru.md)

IMMOONITY is a research prototype for studying immune changes during spaceflight. The interactive demo lets you track one crew member’s measurements over time and see which markers contribute most to the estimated risk.

[Try the demo](https://immoonity.onrender.com/?lang=en#demo) · [View the project slides (PDF)](docs/IMMOONITY_demo.pdf)

## What the two estimates mean

| Stage | Measurements and mission details | What the percentage represents |
| --- | --- | --- |
| Before launch | Sex, maximal oxygen uptake (VO₂max), and pull-up and push-up counts from separate two-minute tests | Risk of reactivation of at least one of three latent herpesviruses (EBV, VZV or CMV) during a roughly six-month mission |
| In flight | IL-6, neutrophil-to-lymphocyte ratio (NLR), Epstein–Barr virus DNA in saliva, cortisol and planned mission length | Risk of immune dysregulation in at least two of four monitored systems by the end of the mission |

## Comparing measurements

Start with the pre-flight assessment and add up to three in-flight measurements. Open **Integrated result** to see how markers and risk estimates change over time. You can download a PDF report for each measurement.

Enter the flight day for each sample. On a 180-day mission, a point on the risk chart for **day 30** shows the estimated risk through **day 180** based on that sample.

You can switch between English, Russian and Simplified Chinese without losing your measurements.

## Research and limitations

The pre-flight model uses data from 22 International Space Station crew members. The in-flight model draws on published studies and expert assumptions.

IMMOONITY is not a medical device. The estimates cannot establish a diagnosis or predict mission failure.

[Model methods and sources](MODEL.md) · [Research data](immoonity-app/research/README.md)

**Contact the team** · [immoonity@immoonity.ru](mailto:immoonity@immoonity.ru) · [Telegram](https://t.me/immoonity)
