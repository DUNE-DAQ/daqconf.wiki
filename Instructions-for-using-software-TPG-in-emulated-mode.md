28-Apr-2023 - Work in progress (AAA)

The following is a set of instructions for creating a software area with software tpg (SWTPG) enabled and running in emulated mode. 

# Instructions

Steps for creating a software area as described in [here](https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-a-v4.0.0-software-area):
```sh
cd <directory_above_where_you_want_the_new_software_area>
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt dunedaq-v4.0.0
dbt-create dunedaq-v4.0.0 <work_dir>
cd <work_dir>
```

