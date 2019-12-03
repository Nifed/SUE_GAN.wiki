# Data arrays architecture & accessibility

## Data arrays files location and stats : 

Our data arrays are containing all the Mel Spectrograms associated with the genre of the song they're referring to.

Those data are spreaded in three different '.npz' (numpy archives) files, respectively: 

* test_spectrograms.npz (10% of total data - ~ 800 samples)
* validation_spectrograms.npz (10% of total data - ~ 800 samples)
* training_spectrograms.npz (80% of total data - ~ 6400 samples) **TO CREATE**

## Array structure

Each of those arrays is two dimensions and are composed like this:

* Index 0: a 2D array that contains all the Mel Spectograms indexes/values
* Index 1: Spectrogram music genres index (see the section below for index details)

## Music genre index values

* 1 : Electronic
* 2 : Experimental
* 3 : Folk
* 4 : Hip-Hop
* 5 : Instrumental
* 6 : International
* 7 : Pop
* 8 : Rock 

```python
{1: 'Electronic', 2: 'Experimental', 3: 'Folk', 4: 'Hip-Hop', 5: 'Instrumental', 6: 'International', 7: 'Pop', 8: 'Rock'}
```

## Useful functions

### Read a '.npz' file and store data

```python
npzfile = np.load('test_spectrograms.npz')
x_test = npzfile['arr_0'] # Spectrograms arrays
y_test = npzfile['arr_1'] # Associated genres IDs
```

### Display a spectrogram

```python
def display_sample_spectrogram(array_index):
   
   spectogram = X_train[array_index] # spectrogram available at index "array_index"
   plt.figure(figsize=(10, 5))
   librosa.display.specshow(spectogram.T, y_axis='mel', x_axis='time')
   plt.colorbar(format='%+2.0f dB')
   plt.title('Melspectogram for index ' + str(array_index))
   plt.tight_layout()
```


 
