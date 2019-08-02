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

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``elevation_bottom`` | float, in metres; elevation of bottom-most point of object |
| ``elevation_top`` | float, in metres; elevation of bottom-most point of object |
| ``velocity`` | float, in metres/second; positive speed means moving up, negative means moving down, 0 at rest |
| ``maximum_up_speed`` | unsigned float, in metres/second; indicates maximum absolute speed upwards |
| ``maximum_down_speed`` | unsigned float, in metres/second; indicates maximum absolute speed downwards |
| ``destination_floor`` | string, references a floor ``id`` |

* An elevator contains People
* An elevator connects a non-empty list of at least two floors

## Person

| Attribute | Description |
| --------- | ----------- |
| ``id`` | string, system generated and guaranteed unique |
| ``label`` | string, friendly description of object |
| ``height`` | float, in metres; overall height of object |
| ``location`` | string, references the id of the floor/elevator that the person is contained within |