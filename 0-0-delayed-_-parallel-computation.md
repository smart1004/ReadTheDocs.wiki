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