### Instructions for setting up an IOManager test area
03-May-2022 - Work in progress (the following steps have been verified to work)

1. create a new software area based on the latest nightly release (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, enable the web proxy:
      ```sh
      source ~np04daq/bin/web_proxy.sh
      ```
   1. Here are the steps for creating the new software area:
      ```sh
      cd <directory_above_where_you_want_the_new_iomanager_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt latest
      # Example, check for more recent nightlies at /cvmfs/dunedaq-development.opensciencegrid.org/nightly
      dbt-create.py -c -n NT22-05-06 <work_dir>  # or dbt-create.py -c -n NT22-05-06-cs8 <work_dir>
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the MiniDAQ has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
1. add only repositories which have been adapted to work with IOManager to the /sourcecode area.
   1. clone the repositories (the following block has some extra directory checking; it can all be copy/pasted into your shell window)
        ```sh
        # change directory to the "sourcecode" subdir, if possible and needed
        if [[ -d "sourcecode" ]]; then
            cd sourcecode
        fi
        # double-check that we're in the correct subdir
        current_subdir=`echo ${PWD} | xargs basename`
        if [[ "$current_subdir" != "sourcecode" ]]; then
            echo ""
            echo "*** Current working directory is not \"sourcecode\", skipping repo clones"
        else
            # do the repo clone(s)
            git clone https://github.com/DUNE-DAQ/appfwk.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/dfmessages.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/iomanager.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/ipm.git -b develop
            git clone https://github.com/DUNE-DAQ/listrev.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/networkmanager.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/serialization.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/utilities.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/daqconf.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/dqm.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/timinglibs.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/trigger.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/readoutlibs.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/fdreadoutlibs.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/flxlibs.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/ndreadoutlibs.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/readoutmodules.git -b feature/iomanager
            git clone https://github.com/DUNE-DAQ/wibmod.git -b develop
            git clone https://github.com/DUNE-DAQ/sspmodules.git -b feature/iomanager

            # Update dbt-build-order.cmake
            cp dbt-build-order.cmake{,.bak} # Make a backup
            # Explaination: Add "serialization" and "iomanager" after "networkmanager", delete the line following "listrev" ("serialization")
            sed -i -e '/"networkmanager"/a\                "serialization"\n                "iomanager"' -e '/"listrev"/{n;d}' dbt-build-order.cmake
            cd ..
        fi

        ```
1. setup the work area and build the software
   ```sh
   dbt-workarea-env
   # --- Fetch and install NanoRC (install needs to be done after dbt-workarea-env)
   git clone https://github.com/DUNE-DAQ/nanorc.git -b feature/iomanager
   pip install -U ./nanorc
   # ---
   dbt-build.py
   dbt-workarea-env  # we re-run this to pick up locally-built libraries, binaries, and scripts

   ```
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `listrev` integration test below).
   * e.g. `curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download`
1. `listrev_gen --apps <appspecs> <subdir name to use for generated config files>`
   * <appspecs> can be either "s" or any set of `--apps` options such that "g", "r", and "v" are all present
       * e.g. --apps "gr" --apps "v", --apps "gv" --apps "r"
1. `nanorc <config name> boot init conf start <run number> wait 60 stop scrap terminate`
   * e.g. `nanorc mdapp_5proc boot init conf start 111 wait 60 stop scrap terminate`
   * or, you can simply invoke `nanorc mdapp_5proc` by itself and input the commands individually
   * &#x1F53A;Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`).
   * &#x1F53A;Also Please Note:&#x1F53A; On lxplus, you may need to use the "`--kerberos`" option to `nanorc` in order to get the DAQ applications to boot (e.g. `nanorc --kerberos <other options and arguments>`).
1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./dbt-env.sh`
   * `dbt-workarea-env`
   * `dbt-build.py`  # if needed

### Sample integration tests

There is a integration test available in the _integtest_ directory of the _listrev_ package.  To run it, `cd sourcecode/listrev/integtest`, `pytest -s listrev_test.py --frame-file $DBT_AREA_ROOT/frames.bin`.)

