# Issues

* [resolved] Use pyramid expand to show the attention:
  
  ```
  alp_curr = alps[n,t,:].reshape(14,14)
  alp_img = skimage.transform.pyramid_expand(alp_curr, upscale=16, sigma=20)
  ```
