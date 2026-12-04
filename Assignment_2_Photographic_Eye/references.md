# References

## Methods

- Armijo, L. (1966). Minimization of functions having Lipschitz continuous first partial derivatives. *Pacific Journal of Mathematics*, 16(1), 1–3. https://doi.org/10.2140/pjm.1966.16.1
- Bradley, R. A., & Terry, M. E. (1952). Rank analysis of incomplete block designs: I. The method of paired comparisons. *Biometrika*, 39(3/4), 324–345. https://doi.org/10.1093/biomet/39.3-4.324
- Burges, C., et al. (2005). Learning to rank using gradient descent. *ICML*, 89–96. https://doi.org/10.1145/1102351.1102363
- Hasler, D., & Süsstrunk, S. (2003). Measuring colourfulness in natural images. *Proceedings of SPIE*, 5007, 87–95. https://doi.org/10.1117/12.477378
- He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. *CVPR*. https://arxiv.org/abs/1512.03385
- Radford, A., et al. (2021). Learning transferable visual models from natural language supervision. *ICML*. https://arxiv.org/abs/2103.00020
- Wang, Z., Bovik, A. C., Sheikh, H. R., & Simoncelli, E. P. (2004). Image quality assessment: From error visibility to structural similarity. *IEEE Transactions on Image Processing*, 13(4), 600–612. https://doi.org/10.1109/TIP.2003.819861

## Implementations

- [OpenAI CLIP source at the recorded revision](https://github.com/openai/CLIP/tree/a1d071733d7111c9c014f024669f959182114e33).
- [scikit-learn 1.6](https://scikit-learn.org/1.6/) for grouped splitting, scaling, logistic regression and metrics.
- [Torchvision ResNet18](https://docs.pytorch.org/vision/0.29/models/generated/torchvision.models.resnet18.html) and [PyTorch 2.15](https://docs.pytorch.org/docs/stable/generated/torch.nn.Conv2d.html) for pretrained ResNet18, layers, automatic differentiation and Adam.
- [SciPy 1.15.3](https://docs.scipy.org/doc/scipy-1.15.3/) for image filtering and [scikit-image 0.25](https://scikit-image.org/docs/0.25.x/api/skimage.metrics.html) for SSIM.

## Course and project materials

- Minerva University. (Fall 2026). *CS156: Finding Patterns in Data with Machine Learning*, Course Builder syllabus (v.11, updated September 10, 2026). In particular, Session 18 covers autoencoders.
- Minerva University. (Fall 2026). *CS156 Second Pipeline assignment instructions and grading guide*. Supplied course material.
- My unpublished CS156 First Pipeline notebook, *CS156 Photo Dataset Creation*, and instructor feedback. I reused the existing labels, image-preparation and ResNet18 baseline framework. The feedback prompted more matched comparisons and an applied restoration experiment.
- Supplied student examples on brother-resemblance classification and GFlowNet paper replication. Consulted for exposition and organization. Their code, figures and results are excluded from this repository.
