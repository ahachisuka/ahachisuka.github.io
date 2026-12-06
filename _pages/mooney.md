<div align="center">
  <img src="https://ahachisuka.github.io/images/mooney.bmp"
       alt="Mooney"
       width="300">
</div>
<br>
<h1 style="text-align: center; font-size: 32px;">
  Neural and computational mechanisms underlying one-shot perceptual learning in humans
</h1>
<br>
<p style="font-size: 0.85em; color: #666;">
By: Ayaka Hachisuka<br>
Feb. 4, 2026<br><br>
<strong>Original research:</strong> Hachisuka A\*, Shor JD\*, Liu XC\*, Friedman D, Dugan P, Saez I, Panov FE, Doye W, Devinsky O, Oermann EK, He BJ. Neural and computational mechanisms underlying one-shot perceptual learning in humans. Nature Communications (2026).
</p>
<br>
---

Prior knowledge powerfully shapes how we see the world. But what are their representational formats and where are they stored? And, what kinds of neurocomputational mechanisms underly this phenomenon?

We investigated this question using a one-shot perceptual learning paradigm with Mooney images, where prior knowledge representations are empirically tractable. Mooney images are two-toned images that are ambiguous at first glance. But upon seeing the corresponding clear grayscale image, just once, our conscious experience of seeing the Mooney image dramatically changes. Hence, the “one-shot” nature of this perceptual learning paradigm.

Try it for yourself! First, see if you can recognize the image at the top of this page. Then, scroll to the bottom to see the clear version of the image.
Now, you should see what's in the originally ambiguous black-and-white image!

Evidently, something striking is happening in our brains after we perceive the grayscale image. But where is this perceptual experience stored? To answer this question, we first took a psychophysics approach: using numerous unique Mooney images, a new image for each trial, we manipulated the grayscale image in different ways -- altering its size, position, or orientation. Then, we tested whether the corresponding Mooney image could still be learned.

The manipulations we used paralleled the invariance properties of object representations that emerge **within** the inferotemporal (IT) cortex, where the posterior side of this object region (IT cortex) responds uniquely to the same object of different orientations, whereas the anterior side responds the similarly to the same object regardless of its orientation. In our paper, we refer to this region as the  **“high level visual cortex” (HLVC)** in humans.

If the learning effect (“aha!” moments) persists even when the grayscale images are manipulated, then it would suggest that priors are invariant to orientation/position/size changes and likely rely on representations stored within the HLVC. Conversely, if learning is abolished, then it would suggest that priors are dependent on representational formats in early visual regions.

We observed *invariance* to size and *partial invariance* to rotations, inversions, and position changes, which pointed to the HLVC as the candidate storage site. (Partial invariance means there was a decrease in performance compared to the original trials, but still above the catch trial performance – thus suggesting priors rely on a mixture of viewpoint specific and invariant representational formats, characteristic of the HLVC.)

We also used 7T fMRI to demonstrate that object invariance properties emerge within the high-level visual cortex (HLVC) in humans, paralleling the previous non-human primate neurophysiology study. To this end, we passively showed participants a subset of the grayscale images under the manipulation conditions, found that the HLVC showed greatest similarity in representation amongst the same images, regardless of the manipulation.

This work was done in collaboration with two other PhD students, Jonathan Shor and Xujin "Chris" Liu. Using iEEG recordings, Jonathan showed that learned Mooney image tuning to the grayscale image representation emerges earliest in the HLVC, supporting the notion that prior knowledge emanates from the HLVC to other region via feedback processing. And, Chris built a phenomenal neural network model combining visual transformers with top-down connections. The model not only recapitulated human behavior during the Mooney task, but also isolated the prior memory component as a module within the model—and strikingly, this predicted human HLVC activity during a previously published Mooney fMRI task (Gonzalez-Garcia, et. al. eLife. 2018). It was one of the most fun collaboration projects, and we’re excited to share this with the world!

To read our paper, [click here](https://www.nature.com/articles/s41467-026-68711-x).

[Return to home](/)

<div align="center">
  <img src="https://ahachisuka.github.io/images/grayscale.bmp"
       alt="Grayscale"
       width="300">
</div>


