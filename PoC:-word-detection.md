# Detect orientation (MVP #23)
## Idea
1. Resize to small size [out-of-scope of PoC]
2. Perform Radon transform (Hough is discrete variant)
3. For each angle calculate variance
4. Select angle corresponding to maximal variance

## Implementation
Only one function is needed: `get_text_angle` from module `transform`.
It returns list of local maximas sorted by absolute value, where for each local maxima (value, list of confidence intervals) is present

## Code
```
src2 = skimage.transform.rescale(src, scale=0.05)
text_angle = transform.get_text_angle(src2)
src3 = skimage.transform.rotate(skimage.transform.rescale(src, scale=0.1), -90.0-text_angle[0][0], resize=True)
```

# Detect region of interest

# Find skewed lines
This one was the most challenging, since many tests failed.

# Optimize lines by centering

# Detect words