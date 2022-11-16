### Instructions for setting up a v3.2.x software area
16-Nov-2022 - Work in progress (the following steps have been verified to work)

Reference links:
* general development: [software development workflow](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-release/development_workflow_gitflow/#phase-1-active-development-period), [DUNE DAQ Software Style Guide](https://dune-daq-sw.readthedocs.io/en/latest/packages/styleguide/)
* testing: [Main grafana dashboard](http://np04-srv-009:3000/d/ZQf3HyLnz3/daq-overview?orgId=1&refresh=5s), [NP04 computer inventory](https://twiki.cern.ch/twiki/bin/view/CENF/ComputerAssignments)
* other: [Tracking Project page](https://github.com/orgs/DUNE-DAQ/projects/5/views/31), [List of DUNE-DAQ GitHub teams and repos](https://github.com/DUNE-DAQ/daq-release/blob/develop/docs/team_repos.md)
<!--* [Tag Collector](https://docs.google.com/spreadsheets/d/1yPNWi11mpVNB_TaaNvQZuzVSt3k9S34a1sUFM_WBHfk)-->

1. create a new software area based on the dunedaq-v3.2.0 release (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools/README_spack/)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, and need to clone packages, add the following lines to your .gitconfig file (no need to activate proxy globally, so you won't forget to disable it...):
      ```
      [http]
        proxy = http://np04-web-proxy.cern.ch:3128
        sslVerify = false
      ```

   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v3.2_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt latest
      dbt-create -c dunedaq-v3.2.0 <work_dir>
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the MiniDAQ has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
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
            git clone https://github.com/DUNE-DAQ/appfwk.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/daqconf.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/detdataformats.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/dpdklibs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/dtpctrllibs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/fdreadoutlibs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/flxlibs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/rawdatautils.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/readoutlibs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/readoutmodules.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/sspmodules.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/trigger.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/triggeralgs.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/wibmod.git -b patch/v3.2.x
            git clone https://github.com/DUNE-DAQ/daq-systemtest.git -b dunedaq-v3.2.0
            cd ..
        fi

        ```
1. setup the work area, switch the patch version of _nanorc_, and build the software
   ```
   dbt-workarea-env
   git clone https://github.com/DUNE-DAQ/nanorc.git -b patch/v3.2.x
   cd nanorc ; pip install -U . ; cd ..
   dbt-build

   ```
1. fetch copies of sample data files and put them into ./ (if you put the data anywhere else you'll need to specify that location when you create the `confgen` snippets below).
   * e.g. `cp /cvmfs/dunedaq-development.opensciencegrid.org/sandbox/assets/files/0/f/9/frames.bin .` (ProtoWIB)
   * e.g. `cp /cvmfs/dunedaq-development.opensciencegrid.org/sandbox/assets/files/d/c/7/np04_hd_run017745_sample_wib2.bin .` (DUNE-WIB)
      * Please note that this DUNE-WIB file is fairly new to our testing. Previous DUNE-WIB files went by the names of `wib2-frames.bin` or `frames_wib2.bin`, and they often had the unfortunate feature of not having an integer number of super-chunks in them.  This new file was generated from data taken with real WIB2 electronics at NP04, as the filename implies.  It has an integer number of super-chunks in it, so we shouldn't see warning messages in the Readout App logs about problems with that.

1. prepare a daqconf.json file, e.g.:
   ```JSON
   {
     "readout": {
       "data_rate_slowdown_factor": 10,
       "clock_speed_hz": 62500000,
       "data_file": "./np04_hd_run017745_sample_wib2.bin",
       "readout_sends_tp_fragments": false
     },
     "trigger": {
       "trigger_window_before_ticks": 10000,
       "trigger_window_after_ticks": 10000,
       "trigger_rate_hz": 0.1
     }
   }
   ```

   <details>
     <summary>Another option</summary>

      ```JSON
      {
        "dataflow": {
            "apps": [
                { "app_name": "dataflow0" },
                { "app_name": "dataflow1" }
            ]
        },
        "readout": {
          "enable_software_tpg": true,
          "data_rate_slowdown_factor": 10,
          "clock_speed_hz": 62500000,
          "data_file": "./np04_hd_run017745_sample_wib2.bin",
          "readout_sends_tp_fragments": false
        },
        "trigger": {
          "enable_tpset_writing": true,
          "trigger_activity_config": {"prescale":1000},
          "trigger_window_before_ticks": 1250,
          "trigger_window_after_ticks": 1250,
          "trigger_rate_hz": 1.0
        }
      }
      ```

   </details>

1. prepare a hardware map file (e.g. my_hw_map.txt), listing the detector links (true or fake) that you want to run with, e.g.:
   ```
   # DRO_SourceID DetLink DetSlot DetCrate DetID DRO_Host DRO_Card DRO_SLR DRO_Link 
   100 0 4 6 3 localhost 0 0 0
   101 1 4 6 3 localhost 0 0 1
   ```
   The hw map for the NP04 coldbox can be found [here](https://github.com/DUNE-DAQ/detchannelmaps/blob/feature/SourceID/config/pd2hd/PD2HDHardwareMap_v1.txt).
1. Generate a configuration, e.g.:
   ```
   daqconf_multiru_gen -c ./daqconf.json --hardware-map-file ./my_hw_map.txt my_test_config
   ```
1. `nanorc <config name> <partition name> boot conf start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc my_test_config ${USER}-test boot conf start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc my_test_config ${USER}-test` by itself and input the commands individually
   * &#x1F53A;Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`), or with the addition to your .gitconfig file described above.
   * &#x1F53A;Also Please Note:&#x1F53A; On lxplus, you may need to use the "`--kerberos`" option to nanorc in order to get the DAQ applications to boot (e.g. `nanorc --kerberos <other options and arguments>`).

1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./dbt-env.sh`
   * `dbt-workarea-env`
   * `dbt-build`  # if needed

### Instructions for using the `hdf5_dump.py` script
This script can be used to print out information from the HDF5 raw data files.  To invoke it use
* `hdf5_dump.py -f <filename> -p all`

To see the list of available command-line options to the script use
   * `hdf5_dump.py -h`

### Dumping the binary content of a certain block from HDF5 file
To do that, there is a dedicated script that creates a binary file: `h5dump-shared`.
It requires as an input:
 * the path of the block we need to dump - `-d`
 * The output binary file name - `-o`
 * the HDF5 file to be dumped 
 
An example is:
```bash
h5dump-shared -d TriggerRecord00001/TPC/APA000/Link00 -bLE -o old.bin swtest_run000500_0000_eflumerf_20210512T133557.hdf5 
```

### Sample integration tests

There are a few integration tests available in the _integtest_ directory of the _dfmodules_ package.  To run them, we suggest adding the _dfmodules_ package to your software area, rebuilding your area, `cd sourcecode/dfmodules/integtest`, and cat the README file to view the suggestions listed within it.  (Those suggestions are along the lines of downloading an appropriate input data file and running a test with a command like `pytest -s minimal_system_quick_test.py --frame-file $PWD/frames.bin`.)

### Monitoring the system

When running with _nanorc_, metrics reports appear in the `info_*.json` files that are produced (e.g. `info_dataflow_<portno>.json`).  We can collate these, grouped by metric name, using `python -m opmonlib.info_file_collator info_*.json` (default output file is `opmon_collated.json`).

It is also possible to monitor the system using a [graphic interface](https://github.com/DUNE-DAQ/minidaqapp/wiki/Graphic-process-monitoring).

### Steps to enable and view TRACE debug messages 

Here are suggested steps for enabling and viewing debug messages in the TRACE memory buffer:
* set up your software area, if needed (e.g. `cd <work_dir>; source ./dbt-env.sh ; dbt-workarea-env`)
* `export TRACE_FILE=$DBT_AREA_ROOT/log/${USER}_dunedaq.trace`
   * this tells TRACE which file on disk to use for its memory buffer, and in this way, enables TRACE in your shell environment and in subsequent runs of the system with `nanorc`.
* run the application using the `nanorc` commands described above
   * this populates the list of already-enabled TRACE levels so that you can view them in the next step
* run `tlvls`
   * this command outputs a list of all the TRACE names that are currently known, and which levels are enabled for each name
   * TRACE names allow us to group related messages, and these names typically correspond to the name of the C++ source file
   * the bitmasks that are relevant for the TRACE memory buffer are the ones in the "maskM" column
* enable levels with `tonM -n <TRACE NAME> <level>`
   * for example, `tonM -n DataWriter DEBUG+5` (where "5" is the level that you see in the `TLOG_DEBUG` statement in the C++ code)
* re-run `tlvls` to confirm that the expected level is now set
* re-run the application
* view the TRACE messages using `tshow | tdelta -ct 1 | more`
   * note that the messages are displayed in reverse time order

A couple of additional notes:
* For debug statements in our code that look like `TLOG_DEBUG(5) << "test, test";`, we would enable the output of those messages using a shell command like `tonM -n <TRACE_NAME> DEBUG+5`.  A couple of notes on this...
   * when we look at the output of the bitmasks with the `tlvls` command, bit #5 is going to be offset by the number of bits that TRACE and ERS reserve for ERROR, WARNING, INFO, etc. messages.  At the moment, the offset appears to be 8, so the setting of bit "DEBUG+5" corresponds to setting bit #13.
   * when we view the messages with `tshow`, one of the columns in its output shows the level associated with the message (the column heading is abbreviated as "lvl").  Debug messages are prefaced with the letter "D", and they include the number that was specified in the C++ code.  So, for our example of level 5, we would see "D05" in the `tshow` output for the "test, test" messages.
* There are many other TRACE 'commands' that allow you to enable and disable messages.  For example,
   * `tonMg <level>` enables the specified level for *all* TRACE names (the "g" means global in this context)
   * `toffM -n <TRACE NAME> <level>` disables the specified level for the specified TRACE name
   * `toffMg <level>` disables the specified level for *all* TRACE names
   * `tlvlM -n <TRACE name> <mask>` explicitly sets (and un-sets) the levels specified in the bitmask
