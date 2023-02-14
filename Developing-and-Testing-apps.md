## Environment setup

To develop and tests your apps locally, you need to setup a conda environment like the one on web-kadi. The web-kadi repository has an environment file for this (there are actually two versions: [flight](https://github.com/sot/web-kadi/blob/master/flight/environment.yml) and [test](https://github.com/sot/web-kadi/blob/master/flight/environment.yml)). Here is an example: [environment.yml](https://gist.github.com/javierggt/ec59fbea0a6ce46cca384237813351c6). Get the file and run:
```
conda create --name ska3-flight-web
conda activate ska3-flight-web
conda env update --file environment.yml
```

## Kadi-apps configuration

- Get the files I have in `/home/jgonzale/kadi-apps-config` and place them somewhere in your machine. This includes a `config.py` file and a JSON file with devel credentials.
- Edit the `config.py` file.
- Edit `kadi_apps/settings/devel.py` in the local git repo. This file needs to be changed for each user (I know, not ideal). Change it so `KADI_APPS_CONFIG_DIR` points to where you placed the config files in the last step.

## Running the development server

change to the kadi-apps local directory and do:
```
./kadi_apps/app.py 
```

Open http://127.0.0.1:5000

