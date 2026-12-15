# Case Card: WMD — Chapter 1: Bomb Parts

**Name:** Arika Khor  
**Course:** CS 4083 / CS 5083: Ethical and Responsible AI  
**Assignment:** Case Card for Jigsaw Discussion (Canvas ID: `3715116`)  
**Book & Chapter:** *Weapons of Math Destruction* by Cathy O'Neil — Chapter 1: "Bomb Parts: What Is a Model?"

---

### CASE CARD

- **Book & chapter:**  
  *Weapons of Math Destruction*, Chapter 1: "Bomb Parts"

- **Domain:**  
  Criminal justice and sentencing risk assessment.

- **What the system does:**  
  Recidivism risk scoring models, specifically the **LSI-R (Level of Service Inventory–Revised)**. It uses a questionnaire to score a convicted person's risk of committing future crimes. Judges and parole boards across 24 states use this score to decide sentence lengths and parole eligibility.

- **The mechanism (WMD readers):**  
  - **Opacity:** The algorithm and how it weights questions are proprietary trade secrets. Prisoners and lawyers can't see the math or challenge how specific answers turn into points.
  - **Scale:** Used across 24 states to process hundreds of thousands of inmates in bulk as a cheap substitute for actual judicial evaluation.
  - **Damage:** The model relies on proxy questions (like "the first time you were ever involved with the police" or family criminal history). These don't measure criminal intent; they measure if you grew up in a poor, heavily policed neighborhood, leading directly to longer sentences for Black, Latino, and low-income defendants.
  - **Feedback loop:** Higher risk scores lead to longer prison time. Longer time in prison breaks family ties, ruins job prospects, and surrounds inmates with hardened criminals. When released, they are much more likely to reoffend, which the system takes as proof that its original high-risk score was right.

- **One concrete detail worth remembering:**  
  A 2013 NYCLU study found that young Black and Latino men (ages 14–24) made up only **4.7% of NYC's population**, but accounted for **40.6% of all police stop-and-frisks**—and **over 90% were completely innocent**. So when LSI-R asks about your early "involvement with the police," it's not measuring your criminal risk; it's measuring how often police targeted your neighborhood.
