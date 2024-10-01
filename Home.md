![](https://drive.google.com/uc?export=view&id=1IpuZQPFcvJT87r09XOpAIYWrm96E4yuL)

This project is open to everyone and designed to induce cybersickness in a controlled manner for research purposes, with a touch of fun for users [(Video)](https://youtu.be/rRE3vSwYYjc).

Cybersickness poses a significant barrier to the widespread adoption of VR applications, particularly when virtual movement occurs without corresponding physical movement. While current strategies to mitigate cybersickness exist, none are entirely effective, especially if virtual movement is essential. Further research is needed, requiring controlled cybersickness induction in empirical studies. We introduce Cybersicker, a simulator designed to bridge the gap between high-intensity, proprietary simulators and less engaging alternatives. The simulator provides controlled translational and rotational vection while encouraging user participation.

### Usage

Feel free to use and modify it as you see fit. We encourage you to [reach out](https://sites.google.com/view/danielzielasko/home) for collaboration or assistance configuring or adapting the project to meet your specific needs.

If you use this project in a research context, please make sure to cite it appropriately ([PDF on ResearchGate](https://www.researchgate.net/publication/384456250_Cybersicker_An_Open_Source_VR_Sickness_Testbed_-Do_you_still_have_fun_or_are_you_already_sick)):

_Daniel Zielasko and Yuen C. Law. 2024. Cybersicker: An Open Source VR Sickness Testbed - Do you still have fun, or are you already sick? In Proceedings of the 30th ACM Symposium on Virtual Reality Software and Technology (VRST '24). Association for Computing Machinery, New York, NY, USA, Article 91, 1–2. https://doi.org/10.1145/3641825.3689503_

<details>
  <summary>bibtex</summary>
  <pre>
@inproceedings{Zielasko2024Cybersickner,
  author = {Zielasko, Daniel and Law, Yuen C.},
  title = {Cybersicker: An Open Source VR Sickness Testbed - Do you still have fun, or are you already sick?},
  year = {2024},
  isbn = {9798400705359},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3641825.3689503},
  doi = {10.1145/3641825.3689503},
  abstract = {Cybersickness poses a significant barrier to the widespread adoption of VR applications, particularly when virtual movement occurs without corresponding physical movement. While current strategies to mitigate cybersickness exist, none are entirely effective, especially if virtual movement is essential. Further research is needed, and this requires controlled induction of cybersickness in empirical studies. In this demo, we introduce Cybersicker, a simulator designed to bridge the gap between high-intensity, proprietary simulators and less engaging alternatives. The simulator provides controlled translational and rotational vection while encouraging user participation.},
  booktitle = {Proceedings of the 30th ACM Symposium on Virtual Reality Software and Technology},
  articleno = {91},
  numpages = {2},
  location = {Trier, Germany},
  series = {VRST '24}
  }</pre>
</details>

### Technical

This project is currently configured to run on a Windows machine via OpenXR.

### External Assets

The following external assets are used in the project and are **excluded** from the MIT license:

- **[Starfield Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/starfield-skybox-92717?srsltid=AfmBOoqdUrLGIP5RC7ZfIhFi92bUkJXZR2MuVM0KQn_Y_QsLc6f6vnlu)** by PULSAR BYTES  
  Licensed under the [Standard Unity Asset Store EULA](https://unity.com/de/legal/as-terms)
- **[Textures FREE](https://assetstore.unity.com/packages/2d/textures-materials/textures-free-122421)** by ALP  
  Licensed under the [Standard Unity Asset Store EULA](https://unity.com/de/legal/as-terms)

### Out-of-the-Box Instructions

For the two Scenes, Demo and Study the controls are as follows:

- Demo: Use any controller's primary button to start and increase speed. Use the primary trigger to stop all rotations.
- Study: The Study is currently configured to run for 8 minutes and increase speed automatically. The study starts with Numpad's + and stops with Space.