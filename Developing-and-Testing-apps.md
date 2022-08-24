## Environment setup

To develop and tests your apps locally, you need to setup a conda environment like the one on web-kadi. The web-kadi repository has an environment.yml file for this (there are actually two versions: [flight](https://github.com/sot/web-kadi/blob/master/flight/environment.yml) and [test](https://github.com/sot/web-kadi/blob/master/flight/environment.yml)). Get the file and run:
```
conda create --name web
conda activate web
conda env update --file environment.yml
```
