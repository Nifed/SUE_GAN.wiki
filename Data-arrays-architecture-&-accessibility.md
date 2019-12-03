# Data arrays architecture & accessibility

## Data arrays files location and stats : 

Our data arrays are containing all the Mel Spectrograms associated with the genre of the song they're referring to.

Those data are spreaded in three different '.npz' (numpy archives) files, respectively: 

* test_spectrograms.npz (10% of total data - ~ 800 samples)
* validation_spectrograms.npz (10% of total data - ~ 800 samples)
* traning_spectrograms.npz (80% of total data - ~ 5400 samples) **TO CREATE**

## Array structure

Each of those array are two dimensions and are composed like this:

* Index 0 : 2D array that contain all the Mel Spectogram index/value
* Index 1 : Spectogram music genres index (see section below for index details)

## Music genre index values

* 1 : Electronic
* 2 : Experimental
* 3 : Folk
* 4 : Hip-Hop
* 5 : Instrumental
* 6 : International
* 7 : Pop
* 8 : Rock 

## Useful functions

### Read a npz file and store datas

```python
npzfile = np.load('test_spectrograms.npz')
x_test = npzfile['arr_0'] # Spectrograms array
y_test = npzfile['arr_1'] # Associated genres IDs
```

 
