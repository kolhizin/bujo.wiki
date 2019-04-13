# Description of module `Transform`

## Function `get_text_angle`
### Signature
`get_text_angle(image, min_local_maxima_dst=5, interval_points=[0.75, 0.50, 0.25])`

### Arguments
* **image** -- image to be assessed, asumed to be grey-scale with [0, 1] range
* **min_local_maxima_dst** -- minimal distance in angles between 2 local maximas
* **interval_points** -- locations (as percentage of maximum to mean-level) at which to take angle measurements (for variability or accuracy of identified angle

### Returns
List of (**angle**, **magnitude**, **intervals**)
* **angle** -- local maxima in order of decreasing magnitude
* **magnitude** -- measure of extremity of local maxima compared to overall variability
* **intervals** -- list of size of `len(interval_points)` with tuples `(angle0, angle1)`

### Algorithm
1. Calculate Radon transform
2. Calculate variance of transformed image of angle dimension
3. Select local maximas