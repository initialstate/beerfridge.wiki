Assuming you ran the "git clone https://github.com/InitialState/beerfridge.git beerfridge" command in Part 2, the final script that puts everything together is called beerfridge.py in your ~/beerfridge directory. (_https://github.com/InitialState/beerfridge/blob/master/beerfridge.py_)

A few settings need to be set in the script before you can run it. Open up beerfridge.py in your favorite text editor such as nano.

```
$ cd ~
$ cd beerfridge
$ nano beerfridge.py
```

Near the top of this file, there is a User Settings section. 

```python
# --------- User Settings ---------
WEIGHT_SAMPLES = 1500
WEIGHT_BASE = 83.04
WEIGHT_BOTTLE = 1.266
TEMPERATURE_DELAY = 60
BUCKET_NAME = "Beer Fridge"
BUCKET_KEY = "INSERT_BUCKET_KEY_HERE"
ACCESS_KEY = "INSERT_ACCESS_KEY_HERE"
# ---------------------------------
```

- WEIGHT_SAMPLES sets how many weight measurements the Wii Balance Board takes and averages before computing how many bottles are present. 1500 seemed to provide a nice balance of accuracy while not taking too long to complete. Feel free to tweak this setting to your liking.
- WEIGHT_BASE specifies the weight of your empty refrigerator in pounds. Use the value that you wrote down in the [Part 2: Final Destination](Part-2.-Final-Destination) section.
- WEIGHT_BOTTLE specifies the average weight of a bottle in pounds. Use the value that you wrote down in the [Part 2: Final Destination](Part-2.-Final-Destination) section.
- TEMPERATURE_DELAY specifies the delay in seconds between temperature measurements. If you stream a temperature measurement every 60 seconds, this will be ~44,000 data points per month.
- BUCKET_NAME specifies the name of the data bucket that will show up in your Initial State account.
- BUCKET_KEY should be set to a unique name. The BUCKET_KEY parameter allows you to append to an existing bucket or create a new bucket. Simply pick a name for this parameter (i.e. beerfridge1234).
- ACCESS_KEY is your Initial State account key that you used in the [Part 4: Initial State >>](Part-4.-Initial-State) section.

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)