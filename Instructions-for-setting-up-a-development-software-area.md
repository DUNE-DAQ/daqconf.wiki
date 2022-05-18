### Instructions for setting up a development software area
18-May-2022 - Work in progress (the following steps have been verified to work)

&#x1F53A;Please Note&#x1F53A; that as of 10-May, these instructions have modified to use `dbt-create` and `dbt-build` instead of `dbt-create.py` and `dbt-build.py` (no ".py" extension). [Although, the ".py" versions may still need to be used for a UPS-based software area.]

&#x1F53A;Also Please Note&#x1F53A; that as of 27-Apr, these instructions have modified to use Spack-based nightly builds as the basis for our development software areas.  The selection of whether to use UPS or Spack is encapsulated in whether you run `setup_dbt dunedaq-v2.11.0` or `setup_dbt dunedaq-v2.11.0-spack`, so there is still the option to use a UPS-based nightly build.  This is mentioned in the appropriate location below, but we wanted to also mention this change at the start of these instructions.

[Here are some reference links: [NP04 computer inventory](https://twiki.cern.ch/twiki/bin/view/CENF/ComputerAssignments), [Working Group task lists](https://docs.google.com/spreadsheets/d/1q-aWGE42HWq0U6Cns2xQfGpxpBKQsgCIF8KxFdRsa5s), [DUNE DAQ Software Style Guide](https://dune-daq-sw.readthedocs.io/en/latest/packages/styleguide/), [Testing spreadsheet](https://docs.google.com/spreadsheets/d/17u9ARrAuYHMqPIvBScDB5YA9GcVRUI683BXmScVYyyI/edit?usp=sharing)

1. create a new software area based on the 18-May release (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, enable the web proxy:
      ```
      source ~np04daq/bin/web_proxy.sh
      ```
   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_v2.11_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt latest-spack # or setup_dbt latest
      dbt-create -c -n N22-05-18 <work_dir>  # works for both C7 and CS8
      # different commands are needed for C7 and CS8 when using UPS: dbt-create.py -c -n N22-05-18 <work_dir> vs. dbt-create.py -c -n N22-05-18-cs8 <work_dir>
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
            git clone https://github.com/DUNE-DAQ/appfwk.git -b develop
            git clone https://github.com/DUNE-DAQ/daqconf.git -b develop
            git clone https://github.com/DUNE-DAQ/detdataformats.git -b develop
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b develop
            git clone https://github.com/DUNE-DAQ/iomanager.git -b develop
            git clone https://github.com/DUNE-DAQ/fdreadoutlibs.git -b develop
            git clone https://github.com/DUNE-DAQ/readoutlibs.git -b develop
            git clone https://github.com/DUNE-DAQ/readoutmodules.git -b develop
            git clone https://github.com/DUNE-DAQ/trigger.git -b develop
            git clone https://github.com/DUNE-DAQ/triggeralgs.git -b develop
            cd ..
        fi

        ```
1. setup the work area and build the software
   ```
   dbt-workarea-env
   dbt-build -j 16   # dbt-build.py for UPS
   dbt-workarea-env  # we re-run this to pick up locally-built libraries, binaries, and scripts

   ```
1. download a raw data file ([CERNBox link](https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download)) and put it into ./ (if you put the data anywhere else you'll need to specify that location when you run the `confgen` scripts below).
   * e.g. `curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download`
1. `daqconf_multiru_gen --host-ru localhost <other_options> <subdir name to use for generated config files>`
   * e.g. `daqconf_multiru_gen --host-ru localhost --latency-buffer-size 200000 -d ./frames.bin -o . -s 10 mdapp_5proc`
1. `nanorc <config name> boot init conf start <run number> wait 60 stop scrap terminate`
   * e.g. `nanorc mdapp_5proc boot init conf start 111 wait 60 stop scrap terminate`
   * or, you can simply invoke `nanorc mdapp_5proc` by itself and input the commands individually
   * &#x1F53A;Please Note:&#x1F53A; On the np04 DAQ cluster, the HTTP proxy must be disabled in order to get _nanorc_ to run correctly.  This can be done with `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`).
   * &#x1F53A;Also Please Note:&#x1F53A; On lxplus, you may need to use the "`--kerberos`" option to `nanorc` in order to get the DAQ applications to boot (e.g. `nanorc --kerberos <other options and arguments>`).
1. You can generate a configuration with multiple processes where supported by adding command-line options:
   1. multiple readout processes: --host-ru
      * `daqconf_multiru_gen --host-ru localhost --host-ru localhost [...] <other_options> mdapp_Nproc`
      * `nanorc mdapp_Nproc ...`
   1. multiple dataflow processes: --host-df
      * `daqconf_multiru_gen --host-df localhost --host-df localhost [...] <other_options> mdapp_Nproc`
      * `nanorc mdapp_Nproc ...`
1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./dbt-env.sh`
   * `dbt-workarea-env`
   * `dbt-build`  # if needed

### Instructions for using the `hdf5_dump.py` script
This script can be used to print out information from the HDF5 raw data files.  To invoke it use
* `python3 <path>/hdf5_dump.py -f <filename> -p both`

where
* `<path>` is one of
   * `$DBT_AREA_ROOT/sourcecode/dfmodules/scripts/hdf5dump` (if you have the _dfmodules_ repo checked out in your software area), or
   * `$DFMODULES_FQ_DIR/dfmodules/bin/hdf5dump` (otherwise)

To see the list of available command-line options to the script use
   * `python3 <path>/hdf5_dump.py -h`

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

There are a few integration tests available in the _integtest_ directory of the _dfmodules_ package.  To run them, we suggest adding the _dfmodules_ package to your software area, rebuilding your area, `cd sourcecode/dfmodules/integtest`, and cat the README file to view the suggestions listed within it.  (Those suggestions are along the lines of downloading an appropriate input data file and running a test with a command like `pytest -s four_process_quick_test.py --frame-file $PWD/frames.bin`.)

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

### Compile errors with `nwqueueadapters`

In some rare circumstances, you may get compile errors like this:

```
In file included from .../sourcecode/nwqueueadapters/include/nwqueueadapters/NetworkToQueue.hpp:19,
                 from .../sourcecode/nwqueueadapters/include/nwqueueadapters/AdapterMacros.hpp:14,
                 from .../sourcecode/dfmessages/plugins/TriggerDecisionTokenNQ.cpp:10:
.../sourcecode/nwqueueadapters/include/nwqueueadapters/NetworkObjectReceiver.hpp:14:10: fatal error: nwqueueadapters/networkobjectreceiver/Nljs.hpp: No such file or directory
```

If this occurs, simply re-run `dbt-build`, and the build should succeed on the second attempt. (If it does not, please report the problem on the #np04-daq-integration slack channel).

### Occasional command timeouts at the start of the day

Many people have noticed that the first attempt (or first few attempts) to run a MiniDAQ system with _nanorc_ on a given computer system, after being away for a while, can experience timeouts waiting for the commands to be delivered to the `daq_applications`.  This is still being investigated, and there are a couple of options:  simply try again, or increase the time that _nanorc_ waits for replies by using its `--timeout <value>` option.

### Persistent trouble delivering commands to processes on the NP04 DAQ cluster

This is likely because the HTTP proxy environmental variables have not been unset.  Please try

* `source ~np04daq/bin/web_proxy.sh -u` (which runs `unset HTTPS_PROXY; unset HTTP_PROXY; unset https_proxy; unset http_proxy`)

and remember to re-set these env vars when you next want to interact with systems on the wider web, e.g. GitHub.

<!--

### Description of metrics that might be useful for debugging
We introduced some metrics to understand the issue and the origin of obsolete fragments in the trigger receiver. They are:
 * `total_fragments` : Number of total fragments in the module buffers (books)
 * `trigger_decisions` : Number of trigger decisions in the module buffers that are awaiting for the corresponding triggers
 * `populated_trigger_iss` : Number of trigger ID with at least an associated fragment in the books
 * `old_fragments` : Number of fragments that are too old with respect to the current time. "Too old" is configurable. To be precise the current time is the TS of the latest trigger decision received by the module. 
 * `old_trigger_ids` : Number of Trigger IDs with a fragment that falls under the "old_fragments" category. 

How the 2 middle metrics are with respect to one another is useful to understand what is happening. 
* `trigger_decisions` = `populated_trigger_ids` : this is the normal operating condition. When the system is far from stressed, they usually are both 0. Still, it does not necessary means all is right. In this condition if `old_fragments` is not 0, it can mean that some fragments are missing and therefore a trigger record cannot be created. 
* `trigger_decisions` > `populated_trigger_ids` : when this condition persists, we might have some issue with the fragment generator: some requests are late to be processed by the fragment generator
* `trigger_decisions` < `populated_trigger_ids` : This is probably the most problematic situation. It means that either the fragment generator is producing fragments without a trigger decision, or that a trigger decision has been converted into a trigger record and written to disc, yet some fragments were left behind. 
-->
