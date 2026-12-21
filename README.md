# AIGUW - 3D Game Character creation

> **Vorlage AIGUW – Dein Stil, dein Bildmodell (HSLU)**
> Ersetze alles in [eckigen Klammern] und lösche die Hinweise in den `>`-Blöcken vor der Abgabe.
> Ziel: Jemand, der nicht im Kurs war, kann deinen Weg vom Dataset zum Bildmodell nachvollziehen – inklusive der Umwege.

**Name:** Mikael Jed Cruz 
**Modul:** AIGUW · HSLU · Semester 3 
**Modell-Typ:** LoRA auf Flux

![Titelbild: dein bestes Resultat](outputs/titelbild.png)

---

## 1. Idea & Context

The goal would be to create a model which can generate 3D characters based on an original design I created for a video game project I'm working on outside of the curriculum. The OC was created in Blender and textured in Substance Painter. The model should be able to capture and match certain details such as the texture of the character's "skin", character's eyes etc, to keep the general aesthetic of the characters similar and ready to implement with minor tweaks. The workflow should also be autonomous, with the possibility of human input to come in between to adjust and customize during the process.

---

## 2. Dataset

> Was hast du gesammelt, woher stammt es, und wie hast du es aufbereitet?

| | |
|---|---|
| Number of Pictures | 26 |
| Source | 3D Renders of my character via Blender + 2D sketches |
| Format | 1920 x 1080 |
| Trigger-word | vdo_style |

**Auszug aus dem Dataset:**

![Dataset-Auszug](dataset/uebersicht.png)

**Captioning:** [Wie hast du die Bilder beschrieben – manuell, automatisch, gemischt? Ein bis zwei Beispiel-Captions.]
On creating the dataset, I prefixed the caption with the trigger word for all but one of the training data to be kept as the baseline. I added certain details to keep the burlap/rugged/Burton-esque style, and omitted some to ensure that I can swap colors, limb proportions, expressions and poses.    

```text
vdostyle, 3D render, yellow voodoo doll, oversized head, mischievous grin, holding a tiny rusted sword, three-quarter view, plain grey background
```

**Kuratierung:** [Was hast du aussortiert und warum? Was macht dein Dataset konsistent?]

---

## 3. Training

> Die wichtigsten Einstellungen – kein vollständiger Config-Dump nötig. Die Config-Datei kannst du unter `training/` ablegen.

| Parameter | Value |
|---|---|
| Basismodell | FLUX1 |
| Tool | AI-Toolkit |
| Steps | 2.5k |
| Learning Rate | [ ] |
| Rank / Alpha | [ ] |
| Trainingsdauer | est. 2.5h |

**Progress:** Testbilder über die Epochen hinweg

![Testbilder pro Epoche](training/epochen-vergleich.png)

---

## 4. Iterations

> Der wichtigste Teil. Was hat nicht funktioniert, was hast du daraufhin geändert, und was hat es gebracht?

### Versuch 1
- **Setup:** [ ]
- **Beobachtung:** [ ]
- **Änderung für den nächsten Versuch:** [ ]

### Versuch 2
- **Setup:** [ ]
- **Beobachtung:** [ ]
- **Änderung für den nächsten Versuch:** [ ]

[… weitere Versuche nach Bedarf]

---

## 5. Resultate & Workflow

**Ausgewählte Outputs:**

![Resultat 1](outputs/resultat-1.png)
![Resultat 2](outputs/resultat-2.png)

**ComfyUI-Workflow:** [`workflows/workflow.json`](workflows/workflow.json)

![Screenshot des Workflows](workflows/workflow.png)

[Kurz: Wie ist der Workflow aufgebaut? Welche Prompts, Gewichtung des LoRA, besondere Nodes?]

**Modell-Datei:** [Link zum LoRA, z. B. Hugging Face oder SWITCHdrive]

> Die `.safetensors`-Datei gehört **nicht** ins Repo (GitHub blockt Dateien über 100 MB) – stattdessen hier verlinken.

---

## 6. Learnings

> 3–5 Punkte. Was würdest du beim nächsten Mal anders machen? Was hat dich überrascht?

- [ ]
- [ ]
- [ ]

---

## Rechte & Sichtbarkeit

> Das Repo ist **öffentlich**. Privat nur in begründeten Ausnahmen – nach Absprache mit den Dozierenden; dann lädst du sie als Collaborators ein.
> Begründete Ausnahmen sind z. B.: erkennbare Personen ohne Einverständnis zur Veröffentlichung, Material Dritter, Auftrags- oder NDA-Arbeiten.
> Alternativ: Repo öffentlich lassen und nur einen unkritischen Auszug des Datasets zeigen.

- Bildrechte am Dataset: [eigene Bilder / mit Einverständnis von … / …]
- Sichtbarkeit des Repos: [öffentlich / privat, weil …]
