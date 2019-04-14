# Detect orientation (MVP #01)
## Idea
1. Resize to small size [out-of-scope of PoC]
2. Perform Radon transform (Hough is discrete variant)
3. For each angle calculate variance
4. Select angle corresponding to maximal variance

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
   1. Calculate Radon transform of image at current step (possibly after previous splits)
   2. Select 2d local minimas (local minimas over offsets, that are global minimas inside specified window size)
   3. Select best local minima (based on value, % cut and absolute cut calculated as integral by offset)
   4. Recover true offset by using `global_offset_from_subgrid` from `local_radon`
   5. Erase irrelevant data from image
2. Use split-lines to erase data from original image by applying split lines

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

# Find skewed lines and optimize them (MVP #03 & #04)
This one was the most challenging, since many tests failed.

## Idea

### First step -- apply filters and transformations
1. Use filters from previous section
2. Apply local-maxima filter (1 if considered pixel is local-maxima in v-dimension, 0 otherwise)

### Second step -- find support curves
*This one is the slowest step of all*
1. Find "most-texty" regions (i.e. where starts 1d-change)
2. Select support points as local maximas with specified stride
3. Extend curves both ways from specified points:
   1. Find local angle
      1. Calculate radon-transform
      2. For each angle calculate sum of x-square (as proxy to variance)
      3. Apply multiplicative regularization `np.power((reg_coef + max_ang - np.abs(angles)) / (reg_coef + max_ang), reg_power)`
      4. Select argmax angle
   2. Run 0.5-step and recalculate angle (as in Runge-Kutta)
   3. Test whether reached end or continue 

### Third step -- find all curves
1. Interpolate and extrapolate support curves to cover whole image
2. Integrate over each curve
3. Select local maximas above certain threshold being global maxima inside certain window
4. Recover lines from selected points
5. Optimize each line by using following algorithm:
  1. For specified segment test different offsets
  2. Find local maxima by using gradient ascend -- needed offset
  3. Split into two halves and repeat

## Code
```
src8 = filters.local_maxima_v(src7, 1, text_line_delta//2, text_cutoff)*1.0

curves = skew_line.create_support_curves(src8, 20, (40, 50))

ires, imeta = skew_line.integrate_curves(src8, curves)
ids = skew_line.select_line_candidates(ires, text_line_delta//2, min_value=20, minmax_ratio=0.8)

all_curves = []
for i in ids:
    if len(imeta[i])>2:
        tmp_j, tmp_i = skew_line.interpolate_between_curves(np.arange(src8.shape[1]), 0, src8.shape[0]-1, imeta[i][0], imeta[i][1], imeta[i][2])
    else:
        tmp_j, tmp_i = skew_line.offset_curve(np.arange(src8.shape[1]), imeta[i][0], imeta[i][1])
    res_j, res_i = skew_line.optimize_curve(src8, tmp_j, tmp_i, offset=4, min_window=20)
    all_curves.append((res_j, res_i))
```
# 

# Extract lines (MVP #05)
## Idea
1. Identify curve height by finding local minima around it and applying margin
2. Create new image and with certain vertical offset copy data using curve

## Code
```
extracted_lines = transform.extract_lines_from_image(srcr, src7, all_curves, text_line_delta, 20, height_margin=0.5)
```

# Extract words (MVP #06)
## Idea
1. Run stddev-filter on image
2. Calculate maximum across j-axis (i.e. single stroke shall be enough for word)
3. Find and filter words based on cutoff value and mean-value
4. Convert curve and extract image from provided data

## Code
```
extracted_words = []
for (line_img, line_crv, line_off) in extracted_lines:
    extracted_words.append(transform.extract_words_from_line(line_img, *line_crv, line_off,
                                                       filter_size=text_line_delta//2))
```