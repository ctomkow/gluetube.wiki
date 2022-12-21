## gluetube dev env

docker build -t gluetube-dev:0.1.0 -f dockerfile.dev .

docker volume create gluetube-db

docker volume create gluetube-cfg

docker run -itd --name gluetube-dev --net=host -v ~/code/gluetube/gluetube:/home/gluetube/.local/lib/python3.10/site-packages/gluetube -v ~/code/test_pipelines:/home/gluetube/.gluetube/pipelines -v gluetube-db:/home/gluetube/.gluetube/db gluetube-dev:0.1.0

docker exec -it gluetube-dev bash

## design

Interfaces (cli, gui) interact with the gluetubed socket. The daemon is responsible for making changes to both the scheduler and the database. Treat the database only as a user facing state view.

If a pipeline is in the database, then it should be scheduled. It can be paused and not running, but still registered in the scheduler. Then, if a pipeline is removed, it is deleted from the database and deleted from the scheduler.

Remember, don't touch the db directly. All write should be through an RPC call, otherwise there will be db/scheduler mis-matches which whould require a daemon reload to resolve.

## bugs
* run `gt schedule 1 --now` twice in a row with gluetube-pipelines repo inside codespaces.

```Traceback (most recent call last):
  File "/home/gluetube/.local/lib/python3.10/site-packages/gluetube/gluetubed.py", line 444, in _schedule_add_job
    runner = Runner(pipeline[0], pipeline[1], pipeline[2], pipeline[3], schedule_id, gt_cfg)
AttributeError: 'NoneType' object has no attribute 'pipeline_dir'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/gluetube/.local/lib/python3.10/site-packages/gluetube/gluetubed.py", line 154, in _main
    getattr(self, func)(*args, **kwargs)
TypeError: catching classes that do not inherit from BaseException is not allowed```
