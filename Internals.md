A simulator is made up of four main classes:

* Building
* Floor
* Elevator
* Person

## Building

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, overall building height |
| ``floors`` | list of BaseFloor-capable objects |
| ``elevators`` | list of BaseElevator-capable objects |
| ``elevation_of(id)`` | float, returns height of the associated `id` |
| ``at_elevation(height)`` | string, returns id of the floor at associated height |
| ``ref_to(id)`` | object, gives an object reference for the given id |

## Floor

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``elevation`` | float, in metres; elevation of bottom-most point of object |
| ``elevation_top`` | float, in metres; elevation of top-most point of object |
| ``carrying`` | list of BasePerson-capable objects |
| ``building`` | reference to BaseBuilding-capable object |

## Elevator

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``elevation`` | float, in metres; elevation of bottom-most point of object |
| ``velocity`` | float, in metres/second; positive speed means moving up, negative means moving down, 0 at rest |
| ``maximum_up_speed`` | unsigned float, in metres/second; indicates maximum absolute speed upwards |
| ``maximum_down_speed`` | unsigned float, in metres/second; indicates maximum absolute speed downwards |
| ``destination_floor`` | string, references a floor ``id`` |
| ``carrying`` | list of BasePerson-capable objects |
| ``floor_requests`` | list of strings, referencing floor ``id`` to travel to in sequence |
| ``building`` | BaseBuilding-capable object which elevator is contained within |

* An elevator connects a non-empty list of at least two floors

## Person

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``location`` | object, references the BaseFloor/BaseElevator-capable object that the person is contained within |
| ``building`` | BaseBuilding-capable object which person is contained within |
| ``destination`` | a reference to the BaseFloor destination for the person |

## SOLE

The base module for SOLE provides three functions to help support:

* ``timestamp()`` - this returns a time/date string in an appropriate format. Presently "YYYY-mm-dd HH:MM:SS"
* ``log(message,severity=SOLE.LOG_NOTICE)`` - this takes the action of logging information. At present this logs everything to console.
* ``new_id(class="UnspecifiedClass")`` - returns a unique ID for the specific object of type class

These functions can be overridden if desired. For example, to make SOLE use UUID's for the base object id's:

```
import uuid
def new_id(baseclass='UnspecifiedClass'):
    return uuid.uuid4()
```

Which then results in ids like "4d9c4052-c83e-4ee7-b7c4-4b0b86a6db77" as opposed to "BF-00001"

SOLE also provides a number of variables and constants to support simulator operations:

| Attribute | Description |
| --------- | ----------- |
| ``current_tick`` | positive integer, indicating what unit of time we are currently on |
| ``tick_ratio_to_real_time`` | positive float, indicating ratio of tick to real world seconds |
| ``LOG_DEBUG`` | constant integer, used for indicating log severity |
| ``LOG_INFO`` | constant integer, used for indicating log severity |
| ``LOG_NOTICE`` | constant integer, used for indicating log severity |
| ``LOG_WARNING`` | constant integer, used for indicating log severity |
| ``LOG_ERR`` | constant integer, used for indicating log severity |
| ``LOG_CRIT`` | constant integer, used for indicating log severity |
| ``LOG_ALERT`` | constant integer, used for indicating log severity |
| ``LOG_EMERG`` | constant integer, used for indicating log severity |
| ``verbosity`` | integer, the current level of log output which is an OR'd combination of the log levels |


***

## Object states

### Elevator State List
| State | Description |
| --------- | ----------- |
| Waiting | Elevator is idle |
| Loading | People are getting on elevator |
| Moving | Elevator is on its way to a destination floor |
| Unloading | People are getting off elevator |

### Person State List
| State | Description |
| --------- | ----------- |
| Idle | Person is not interacting with elevators |
| Requesting | Person is requesting an elevator |
| Entering | Person is entering an elevator |
| Aboard | Person is aboard an elevator |
| Leaving | Person is unloading from an elevator |

