# Master
The buildbot master is configured in `~/metabuildbot`.  It runs a workerport on port 9989 and web on port 8010.  It is set up to run from the source checkout in `~/metabuildbot/src`.

To start/stop/restart the master, use e.g.,
  buildbot reconfig ~/metabuildbot/

## Config
The Buildbot config itself is contained in https://github.com/buildbot/metabbotcfg, checked out at ~/metabuildbot/metabbotcfg, with a `master.cfg` symlink pointing into the directory.  Note that passwords are contained in the metabbotcfg directory, but are not stored in the git repository.

The builder configuration flows from the workers.  There are three types of builders: compatibility, worker-specific, and purpose-specific.  The compatibility builders run a particular version of Python and Twisted to check compatibility.  Workers are tagged with the versions of Python they support, and the builders use virtualenv to install various versions of Twisted.  For most of these builders, several workers are available, allowing better parallelism for faster results.

The worker-specific builders attempt to build on a specific worker.  This is usually to identify issues unique to that worker, e.g., certain versions of Windows or older SQLite versions in enterprise linux distributions.

Finally, the purpose-specific builders do things like generate documentation, run lint-like tools, or create a coverage analysis.

### Virtualenvs

Most of the builds use a virtualenv to contain the Buildbot install; these use a custom step (defined in builders.py) as well as a cache of Python packages at http://buildbot.net/pkgs.

# Workers
## Cygwin worker setup

  1. Installed cygwin 1.7 with:
    * curl
    * cvs
    * gcc4
    * gcc4-g++
    * git
    * libsqlite3-devel
    * mercurial
    * nano
    * python
    * sqlite3
    * subversion
    * (optional)
      * make
      * openssh
      * screen
      * vim
  1. Setup Tools (easy_install)
    * Latest from http://pypi.python.org/pypi/setuptools#files
    * -or-
    * curl -O http://pypi.python.org/packages/2.5/s/setuptools/setuptools-0.6c11-py2.5.egg
    * sh setuptools-0.6c11-py2.5.egg
  1. Install python dependencies
    * easy_install zope.interface
    * easy_install twisted
    * easy_install Jinja2
    * easy_install buildbot
    * easy_install simplejson
    * easy_install pysqlite
    * easy_install mock
  1. Create and start worker
    * mkdir ~/worker
    * cd ~/worker
    * buildbot-worker create-worker . host:port workername pwd
    * make start
  1. If you want to have the user auto-login
    1. run "control userpasswords2"
    1. Uncheck "User must enter username and password to use this computer", click OK and enter the user credentials
    1. Add a shortcut in startup to 'c:cygwininash.exe --login -c "cd worker && make start log"'
    1. Reboot


## Pure Windows setup
These are probably insufficient, for instance I seems I forgot to include the easy_install step. But easy_install is really fucked up on Windows so it's probably better to not even *try* this route.
  1. Python 2.6
    * http://python.org/download/
    * put it in the registry: http://effbot.org/zone/python-register.htm
  1. Update PATH
    * WinKey-Pause
    * Advanced Settings
    * Environment variables
    * Add to PATH: ;c:python26;c:python26scripts
        * or wherever Python is installed..
  1. Twisted and Zope
    * http://twistedmatrix.com/trac/wiki/Downloads#Windows
    * Install everything in the Windows section.
    * When you can't install, just copy it into C:[[Python26Libsite]]-packages
  1. Visual Studio Stuff
    * http://www.microsoft.com/downloads/en/details.aspx?familyid=a5c84275-3b97-4ab7-a40d-3802b2af5fc2&displaylang=en
  1. PyWin32
    * http://sourceforge.net/projects/pywin32/
       * download one of the binaries, not the source download sf seems to think you should use
  1. Jinja2
    * easy_install jinja2 (as an admin)
  1. mock
    * easy_install mock (as an admin)
    * If you can "import mock" as an admin but not as an user, fix the DACL (access rights):
       * CACLS c:python26libsite-packagesmock-0.6.0-py2.6.egg /g buildbot:F
       * (assuming that's the path to the egg, and your non-admin user is 'buildbot')
  1. buildbot
    * get the zip from http://buildbot.net/trac
    * unzip it
    * python setup.py install
  1. msysgit
    * http://code.google.com/p/msysgit/downloads/list
    * Use the Bash in PATH option
    * Use the "Checkout as-is, commit as-is" option.
  1. hack trial.bat
    * in C:[[Python26Scripts]], create a file named "trial.bat" with only this line:
    * @"%~dp0..python" "%~dp0trial.py" %*
  1. hack trial.py in the same dir
    * in C:[[Python26Scripts]], edit trial.py.  The existing logic is broken, as it does not add '.' if getuid is not present.  Change

        if hasattr(os, "getuid") and os.getuid() != 0:
            sys.path.insert(0, os.curdir)

    to

        #if hasattr(os, "getuid") and os.getuid() != 0:
        sys.path.insert(0, os.getcwd())

  1. If you want to have the user auto-login
    1. run "control userpasswords2"
    1. Uncheck "User must enter username and password to use this computer", click OK and enter the user credentials
    1. Add a shortcut in startup to 'c:\start-worker.bat' with this script containing 'buildbot-worker start'
    1. Reboot
  1. install sqlalchemy and sqlalchemy-migrate, checking that the buildbot user has permission to access them
  1. run "buildbot start"

## Mac OS X 10.6 Setup
1. Install MacPorts
   * This requires XCode, but X11 is not required
1. Install the following ports
   * git-core
   * python24
   * python25
   * python26
   * python27
1. (to be continued)
