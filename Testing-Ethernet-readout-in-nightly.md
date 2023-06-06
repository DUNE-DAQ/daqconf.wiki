
These instructions have been tested (**6 Jun 2023**) on the NP04 cluster at CERN. They are provisory, but should allow a user to reproduce the tests carried out so far. The configuration with fake data uses TP generation, while the one with real ethernet readout has TPG disabled, for now.

# Setup development environment

```
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dat-create -n N23-06-04 N23-06-04
cd N23-06-04
cd sourcecode
git clone https://github.com/DUNE-DAQ/detchannelmaps -b thea/tpc_eth_chanmap
git clone https://github.com/DUNE-DAQ/fdreadoutlibs -b aabedabu/wibeth_tpg_integration
git clone https://github.com/DUNE-DAQ/readoutmodules -b develop
git clone https://github.com/DUNE-DAQ/readoutlibs -b develop
git clone https://github.com/DUNE-DAQ/dpdklibs -b develop
git clone https://github.com/DUNE-DAQ/hermermodules -b develop
cd ..
dbt-workarea-env
dbt-build

```
In order to test eth readout without real data, you need:
   * a binary raw data file (wibeth_output_ALL_ZEROS.bin),
   * a readout map (np04_APA4_DetReadoutMap.json),
   * a daqconf file to generate your configuration (np04_daq_fake.json),
   * a top configuration json file (top_eth_APA4_fake.json)

In order to test eth readout with real input form the WIBs you need:
   * a readout map (np04_APA4_DetReadoutMap.json),
   * a daqconf file to generate your configuration (np04_daq.json),
   * a configuration for controlling the WIBs data transmission (hermes_APA4).
   * a top configuration json file combining the DAQ and WIBs configuration (top_eth_APA4.json).

These ingredients can be found in the np04 cluster at /nfs/home/glehmann/eth_configurations.  