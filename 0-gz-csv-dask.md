
dask dd.read_csv gzip  

https://stackoverflow.com/questions/39924518/how-to-read-a-compressed-gz-csv-file-into-a-dask-dataframe  

import dask.dataframe as dd
df = dd.read_csv("Data.gz", compression='gzip')


df = dd.read_csv(os.path.join(tdir, '*.csv.gz'), compression='gzip')   




