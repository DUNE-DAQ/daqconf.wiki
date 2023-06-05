
These instructions have been tested on the NP04 cluster at CERN. While the emulation mode should work anywhere, testing real ethernet reception needs information about the receiving node that are not generally valid.

# Setup development environment

```
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dat-create -n N23-06-04 N23-06-04
cd N23-06-04
cd sourcecode
git clone https://github.com/DUNE-DAQ/detchannelmaps -b thea/tpc_eth_chanmap
git clone https://github.com/DUNE-DAQ/fdreadoutlibs -b glm/for_adam
git clone https://github.com/DUNE-DAQ/readoutmodules -b develop
git clone https://github.com/DUNE-DAQ/readoutlibs -b develop
git clone https://github.com/DUNE-DAQ/dpdklibs -b develop
cd ..
dbt-workarea-env
dbt-build

```
In order to test eth data without real data, you need:
   * a binary raw data file,
   * a readout map,
   * a daqconf file to generate your configuration.

In 