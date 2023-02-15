### Instructions for setting up a software area for Connectivity Service consolidation work
15-Feb-2023 - Work in progress (the following steps have been verified to work)

1. create a new software area based on the latest nightly build (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, and need to clone packages, add the following lines to your .gitconfig file (no need to activate proxy globally, so you won't forget to disable it...):
      ```
      [http]
        proxy = http://np04-web-proxy.cern.ch:3128
        sslVerify = false
      ```

   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt latest
      dbt-create -n N23-02-15 <work_dir>
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the DUNE-DAQ software has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/dockerfiles/c8-spack.dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
1. add any desired repositories to the /sourcecode area. An example is provided here.
   1. clone the repositories (the following block has some extra directory checking; it can all be copy/pasted into your shell window)
        ```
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
            # finally, do the repo clone(s)
            git clone https://github.com/DUNE-DAQ/daqconf.git -b develop
            git clone https://github.com/DUNE-DAQ/daq-systemtest.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop
            cd ..
        fi

        ```
1. setup the work area, install the latest _nanorc_ version, and build the software
   ```
   dbt-workarea-env
   git clone https://github.com/DUNE-DAQ/nanorc.git -b develop
   cd nanorc ; pip install -U . ; cd ..
   git clone https://github.com/dune-daq/microservices.git -b gcrone/ConnectivityService
   pip install -U microservices/connection-service
   dbt-build -j 20
   dbt-workarea-env

   ```
1. fetch copies of sample data files and put them into ./ (if you put the data anywhere else you'll need to specify that location when you create the `confgen` snippets below).
   * ProtoWIB (frames.bin):
      ```
      cp -v `assets-list -c 9f14e12a0ebdaf207e9e740044b2433c | tail -1 | awk '{print $NF}'` .
      ```
   * DUNE-WIB (wib2-frames.bin):
      ```
      cp -v `assets-list -c 0c9ed91bbda14d9baa170e4138d56fcd | tail -1 | awk '{print $NF}'` .
      ```
1. prepare a daqconf.json file, e.g.:
   ```JSON
   {
     "boot": {
       "use_connectivity_service": true
     }, 
     "readout": {
       "data_rate_slowdown_factor": 10,
       "readout_sends_tp_fragments": false
     },
     "trigger": {
       "trigger_activity_config": {"prescale":1000},
       "trigger_window_before_ticks": 1000,
       "trigger_window_after_ticks": 1000,
       "trigger_rate_hz": 1.0
     }
   }
   ```

   <details>
     <summary>Another option</summary>

      ```JSON
      {
        "boot": {
          "use_connectivity_service": true
        }, 
        "dataflow": {
            "apps": [
                { "app_name": "dataflow0" },
                { "app_name": "dataflow1" }
            ]
        },
        "readout": {
          "enable_software_tpg": true,
          "data_rate_slowdown_factor": 10,
          "readout_sends_tp_fragments": false
        },
        "trigger": {
          "enable_tpset_writing": true,
          "trigger_activity_config": {"prescale":1000},
          "trigger_window_before_ticks": 1000,
          "trigger_window_after_ticks": 1000,
          "trigger_rate_hz": 1.0
        }
      }
      ```

   </details>

1. prepare a hardware map file (e.g. my_hw_map.txt), listing the detector links (true or fake) that you want to run with, e.g.:
   ```
   # DRO_SourceID DetLink DetSlot DetCrate DetID DRO_Host DRO_Card DRO_SLR DRO_Link 
   100 0 0 1 3 localhost 0 0 0
   101 1 0 1 3 localhost 0 0 1
   ```
   The hw map for the NP04 coldbox can be found [here](https://github.com/DUNE-DAQ/detchannelmaps/blob/feature/SourceID/config/pd2hd/PD2HDHardwareMap_v1.txt).
1. Generate a configuration, e.g.:
   ```
   daqconf_multiru_gen -c ./daqconf.json --hardware-map-file ./my_hw_map.txt my_connsvc_config
   ```
1. Start the Connectivity Service in a dedicated window
   ```
   # cd <work_dir>
   source ./env.sh
   export CONNECTION_FLASK_DEBUG=2
   gunicorn -b 0.0.0.0:5000 --workers=1 --worker-class=gthread --threads=2 --timeout 5000000000 connection-service.connection-flask:app
   ```
1. `nanorc <config name> <partition name> boot conf start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc my_connsvc_config ${USER}-test boot conf start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc my_connsvc_config ${USER}-test` by itself and input the commands individually
   * &#x1F53A;Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`).
   * &#x1F53A;Also Please Note:&#x1F53A; On lxplus, you may need to use the "`--kerberos`" option to nanorc in order to get the DAQ applications to boot (e.g. `nanorc --kerberos <other options and arguments>`).

1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./env.sh`
   * `dbt-build`  # if needed
   * `dbt-workarea-env`  # if needed

### Sample integration tests

There are a few integration tests available in the _integtest_ directory of the _dfmodules_ package.  To run them, we suggest adding the _dfmodules_ package to your software area, rebuilding your area, `cd sourcecode/dfmodules/integtest`, and cat the README file to view the suggestions listed within it.  (Those suggestions are along the lines of downloading an appropriate input data file and running a test with a command like `pytest -s minimal_system_quick_test.py --frame-file $PWD/frames.bin`.)

