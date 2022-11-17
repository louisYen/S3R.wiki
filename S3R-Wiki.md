Welcome to the S3R wiki!

1. Generation of `<dataset>_regular_features-2048dim.training.pickle`

This file collects all normal-video (regular-video) training features of the UCF-Crime dataset, where we use the features from [this work](https://github.com/tianyu0207/RTFM). And the format of this file is a python dictionary with the contents of
```python
{'feature':\
    {<video_name>: video_feature},\
    {...},\
}\
```

Now, let's look at the generation steps of this file. Take `ucf-crime_regular_features-2048dim.training.pickle` for example.\
The generation steps are:

```python
Notation:
T: number of original snippets
T': number of sampled snippets, we set T' to be 32
N: number of croppings
C: number of channels
```

Steps:\
 I.   Download UCF-Crime features from this [work](https://github.com/tianyu0207/RTFM)\
 II.  Collect all normal-video features, where the dimension of each feature is $(T, N, C)$\
 III. Sample $32$ snippets for each normal-video feature, where the dimension of each sampled feature is $(T'=32, N, C)$\
 IV.  Transpose the sampled feature from $(T', N, C)$ to $(N, T', C)$\
 V.   Put all sampled features into a dictionary\
 VI.  Save this dictionary with the filename of ucf-crime_regular_features-2048dim.training.pickle using the python pickle library.

Example:
```python

import pickle
with open('dictionary/ucf-crime/ucf-crime_regular_features-2048dim.training.pickle', 'rb') as f:
    d = pickle.load(f)

print(d['feature']['Normal_Videos002_x264'].shape)
> (10, 32, 2048)
```


