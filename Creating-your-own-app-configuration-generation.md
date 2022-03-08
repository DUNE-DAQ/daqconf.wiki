# DAQ objects
All the DAQ processes are constituted from smallest to biggest by the following entities:
 - DAQModule,
 - Application,
 - System.

So each Application has one or several DAQModules, and each System has one or several Applications.

To generate the configuration for your DAQ processes, you need to generate the configuration for each of the constituents.

## DAQModule
To generate the configuration of a `DAQModule`, you should use the `DAQModule` python class defined in [appfwk](https://github.com/DUNE-DAQ/appfwk/blob/develop/python/appfwk/daqmodule.py) and use the following import statement:
```
from appfwk.daqmodule import DAQModule
```
### DAQModule constructor
The `DAQModule` uses the following constructor:
```
__init__(self, plugin, conf=None, extra_commands=None, connections=None, name="__module")
```
Where:
 - `plugin` is the string of the name of the C++ plugin.
 - `conf` is the configuration that has been filled from a `moo` configuration schema.
 - `extra_commmands` is a dictionary containing extra commands
 - `connections` is a dictionary of the connections to other DAQModule.

If you have written the C++ code, then the first 2 arguments should be relatively simple to figure out.

The `extra_commands` will be described later.

### DAQModule connections

For `connections`, let's have a look at an example (this particular code is in [trigger_gen.py](https://github.com/DUNE-DAQ/daqconf/blob/develop/python/daqconf/apps/trigger_gen.py#L93=L96)) :
```
DAQModule(
  name = 'heartbeatmaker',
  plugin = 'FakeTPCreatorHeartbeatMaker',
  conf = heartbeater.Conf(heartbeat_interval=5_000_000),
  connections = {'tpset_sink': Connection(f"zip_region0.input")}
)
```
The dictionary key is the name of the queue in the plugin C++ code, so for example `tpset_sink`, one can see that in [`FakeTPCreatorHeartbeatMaker.cxx`](https://github.com/DUNE-DAQ/trigger/blob/develop/plugins/FakeTPCreatorHeartbeatMaker.cpp#L34) has:
```
m_output_queue.reset(new sink_t(appfwk::queue_inst(iniobj, "tpset_sink")));
```
The value of the dictionary is a `Connection` object defined in [appfwk](https://github.com/DUNE-DAQ/appfwk/blob/develop/python/appfwk/conf_utils.py#L55) and available after the following import:
```
from appfwk.conf_utils import Connection
```
Connection parameters are as follow:
 - `to`: The name of the DAQModule to which this queue goes and the name of the queue, separated by a dot. In the above example, `zip_region0.input` means that there is a DAQModule of name `zip_region0` in the same Application, that is initiating a queue as such: `appfwk::queue_inst(ini, "input")`
 - `queue_kind`: this is the kind of queue, by default, it's `FollyMPMCQueue`, but it could be `FollySPSCQueue` or other (TODO which exactly?)
 - `queue_capacity`: how big the queue is, by default 1,000.
 - `queue_name`: the name of the queue
 - `toposort`: whether this queue is going to be used to generate a DiGraph of the application (we will see that later in more details).

## ModuleGraph
Once you have created all your DAQModules, you need to "compose" them to form an Application. To do that, you should initiate a ModuleGraph from them. The ModuleGraph is defined [here](https://github.com/DUNE-DAQ/appfwk/blob/develop/python/appfwk/app.py#L5) and available after the following import:

```
from appfwk.app import ModuleGraph
```

### ModuleGraph constructor
ModuleGraph uses the following constructor:
```
def __init__(self, modules:[DAQModule]=None, endpoints=None, fragment_producers=None)
```

Where:
 - `modules` is a list of the `DAQModule` have created
 - `endpoints` is a list of endpoints for the set of modules you have defined
 - `fragment_producers` is a list of fragment producers.

### Endpoints
They are defined in [appfwk](https://github.com/DUNE-DAQ/appfwk/blob/develop/python/appfwk/conf_utils.py#L61)
Endpoints are used to connect different Applications together.

The constructor
```
def __init__(self, external_name, internal_name, direction, topic=[]):
```
can be used to give an external name, visible to all the Applications to a particular Application's queue. For example [trigger_gen.py](https://github.com/DUNE-DAQ/daqconf/blob/develop/python/daqconf/apps/trigger_gen.py#L178):
```
module_graph.add_endpoint(f"tpsets_into_chain_ru0_link0", f"heartbeatmaker_ru0_link0.tpset_source", Direction.IN)
```
uses the function `ModuleGraph.add_endpoint` (which takes the same argument as the Endpoint's constructor) to define an external name `tpsets_into_chain_ru0_link0`, visible to all the application, and ties it to `heartbeatmaker_ru0_link0.tpset_source`, which is akin to the `Connection.to` member (the first part before the dot is the DAQModule name, and the second is the queue instance). This means that in the DAQModule list in the ModuleGraph, there has to be a module named "heartbeatmaker_ru0_link0", which initiates a queue of as such: `appfwk::queue_inst(ini, "tpset_source")` (in this example this code is [here](https://github.com/DUNE-DAQ/trigger/blob/develop/plugins/FakeTPCreatorHeartbeatMaker.cpp#L33)).

The direction is the [direction](https://github.com/DUNE-DAQ/appfwk/blob/develop/python/appfwk/conf_utils.py#L57) in which this connection goes. In the above example, the module_graph consumes tpsets, hence it's direction is `IN`. For a module that would create tpsets to be consumed by other Application, the directions would be `OUT`.

Sometimes, a `DAQModule` uses the `NetworkManager` for a connection and therefore doesn't initialise the queue itself. In which case, the Endpoint doesn't need to specify the queue and module to which it connects to and can pass `None` to the `internal_name`.

TODO PL: topics arguments? I think this has been deprecated.

### Fragment Producers
Some Applications have DAQModule that produce fragments, in which case they need to be registered in a special way in the ModuleGraph. For that one can use the function `ModuleGraph.add_fragment_producer`:
```
ModuleGraph.add_fragment_producer(self, system, region, element, requests_in, fragments_out)
```
 - `system` is a string that represents the system that generated the fragments (for example `DataSelection`, `TPC`, `NDLArTPC` or `PDS`),
 - `region` is the regions id,
 - `element` is the element id,
 - `requests_in` is the module and queue which are expecting data requests. Again, this is specified as such: `module_name.queue_name`,
 - `fragments_out` is the module and queue which will respond to data requests and output the fragments. This is specified in the same as the requests_in (`module_name.queue_name`).

## Application

