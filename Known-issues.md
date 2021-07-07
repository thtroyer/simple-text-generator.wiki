Place to house known issues here, including possible workarounds.

# textgenrnn issues

This project utilizes textgenrnn to handle all machine learning.  It seems to be a somewhat neglected project these days and may be replaced within this project at some point, but that library does RNN training reasonably well.  It also has some issues I've found, discussed below.

## Training fails to make progress.
This usually happens when the training set is way too small.  Try adding additional data to the training set and try again.

## Training is way too slow.
This seems to happen when data sets are very large.  I may try to add some mitigation within the project, but for now maybe try trimming your data set a bit.  I have the best luck with thousands to tens of thousands of items to train.  Throwing megabytes of data seems to slow down the training too much to be worth it.

## Model diverges suddenly / Model begins spewing garbage
I've noticed this happens if the length of the training sets is too long.  textgenrnn seems to be happy with smaller words/short sentences than with very long data.

## Model diverges slowly
Loss usually goes down while training.  Sometimes loss hits a low point and begins increasing with additional training.  See if the model produces reasonable results anywhere along this area and use that model, or re-evaluate your data set and try again.

## Model memorized the input data
This is overfitting and can happen if you train the model too long or if the data set isn't diverse enough.  Using the dropout parameter might help, but this is likely an input data issue.
