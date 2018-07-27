You'll need at least 8Gb RAM to run the first script so we recommend using JetStream

* Log on to JetStream
* Create an Ubuntu 18.04 instance with at least 8Gb RAM (probably a large).
* Open your instance

Fetch code and data from github

```
git clone https://github.com/matthewdmanning/flood_data.git
cd flood_data
git checkout containers
```

Run locally.

```
cd code
python prepare_flood_events_table.py
```

You might need to install python modules using something similar to the following (example: pandas). 

```
python -m pip install pandas
```

After you run `prepare_flood_events_table.py` you should have `flood_events.csv` file in `data`

```
ls -ltr ../data/

-rw-r--r--  1 jenchang  staff   119K Jul 27 09:43 flood_events.csv
```

If that runs, then run the following

```
python by_event_for_model.py
ls -ltr ../data/

-rw-r--r--  1 jenchang  staff   536K Jul 26 14:45 for_model_avgs.csv
```


