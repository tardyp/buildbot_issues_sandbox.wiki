This is the log of the steps used to install buildbot under OS X 10.8.2:

1. Create a user to run the buildbot master. This can be done either from the GUI or from the terminal using `dscl` tool as explained [[in this question|http://serverfault.com/questions/20702/how-do-i-create-user-accounts-from-the-terminal-in-mac-os-x-10-5]]. In any case, the subsequent steps should be done as buildbot user, e.g. inside `sudo -u buildbot zsh` shell.
1. Set up a virtual environment (the name and location is arbitrary, of course, choose whatever you prefer) for buildbot and activate it:
```sh
% curl -O https://raw.github.com/pypa/virtualenv/master/virtualenv.py
% python virtualenv.py env/2.7
% . ./env/2.7/bin/activate
```
1. Install the dependencies, notice that specific versions of SQLAlchemy and SQLAlchemy-Migrate packages must be used, buildbot doesn't work with newer versions as of time of this writing (0.8.7p1) and that I didn't find a way to convince pip to install an older version of SQLAlchemy-Migrate without using an explicit URL as done below:
```sh
% pip install Twisted pysqlite simplejson jinja2 python-dateutil 'SQLAlchemy==0.6' https://pypi.python.org/packages/source/s/sqlalchemy-migrate/sqlalchemy-migrate-0.7.1.tar.gz
```
1. Install buildbot itself:
```sh
% pip install buildbot{,-worker}
```
1. If you want to run tests:
```sh
% pip install mock
% trial buildbot.test

# Expect tons of output and something like "PASSED (skips=7, successes=2129)" at the end.

% pip uninstall mock
% rm -rf _trial_temp
```
1. Create a new master as usual and proceed with configuring it:
```sh
% buildbot create-master -r mymaster
% cp mymaster/master.cfg.sample mymaster/master.cfg
% vim mymaster/master.cfg
% buildbot checkconfig mymaster/master.cfg
```
