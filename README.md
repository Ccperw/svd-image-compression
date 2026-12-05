# How Much of a Photo Can You Throw Away?
![Original photo and three compressed versions](figures/hero.png)
****A 512 × 512 photo needed 12.18 times fewer stored values with less than 10% reconstruction error, while rotating stripes from 0° to 45° increased the storage needed for less than 5% error by 64 times.****

## The question
How much image data can we remove while keeping a recognizable picture? We investigated how the number of SVD terms affects storage and reconstruction error, and whether different image patterns compress equally well.

## The idea
A grayscale image is a matrix of brightness values. The singular
value decomposition (SVD) writes any matrix as a sum of simple
rank-one pieces, ordered from most to least important:
$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$
Keeping only the first k pieces needs k(m + n + 1) numbers
instead of mn. The Eckart-Young theorem says no other choice of
k pieces gives a smaller error.

## Results
1. **[Storage vs. quality.]** The camera image needed 21 terms for less than 10% error and a compression ratio of 12.18, compared with 73 terms for less than 5% error and a ratio of 3.50.
![Error vs. compression](figures/error_vs_ratio.png)
2. **[Which images the SVD likes.]** Rotating the striped image from 0° to 45° increased the number of terms needed for less than 5% error from 1 to 64, increasing storage from 513 to 32,832 numbers.
![Same stripes, different angles](figures/angles.png)

## Limitations
- Our compression ratios compare the number of stored values, rather than actual file sizes, and assume each value uses the same amount of storage.
- Relative error measures numerical differences, so it does not directly measure how recognizable or readable an image looks.
- Keeping more terms can eliminate the storage savings: the camera image needed 263 terms for less than 1% error, giving a compression ratio of only 0.97.
- Approximations can produce brightness values outside 0–255. At rank 20, the camera image had 2,634 such pixels; clipping them reduced relative error from 10.12% to 10.08%.

## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Our functions are in `src/compress.py`.

## Data and references
- Test images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: taken by us.
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.

## Use of AI tools
Used for the understanding of code
## About
Cooper Whaley, MATH 344L, University of South Carolina, Fall 2026.
