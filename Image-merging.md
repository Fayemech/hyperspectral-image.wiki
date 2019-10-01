This page will mainly talk about the image merging

  For the image merging, the purpose here is that we want to use the 2D-image pair to get the feature points pair to calculate the homography matrix applied on the hyperspectral image to get the stitching image about the hyperspectral wavelength. In the below, I will show how to do that step by step.

This was the feature points we could obtained from image1.
<a href="https://sm.ms/image/UwldZW8HApa41nq" target="_blank"><img src="https://i.loli.net/2019/10/02/UwldZW8HApa41nq.png" ></a>
*****
This was the feature points we could obtained from image2.
<a href="https://sm.ms/image/kPO8SxZBgp6E9rV" target="_blank"><img src="https://i.loli.net/2019/10/02/kPO8SxZBgp6E9rV.png" ></a>
*****
In here, we draw the matched points after we selected.
<a href="https://sm.ms/image/OK42rJSh7RICGiX" target="_blank"><img src="https://i.loli.net/2019/10/02/OK42rJSh7RICGiX.png" ></a>

After we have two sets of matched feature points, there's a lot of library available which could be used to calculate the homography matrix.

The next step is to apply the matrix on the centerline of the image, just like what it looks like in the hyperspectral image.
