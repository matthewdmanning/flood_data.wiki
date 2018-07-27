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

```
Rscript model_flood_counts_rf_ps_cln.r
ls -ltr ../data/
-rw-r--r--  1 jenchang  staff   1.6M Jul 26 14:56 rf_out_train.csv
-rw-r--r--  1 jenchang  staff   677K Jul 26 14:56 rf_out_test.csv
-rw-r--r--  1 jenchang  staff   1.5M Jul 26 14:56 poisson_out_train.csv
-rw-r--r--  1 jenchang  staff   672K Jul 26 14:56 poisson_out_test.csv
```

You may need to install R libraries (caret and randomForest). Run R interactively to install R libraries

```
R
```

From inside the R session run 

```
install.packages("caret")
install.packages("randomForest")
```

Then run Rscript again

```
Rscript model_flood_counts_rf_ps_cln.r
ls -ltr ../data/

-rw-r--r--  1 jenchang  staff   1.6M Jul 26 14:56 rf_out_train.csv
-rw-r--r--  1 jenchang  staff   677K Jul 26 14:56 rf_out_test.csv
-rw-r--r--  1 jenchang  staff   1.5M Jul 26 14:56 poisson_out_train.csv
-rw-r--r--  1 jenchang  staff   672K Jul 26 14:56 poisson_out_test.csv
```

Run the last python script. Note that it has an argument `out`.

```
python plot_count_model_results.py out
ls -ltr ../data/*.png

-rw-r--r--@ 1 jenchang  staff    87K Jul 27 09:49 ../data/results_poisson_out.png
-rw-r--r--@ 1 jenchang  staff    86K Jul 27 09:49 ../data/results_rf_out.png
-rw-r--r--@ 1 jenchang  staff   138K Jul 27 09:49 ../data/out_results_together.png
```

You can open the png to see the plots.

