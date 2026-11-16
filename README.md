# Awesome Facial Analysis [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of libraries, datasets, papers and tools for measuring the geometry of human faces — landmarks, proportions, symmetry, and the prediction of facial attractiveness.

Most "face" lists on GitHub are about **recognition, detection and generation**. This one is about **measurement**: where the landmarks sit, what the ratios come out to, how asymmetric a face is, and what the research actually says about attractiveness. It is aimed at people building face-measurement software, writing about facial aesthetics, or reading the psychology literature without a psychology degree.

Two notes on scope:

- **What is in:** landmark models, 3D face reconstruction, anthropometric canons, symmetry metrics, attractiveness-prediction papers and datasets, and end-user measurement tools.
- **What is out:** face recognition/identification, deepfakes, and emotion recognition. For those, see [awesome-face](https://github.com/yjzst/awesome-face) and [awesome-computer-vision](https://github.com/jbhuang0604/awesome-computer-vision).

## Contents

- [Key concepts](#key-concepts)
- [Foundations and reviews](#foundations-and-reviews)
- [Facial proportions and canons](#facial-proportions-and-canons)
- [Symmetry and averageness research](#symmetry-and-averageness-research)
- [Attractiveness prediction with machine learning](#attractiveness-prediction-with-machine-learning)
- [2D landmark detection and alignment](#2d-landmark-detection-and-alignment)
- [3D face reconstruction](#3d-face-reconstruction)
- [Geometry and measurement tooling](#geometry-and-measurement-tooling)
- [Datasets](#datasets)
- [Benchmarks](#benchmarks)
- [Commercial APIs](#commercial-apis)
- [Tools for end users](#tools-for-end-users)
- [Contributing](#contributing)
- [License](#license)

## Key concepts

Short definitions, because the vocabulary in this field is inconsistent across papers, apps and clinics.

- **Facial thirds** — the face divided vertically into upper (hairline to glabella), middle (glabella to subnasale) and lower (subnasale to menton) thirds. Equal thirds is the classical canon; measured populations rarely match it exactly.
- **Facial fifths** — the face divided horizontally into five roughly equal widths, one per eye, one intercanthal distance, and one per outer cheek.
- **Neoclassical canons** — a set of proportion rules inherited from Renaissance art (da Vinci, Dürer) and formalised anthropometrically by Farkas. They describe ideals, not population averages, and different canons contradict each other.
- **Golden ratio (φ ≈ 1.618)** — a proportion repeatedly claimed to govern pleasing faces. The claim is weak empirically; the best-controlled study found optimal *measured* ratios of about 0.36 (eye–mouth distance over face length) and 0.46 (interocular distance over face width), which are closer to the population average than to φ.
- **Fluctuating asymmetry (FA)** — small, random departures from perfect bilateral symmetry, used in biology as a proxy for developmental stability. In faces, FA is usually measured on 2D landmark pairs or on 3D meshes after Procrustes alignment.
- **Procrustes alignment** — the standard preprocessing step before any symmetry or shape comparison: translate, scale and rotate a landmark configuration onto a reference so that only shape differences remain. Without it, head tilt and camera distance dominate the asymmetry score.
- **Asymmetry index** — any single number summarising left–right difference. There is no universal formula; papers variously use summed absolute landmark offsets, an RMS over pairs, or a ratio of matched distances. Report the formula alongside the score, or the number means nothing.

## Foundations and reviews

- [The evolutionary psychology of facial beauty](https://doi.org/10.1146/annurev.psych.57.102904.190208) — Rhodes (2006), *Annual Review of Psychology*. The standard review of why average, symmetric and sexually dimorphic faces are judged attractive.
- [Facial attractiveness: evolutionary based research](https://doi.org/10.1098/rstb.2010.0404) — Little, Jones & DeBruine (2011), *Phil. Trans. R. Soc. B*. Open-access review covering averageness, symmetry, hormones and cross-cultural agreement.
- [Facial attractiveness](https://doi.org/10.1016/S1364-6613(99)01403-5) — Thornhill & Gangestad (1999), *Trends in Cognitive Sciences*. The paper that popularised the good-genes account of symmetry and masculinity.
- [History and current concepts in the analysis of facial attractiveness](https://doi.org/10.1097/01.prs.0000233051.61512.65) — Bashour (2006), *Plastic and Reconstructive Surgery*. Traces canons from Egypt and Greece to modern cephalometry; useful for understanding where today's ratio checklists come from.
- [Anthropometry of the Head and Face](https://doi.org/10.1097/00006534-199508000-00036) — Farkas (1994), Raven Press; linked record is a 1995 *PRS* review of the book. The reference atlas of landmark definitions and normative measurements; still the citation behind most "standard" facial distances.
- [Facial Aesthetics: Concepts and Clinical Diagnosis](https://doi.org/10.1002/9781118786567) — Naini (2011), Wiley-Blackwell. Clinical treatment of proportion, symmetry and the evidence (or lack of it) behind aesthetic norms.
- [The face, beauty, and symmetry: perceiving asymmetry in beautiful faces](https://doi.org/10.1080/00207450590914464) — Zaidel & Cohen (2005), *International Journal of Neuroscience*. Shows that very attractive faces are measurably asymmetric, which is why "perfect symmetry" is a poor design target.

## Facial proportions and canons

- [New "golden" ratios for facial beauty](https://doi.org/10.1016/j.visres.2009.11.003) — Pallett, Link & Lee (2010), *Vision Research*. Paired-comparison study over ~63,000 synthesised faces; the most attractive arrangements were ≈0.36 eye–mouth/face-length and ≈0.46 interocular/face-width.
- [Computation of a face attractiveness index based on neoclassical canons, symmetry, and golden ratios](https://doi.org/10.1016/j.patcog.2007.11.022) — Schmid, Marx & Samal (2008), *Pattern Recognition*. One of the few papers that builds an explicit geometric score from canon deviations rather than learning it.
- [The golden ratio in facial symmetry](https://www.rhinologyjournal.com/Rhinology_issues/manuscript_1128.pdf) — Prokopakis et al. (2013), *Rhinology*. Argues φ can describe symmetric form; a good entry point to the pro-φ side of the debate.
- [Predicting facial beauty without landmarks](https://doi.org/10.1007/978-3-642-15567-3_32) — Gray, Yu, Xu & Gong (2010), *ECCV*. The landmark-free baseline that every geometric approach is implicitly compared against.

## Symmetry and averageness research

- [Attractive faces are only average](https://doi.org/10.1111/j.1467-9280.1990.tb00079.x) — Langlois & Roggman (1990), *Psychological Science*. The original averageness result: composites of many faces are rated above almost all of their inputs.
- [Human (Homo sapiens) facial attractiveness and sexual selection: the role of symmetry and averageness](https://doi.org/10.1037/0735-7036.108.3.233) — Grammer & Thornhill (1994), *Journal of Comparative Psychology*. First careful test linking measured symmetry to attractiveness ratings.
- [Facial symmetry and the perception of beauty](https://doi.org/10.3758/BF03208842) — Rhodes et al. (1998), *Psychonomic Bulletin & Review*. Symmetry manipulations raise ratings, but the effect is modest compared with averageness.
- [Symmetry and human facial attractiveness](https://doi.org/10.1016/S1090-5138(99)00014-8) — Perrett et al. (1999), *Evolution and Human Behavior*. Blended and symmetrised faces judged separately; symmetry helps, but not as much as folklore suggests.
- [Symmetry, sexual dimorphism in facial proportions and male facial attractiveness](https://doi.org/10.1098/rspb.2001.1703) — Penton-Voak et al. (2001), *Proc. R. Soc. B*. Separates the effects of symmetry from those of masculinity.
- [Fluctuating asymmetry: measurement, analysis, patterns](https://doi.org/10.1146/annurev.es.17.110186.002135) — Palmer & Strobeck (1986), *Annual Review of Ecology and Systematics*. The methodological reference for how to measure asymmetry at all; read before inventing an "asymmetry score".
- [Generalized procrustes analysis](https://doi.org/10.1007/BF02291478) — Gower (1975), *Psychometrika*. The alignment procedure underlying nearly all facial shape analysis.

## Attractiveness prediction with machine learning

- [A humanlike predictor of facial attractiveness](https://dl.acm.org/doi/10.5555/2976456.2976538) — Kagian et al. (2006), *NIPS*. Hand-crafted geometric, colour and texture features trained against mean human ratings; the predictor reproduced those ratings closely and showed human-like biases in psychophysical tests.
- [Facial attractiveness: beauty and the machine](https://doi.org/10.1162/089976606774841602) — Eisenthal, Dror & Ruppin (2006), *Neural Computation*. Shows a machine can approximate the *average* rating well while individual ratings stay unpredictable.
- [A statistical model of facial attractiveness](https://doi.org/10.1177/0956797611419169) — Said & Todorov (2011), *Psychological Science*. A small number of 2D shape dimensions explains a large share of attractiveness variance.
- [SCUT-FBP: a benchmark dataset for facial beauty perception](https://doi.org/10.1109/SMC.2015.319) — Xie et al. (2015), *IEEE SMC*. The first widely used Chinese benchmark for facial beauty prediction.
- [SCUT-FBP5500: a diverse benchmark dataset for multi-paradigm facial beauty prediction](https://arxiv.org/abs/1801.06345) — Liang et al. (2018), *ICPR*. 5,500 rated faces with landmark annotations; the de facto standard split for the task.
- [R³CNN: regression guided by relative ranking for facial beauty prediction](https://doi.org/10.1109/TAFFC.2019.2933523) — Lin, Liang & Jin (2019), *IEEE Transactions on Affective Computing*. Combines regression with pairwise ranking loss; [code](https://github.com/RojunLin/R-3CNN) is released for research use.
- [Attribute-aware convolutional neural network for facial beauty prediction](https://www.ijcai.org/proceedings/2019/0091.pdf) — Lin, Liang, Jin & Chen (2019), *IJCAI*. Conditions the score on attributes such as gender and race instead of predicting one global average.

## 2D landmark detection and alignment

- [MediaPipe Face Landmarker](https://github.com/google-ai-edge/mediapipe) — Google's 478-point mesh with iris refinement; runs on CPU and in the browser via WebAssembly. Apache-2.0 inference, the pragmatic default for client-side measurement.
- [dlib](http://dlib.net/) — Kazemi & Sullivan's ensemble-of-regression-trees 68-point predictor. Boost licence, tiny model, decades of production use; still the fastest way to get 68 stable points.
- [face-alignment](https://github.com/1adrianb/face-alignment) — PyTorch implementation of the FAN 2D/3D landmark detector with 68-point output; good accuracy under large head pose.
- [InsightFace](https://github.com/deepinsight/insightface) — MIT-licensed toolkit bundling RetinaFace detection, 106-point 2D landmarks and 68-point 3D landmarks, plus the alignment transforms the recognition models expect.
- [PFLD](https://github.com/polarisZhao/PFLD-pytorch) — Lightweight 106-point detector designed for mobile; the "practical facial landmark detector" paper's reference implementation.
- [RetinaFace (PyTorch)](https://github.com/biubug6/Pytorch_Retinaface) — Single-stage detector with 5-point landmarks; robust on small and occluded faces where dlib fails.
- [libfacedetection](https://github.com/ShiqiYu/libfacedetection) — Header-only C++ detector with 5-point landmarks, no dependencies, runs at video rate on ARM.
- [face-api.js](https://github.com/justadudewhohacks/face-api.js) — TensorFlow.js port of SSD MobileNet + 68-point landmarks; unmaintained but still the quickest way to prototype measurement in a browser.
- [OpenCV face module (Facemark)](https://github.com/opencv/opencv_contrib/tree/4.x/modules/face) — LBF and AAM fitters plus the face-detection plumbing around them; convenient if OpenCV is already in the build.
- [Menpo](https://github.com/menpo/menpo) — Python framework for annotated meshes and images, with MenpoFit providing AAM/CLM fitters. Older, but the data model is still the cleanest for shape analysis.
- [DeepFace](https://github.com/serengil/deepface) — MIT wrapper that puts a dozen detectors and models behind one call; handy for comparing landmark backends without writing glue code.

## 3D face reconstruction

For true bilateral symmetry you need depth — a 2D photograph of a slightly turned head produces a large, entirely spurious asymmetry score.

- [3DDFA_V2](https://github.com/cleardusk/3DDFA_V2) — Fast 3D dense face alignment (68 landmarks plus dense vertices) in PyTorch and ONNX; the most practical starting point for 3D landmark measurement.
- [PRNet](https://github.com/YadiraF/PRNet) — Position-map regression that predicts a dense 3D structure directly; simple and fast, less accurate in profile.
- [Deep3DFaceRecon](https://github.com/sicxu/Deep3DFaceRecon_pytorch) — Weakly supervised 3DMM fitting with a differentiable renderer; good for recovering a Basel-style parametric model from a single image.
- [DECA](https://github.com/yfeng95/DECA) — Detailed expression capture built on FLAME, with UV displacements for wrinkles; useful when geometry must survive close-up viewing.
- [FLAME](https://flame.is.tue.mpg.de/) — Parametric head model (shape, expression, pose, jaw) learned from 4D scans; research licence, non-commercial.
- [eos](https://github.com/patrikhuber/eos) — C++/Python 3D morphable model fitting based on the Basel Face Model; the shortest path from landmarks to a fitted parametric shape.
- [MICA](https://github.com/Zielon/MICA) — Accurate shape reconstruction from a single image without expression entanglement, which makes it well suited to measuring static anatomy.
- [SMIRK](https://github.com/georgeretsi/smirk) — Lightweight monocular 3D face reconstruction with strong cross-domain performance; a modern speed/accuracy compromise.

## Geometry and measurement tooling

- [face-metrics](https://github.com/Robin2027/face-metrics) — Zero-dependency JavaScript implementation of the mirrored-Procrustes symmetry index and the anthropometric ratios listed above; every output carries its formula and the landmark indices it read. Runs in Node and in the browser, with MediaPipe 468/478 and dlib 68 input.
- [SciPy `procrustes`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.procrustes.html) — Least-squares alignment of two landmark configurations in one call; the whole preprocessing step of a symmetry pipeline.
- [trimesh](https://github.com/mikedh/trimesh) — Mesh loading, slicing and distance queries; the usual way to compute a mid-sagittal plane from a reconstructed 3D face.
- [Open3D](https://github.com/isl-org/Open3D) — Point-cloud registration and ICP, useful when aligning a 3D scan to a template before measuring.
- [MeshLab](https://www.meshlab.net/) — Interactive landmark picking and measurement on meshes; the quickest way to sanity-check an automated pipeline by hand.

## Datasets

- [SCUT-FBP5500](https://github.com/HCIILAB/SCUT-FBP5500-Database-Release) — 5,500 faces (Asian and Caucasian, male and female) rated by volunteers, with 68 landmarks and 86 shape/texture features.
- [Chicago Face Database](https://www.chicagofaces.org/) — High-resolution standardised photographs with extensive norming data (attractiveness, distinctiveness, age, race) from independent raters.
- [FACES](https://faces.mpib-berlin.mpg.de/) — 2,052 photographs of 171 adults spanning the lifespan, with age, gender and attractiveness norms; the go-to set for age-related questions.
- [FFHQ](https://github.com/NVlabs/ffhq-dataset) — 70,000 high-quality aligned faces; no attractiveness labels, but excellent for training or evaluating landmark and reconstruction models.
- [300W](https://ibug.doc.ic.ac.uk/resources/300-W/) — The alignment benchmark: 68 landmarks across AFW, HELEN, IBUG and LFPW, with the standard 300-W split.
- [WFLW](https://github.com/wywu/LAB) — 10,000 faces with 98 landmarks plus 6 attribute annotations including pose, expression and occlusion; the hardest common 2D benchmark.
- [CelebA](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) — 202,599 celebrity faces with 5 landmarks and 40 binary attributes; large but weakly labelled for measurement work.
- [LS3D-W](https://github.com/cleardusk/3DDFA) — 3D landmark annotations for 300W, AFLW and FDDB images, produced semi-automatically; the practical bridge from 2D sets to 3D tasks.

## Benchmarks

- [NORM (normalised mean error)](https://ibug.doc.ic.ac.uk/resources/300-W/) — The standard landmark metric: mean error divided by interocular distance. Report it with the interocular distance, or results are not comparable across papers.
- [FBP5500 protocol](https://github.com/HCIILAB/SCUT-FBP5500-Database-Release) — The usual 80/20 split plus Pearson correlation and MAE for beauty prediction; without a fixed split, beauty-score numbers are not comparable either.
- [AFLW2000-3D](https://github.com/cleardusk/3DDFA) — 2,000 in-the-wild faces with 68 3D landmarks; the de facto test set for 3D alignment.

## Commercial APIs

- [Face++](https://www.faceplusplus.com/) — Megvii's API exposes 106-point landmarks, face quality and an attractiveness score; long-standing and widely wrapped.
- [Betaface](https://betaface.com/) — Landmark and face-analysis API with a free tier; commonly used in research prototypes.
- [Luxand FaceSDK](https://www.luxand.com/facesdk/) — Commercial SDK with 70+ landmark points, offline operation and per-platform binaries.
- [Azure AI Face](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-face-detection) — Landmark and head-pose detection; note that age, gender and emotion attributes were retired in 2022 and access is now gated by an eligibility review.
- [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/faces.html) — Returns face landmarks, bounding boxes and pose (yaw/pitch/roll) as part of `DetectFaces`.

## Tools for end users

- [Anaface](https://www.anaface.com/) — Upload a photo and get a symmetry and proportion report with a numeric score; one of the oldest web tools in this category.
- [Face Rate](https://facerate.co/face-symmetry-test/) — Browser-based facial symmetry test that compares left and right landmark positions and reports the underlying proportion ratios; inference runs in the browser, and uploaded photos are deleted within two hours. Present results are entertainment, not a clinical or diagnostic measurement.
- [Pretty Scale](https://pretty-scale.com/) — Rule-based proportion analysis (thirds, fifths, symmetry) returning a 1–100 score; widely referenced in informal comparisons of these tools.

## Contributing

Contributions are welcome. Before opening a pull request:

1. One entry per pull request, in the format `- [Name](url) - Description ending with a period.`
2. Keep entries inside the existing sections and in alphabetical order within a section.
3. Prefer primary sources — the paper, the official repo, the dataset page — over blog posts and listicles.
4. Every description must be factual and checkable. No marketing language, no "best", no unsourced accuracy claims.
5. Dead links get removed; if a project is archived but still useful, say so in the description.

Disclosure: this list is maintained by the author of Face Rate. It is listed above on the same terms as every other tool — if the description is inaccurate, open an issue.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). To the extent possible under law, the maintainer has waived all copyright and related rights to this work.
