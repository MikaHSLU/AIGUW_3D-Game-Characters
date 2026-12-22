# AIGUW - 3D Game Character creation

**Name:** Mikael Jed Cruz 
**Modul:** AIGUW · HSLU · Semester 3 
**Modell-Typ:** LoRA auf Flux

![Titelbild: dein bestes Resultat](outputs/titelbild.png)

---

## 1. Idea & Context

The goal would be to create a model which can generate 3D characters based on an original design I created for a video game project I'm working on outside of the curriculum. The OC was created in Blender and textured in Substance Painter. The model should be able to capture and match certain details such as the texture of the character's "skin", character's eyes etc, to keep the general aesthetic of the characters similar and ready to implement with minor tweaks. The workflow should also be autonomous, with the possibility of human input to come in between to adjust and customize during the process.

---

## 2. Dataset

| | |
|---|---|
| Number of Pictures | 26 |
| Source | 3D Renders of my character via Blender + 2D sketches |
| Format | 1920 x 1080 |
| Trigger-word | vdo_style |

**Auszug aus dem Dataset:**

![Dataset-Auszug](dataset/uebersicht.png)

**Captioning:** 
On creating the dataset, I prefixed the caption with the trigger word for all but one of the training data to be kept as the baseline.

```text
vdostyle, 3D render, yellow voodoo doll, oversized head, mischievous grin, holding a tiny rusted sword, three-quarter view, plain grey background
```

**Curation:**

I added certain details to keep the burlap/rugged/Burton-esque style, and omitted some to ensure that I can swap colors, limb proportions, expressions and poses.    

---

## 3. Training


| Parameter | Value |
|---|---|
| Basismodell | FLUX1 |
| Tool | AI-Toolkit |
| Steps | 2.5k |
| Learning Rate | [ ] |
| Rank / Alpha | [ ] |
| Trainingsdauer | est. 2.5h |

**Progress:** Test images over different training generations

![Test images per generation](training/epochen-vergleich.png)

---

## 4. Iterations

### Trial 1
- **Setup:** An attempt to make a red teddy bear voodoo doll
- **Observation:** Somehow, it did not adapt the style at all
- **Changes for the next trial:** The issue turned out to be a singular missing "_" (underscore) in my trigger word, thus it did not apply the LoRA properly

### Trial 2
- **Setup:** 2nd attempt at making the red teddy voodoo doll
- **Observation:** It looks much more accurate to my vision and took a lot more details from the LoRA.
- **Changes for the next trial:** Currently, this was with a low number of steps, will try with a higher step count.

### Trial 3
- **Setup:** 3rd attempt + 3D workflow
- **Observation:** Adding a 3D workflow to automate the whole process worked out well. 
- **Changes for the next trial:** -
  
---

## 5. Results & Workflow

**Chosen Results:**

![Result 1](outputs/resultat-1.png)
![Result 2](outputs/resultat-2.png)
![Result 3 - Imported to Blender](outputs/resultat-3.png)

**ComfyUI-Workflow:** [`workflows/workflow.json`](workflows/lora-2-reference-2-3d-v2.json)

![Screenshot of Workflow 1 - Character Generation](workflows/workflow1.png)
![Screenshot of Workflow 2 - Character Modification](workflows/workflow2.png)
![Screenshot of Workflow 3 - 3D Generation of character](workflows/workflow3.png)

The workflow can be split up into 3 steps:
Step 1 - Generation of a different character via prompt (choosing step between 500-2250, whichever fits best)
Step 2 - Modification of details of the previously generated character in step 1
Step 3 - 3D generation of the character model. It can then be exported as an .fbx/.glb file and imported into Blender. 

Currently, each step can also be run exclusively via a menu toggle option at the beginning of the Workflow, so users can run whichever step they need independently.

**Model-Data:** [Link zum LoRA, z. B. Hugging Face oder SWITCHdrive]

> Die `.safetensors`-Datei gehört **nicht** ins Repo (GitHub blockt Dateien über 100 MB) – stattdessen hier verlinken.

---

## 6. Learnings


- Time, time, time. Creating Training data and creating iterations of the generated models needs a lot of time, and this should be planned carefully to meet deadlines. 
- Proper documentation of your steps, settings, workflows and prompts help out with future headaches.
- Although a lot of the workflow has been automated, there is still room for improvement (eg. between each step, the user still needs to manually upload the generated image from the previous step into ComfyUI)

---

## Rights & Visibility

The repository is public. Since all rights belong to me and all images in the dataset are my own creations, there are no third-party rights, NDA restrictions, or privacy concerns, and no exception is needed.

- Rights on the Dataset: Images used for the training were drawings / 3D models created by myself
- Visibility of Repo: public
