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

* A building contains Elevators and Floors.

## Floor

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``elevation_bottom`` | float, in metres; elevation of bottom-most point of object |
| ``elevation_top`` | float, in metres; elevation of bottom-most point of object |

* A floor contains People

## Elevator

* An elevator has an elevation
* An elevator contains People
* An elevator has a destination floor
* An elevator has a velocity
* An elevator connects a non-empty list of at least two floors

## Person

* A person ...