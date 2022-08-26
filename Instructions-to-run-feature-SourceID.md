### Instructions for setting up a development software area using feature/SourceID
26-Aug-2022 - Work in progress (the following steps have been verified to work)

Reference links:
* current dev cycle: [v3.1.0 tag collector](https://docs.google.com/spreadsheets/d/1yPNWi11mpVNB_TaaNvQZuzVSt3k9S34a1sUFM_WBHfk), [Github Project(Beta) View of v3.1.0 Issues](https://github.com/orgs/DUNE-DAQ/projects/5/views/16)
* general development: [software development workflow](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-release/development_workflow_gitflow/#phase-1-active-development-period), [DUNE DAQ Software Style Guide](https://dune-daq-sw.readthedocs.io/en/latest/packages/styleguide/)
* testing: [v3.0.0 Test Spreadsheet](https://docs.google.com/spreadsheets/d/1M0izRNNuv1pHVBbMfo4BPeCB3z_-MBFdNUgIS_vSPho/edit?usp=sharing), [v3.1.0 Test Spreadsheet](https://docs.google.com/spreadsheets/d/1pwCJKMOY3kYqr3UfVD5UetC4f1lgQWDA9_XWkz_0Zoc/edit?usp=sharing), [NP04 computer inventory](https://twiki.cern.ch/twiki/bin/view/CENF/ComputerAssignments)
* other: [Working Group task lists](https://docs.google.com/spreadsheets/d/1q-aWGE42HWq0U6Cns2xQfGpxpBKQsgCIF8KxFdRsa5s), [List of DUNE-DAQ GitHub teams and repos](https://github.com/DUNE-DAQ/daq-release/blob/develop/docs/team_repos.md)
* Main [grafana dashboard](http://np04-srv-009:3000/d/ZQf3HyLnz3/daq-overview?orgId=1&refresh=5s)

1. create a new software area based on the latest NT nightly build (see step 1.iv for the exact `dbt-create` command to use)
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
      setup_dbt latest-spack
      dbt-create -c -n NT22-08-25 <work_dir>  # works for both C7 and CS8
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the DUNE-DAQ software has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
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
            git clone https://github.com/DUNE-DAQ/daqconf.git -b feature/SourceID
            cd ..
        fi

        ```
1. setup the work area and build the software
   ```
   dbt-workarea-env
   git clone https://github.com/DUNE-DAQ/nanorc.git -b develop
   cd nanorc ; pip install -U . ; cd ..
   dbt-build -j 20

   ```
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/0XzhExSIMQJUsp0/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
   * e.g. `curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/0XzhExSIMQJUsp0/download`
1. prepare a daqconf.ini file, e.g.:
```
# These sections must be present for defaults to be populated in config map.
# Override parameters as needed

[daqconf]
ers_impl=cern
opmon_impl=cern

[timing]

[readout]
enable_software_tpg = true
data_rate_slowdown_factor = 10
#clock_speed_hz = 62500000
#data_file = ./wib2-frames.bin
readout_sends_tp_fragments = false

[trigger]
trigger_activity_config = dict(prescale=1000)
trigger_window_before_ticks = 10000
trigger_window_after_ticks = 10000
trigger_rate_hz = 0.1

[dataflow]

[dataflow.dataflow0]

[dqm]

```
1. prepare a hardware map file, listing the detector links (true or fake) that you want to run with, e.g.:
```
# DRO_SourceID DetLink DetSlot DetCrate DetID DRO_Host DRO_Card DRO_SLR DRO_Link 
100 0 4 6 3 localhost 0 0 0
101 1 4 6 3 localhost 0 0 1
```

1. Generate a configuration, e.g.:
```
daqconf_multiru_gen -c ./daqconf.ini --hardware-map-file ./my_hw_map.txt my_test_config
```
1. `nanorc <config name> <partition name> boot conf start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc my_test_config ${USER}-test boot conf start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc my_test_config ${USER}-test` by itself and input the commands individually
   * &#x1F53A;Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`).
   * &#x1F53A;Also Please Note:&#x1F53A; On lxplus, you may need to use the "`--kerberos`" option to nanorc in order to get the DAQ applications to boot (e.g. `nanorc --kerberos <other options and arguments>`).

1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./dbt-env.sh`
   * `dbt-workarea-env`
   * `dbt-build`  # if needed

### Instructions for using the `HDF5LIBS_TestDumpRecord` utility
This utility can be used to print out information from the HDF5 raw data files.  To invoke it use
* `HDF5LIBS_TestDumpRecord <filename>`

### Getting an overview of the HDF5 file structure
```bash
h5dump-shared -H <filename>
```
