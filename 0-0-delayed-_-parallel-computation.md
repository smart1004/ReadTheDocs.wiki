https://docs.dask.org/en/latest/use-cases.html

Embarrassingly parallel computation

from dask import compute, delayed
values = [delayed(process)(x) for x in inputs]
Multiple Processes:

import dask.multiprocessing
results = compute(*values, scheduler='processes')
Distributed Cluster:

from dask.distributed import Client
client = Client("cluster-address:8786")
results = compute(*values, scheduler='distributed')

@@@@@@@@@@@@@@@@   
https://stackoverflow.com/questions/42550529/dask-how-would-i-parallelize-my-code-with-dask-delayed

https://stackoverflow.com/questions/44654906/parallel-excel-sheet-read-from-dask
