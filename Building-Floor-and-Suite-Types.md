# Floor Metrics
* Residential and Commercial suite/room types are confined to a single floor type. E.g. Commercial floors do not contain residential suites.


# Floor Types
## Residential Floors
* Floors can contain one or more residential suites.
* Floor capacity defined by dimensions: randomly generated within reasonable bounds (10x10 m up to 100x100 m).
* Suites fit until leftover space insufficient to fit suite. Leftover space assumed to be hallway/utility space.
* People can be created in Residential floors to simulate them already living there. People can enter the building to reach this floor type. People can leave this floor type.

## Commercial Floors
* Floors can contain one or more office/IT/business spaces.
* Floor capacity defined by dimensions: randomly generated within reasonable bounds (100 m^2 up to 10,000 m^2).
* Suites fit until leftover space insufficient to fit suite. Leftover space assumed to be hallway/utility space.
* People CANNOT be created on a commercial floor during the day or mid simulation. People must enter the building or be created in a Residential floor and move to a commercial floor at the start of simulations/days.


# Suite Types
## Residential suites
3. Studio apartment: 50 m^2
* Housing for 1 person.

2. One bedroom apartment: 80 m^2
* Housing for 1-2 people.

3. Two bedroom apartment: 120 m^2
* Housing for 1-4 people.


## Commercial Room Types
1. Small office space: 200 m^2
2. Large office space: 400 m^2
3. Huge office space: 600 m^2
4. Server room: 200 m^2
5. Small business: 300 m^2
6. Large business: 600 m^2