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
| ``floors`` | list of BaseFloor-capable objects |
| ``elevator`` | list of BaseElevator-capable objects |
| ``elevation_of(id)`` | float, returns height of the associated `id` |

## Floor

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``elevation`` | float, in metres; elevation of bottom-most point of object |
| ``elevation_top`` | float, in metres; elevation of bottom-most point of object |
| ``carrying`` | list of BasePerson-capable objects |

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
| ``building`` | BaseBuilding-capable object which elevator is contained within |

* An elevator connects a non-empty list of at least two floors

## Person

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``location`` | string, references the id of the floor/elevator that the person is contained within |

## SOLE

The base module for SOLE provides three functions to help support:

* ``timestamp()`` - this returns a time/date string in an appropriate format. Presently "YYYY-mm-dd HH:MM:SS"
* ``log(message,severity=4)`` - this takes the action of logging information. At present this logs everything to console.
* ``new_id(class="UnspecifiedClass")`` - returns a unique ID for the specific object of type class

These modules can be overridden if desired. For example, to make SOLE use UUID's for the base object id's:

```
import uuid
def new_id(baseclass='UnspecifiedClass'):
    return uuid.uuid4()
```

Which then results in ids like "4d9c4052-c83e-4ee7-b7c4-4b0b86a6db77" as opposed to "BF-00001"
