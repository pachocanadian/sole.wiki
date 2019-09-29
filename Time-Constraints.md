# Definition of timescales for simulation

## Elevator timescales assuming real world physics
Will need algorithm to calculate based on 2D motion and figure out when to accelerate and decelerate based on distance and velocity.

| Descriptive name | Variable name | Constant |
|------------------|---------------|--------- |
| Acceleration | acceleration | 1 m/s^2 |
| Average velocity | average_velocity | 2 m/s |
| Average elevator travel time between floors | time_move_to_floor | 1.25 s |
| Door open time | time_door_open | 2 s |
| Door close time | time_door_close | 2 s |
| Wait time with doors open | door_wait_time | 5 s |
| Doors closed, wait time before move | time_elevator_idle | 1 s |
| Time to enter | time_enter_elevator | 3 s |

## Elevator timescales assuming instant acceleration

| Descriptive name | Variable name | Constant |
|------------------|---------------|--------- |
| Acceleration | acceleration | 1 m/s^2 |
| Movement velocity | average_velocity | 2 m/s |
| Elevator travel time between floors | time_move_to_floor | 1.25 s |
| Door open time | time_door_open | 2 s |
| Door close time | time_door_close | 2 s |
| Wait time with doors open | door_wait_time | 5 s |
| Doors closed, wait time before move | time_elevator_idle | 1 s |
| Time to enter | time_enter_elevator | 3 s |
