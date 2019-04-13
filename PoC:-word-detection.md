# Detect orientation (MVP #01)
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
# Select region of interest (MVP #02)

## Idea
### First step -- text-line-delta
Need to identify approximate delta between text lines to create appropriate filters.
1. For different offsets calculate distance between image and its vertical offset
2. Calculate first local minimum (not counting in zero)
3. Its index is text-line-delta

### Second step -- apply filters and transformations
1. Apply variance filter from module `transform` (it is multiplication of `variance_percentile_v` and `variance_percentile_h` from module `filters`, e.g. `variance_percentile_v` calculates total variance across v-dimension and then rolling percentile across h-dimension).
2. Select cutoff as 50% of 90-quantile
3. Rescale filtered image with specified cutoff by x0.25
4. Apply gaussian filter with sigma=0.2 and cutoff of 0.4 -- this should be parameters of final E2E-solution 

### Third step -- identify region
1. Iteratively find split-lines
   1. asd
   2. qwe
2. qwe

## Code
```
text_line_delta, text_line_deltas = transform.get_text_line_delta(src3)
src4 = transform.filter_variance(src3, (text_line_delta//2, text_line_delta//2), 50, 50)
text_cutoff = np.percentile(src4, 90)/2

src5 = skimage.transform.rescale(src4>text_cutoff, scale=0.25)>0.0
src6 = skimage.filters.gaussian(src5, sigma=0.2)>0.4

vsplits = transform.search_region_vsplit(src6, np.pi*3/8, num_angles=131,
                                         window_size_1d=15, max_value=2, zero_threshold=10,
                                         min_split_abs=100, max_split_pct=0.10)

src7 = transform.erase_regions(src4, vsplits, dsz=4)
```

# Find skewed lines (MVP #03)
This one was the most challenging, since many tests failed.

# Optimize lines by centering (MVP #04)

# Detect words (MVP #05)