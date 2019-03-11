0) Scale image to low-res

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/radon/step0_src.png)

1) Run Radon transform `skimage.transform.radon(src2, theta=theta, circle=True)`

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/radon/step1_radon.png)

2) Calculate total variation measure `np.sum(np.abs(src2t[1:]-src2t[:-1]), axis=0)`

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/radon/step2_radon_variation.png)

3) Select Radon transform at arg-max

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/radon/step3_radon_at_argmax.png)

Note: DCT or FFT does not work to identify frequency of lines as expected -- too noisy.