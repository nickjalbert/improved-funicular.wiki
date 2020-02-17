Random seed: 42

```
$ python contrib/depth_limited_search.py

DFS with Depth Limit 20 and random seed 42

Depth: 1:
	Max Tile: 4
	Max Score: 4
	Total State Action Pairs: 3
	Depth Time: 0.0 sec
Depth: 2:
	Max Tile: 4
	Max Score: 4
	Total State Action Pairs: 13
	Depth Time: 0.0 sec
Depth: 3:
	Max Tile: 4
	Max Score: 8
	Total State Action Pairs: 46
	Depth Time: 0.0 sec
Depth: 4:
	Max Tile: 8
	Max Score: 16
	Total State Action Pairs: 142
	Depth Time: 0.0 sec
Depth: 5:
	Max Tile: 8
	Max Score: 20
	Total State Action Pairs: 375
	Depth Time: 0.1 sec
Depth: 6:
	Max Tile: 8
	Max Score: 20
	Total State Action Pairs: 834
	Depth Time: 0.4 sec
Depth: 7:
	Max Tile: 8
	Max Score: 24
	Total State Action Pairs: 1670
	Depth Time: 1.5 sec
Depth: 8:
	Max Tile: 8
	Max Score: 32
	Total State Action Pairs: 3265
	Depth Time: 6.3 sec
Depth: 9:
	Max Tile: 16
	Max Score: 52
	Total State Action Pairs: 6153
	Depth Time: 39.7 sec
Depth: 10:
	Max Tile: 16
	Max Score: 52
	Total State Action Pairs: 11614
	Depth Time: 421.1 sec
Depth: 11:
	Max Tile: 16
	Max Score: 56
	Total State Action Pairs: 21444
	Depth Time: 4983.8 sec
Depth: 12:
	Max Tile: 16
	Max Score: 64
	Total State Action Pairs: 38435
	Depth Time: 65397.4 sec
```


Similar results by Andy, generated with `contrib/max_score_calculator.py`, also using seed 42, but with pruning for performance speedup:

```
Depth: 1
Max max tile: 4
Max score: 4
total_state_action_pairs: 4

Depth: 2
Max max tile: 4
Max score: 4
total_state_action_pairs: 12

Depth: 3
Max max tile: 4
Max score: 8
total_state_action_pairs: 36

Depth: 4
Max max tile: 8
Max score: 16
total_state_action_pairs: 100

Depth: 5
Max max tile: 8
Max score: 20
total_state_action_pairs: 248

Depth: 6
Max max tile: 8
Max score: 20
total_state_action_pairs: 484

Depth: 7
Max max tile: 8
Max score: 24
total_state_action_pairs: 892

Depth: 8
Max max tile: 8
Max score: 32
total_state_action_pairs: 1704

Depth: 9
Max max tile: 16
Max score: 52
total_state_action_pairs: 3080

Depth: 10
Max max tile: 16
Max score: 52
total_state_action_pairs: 5880

Depth: 11
Max max tile: 16
Max score: 56
total_state_action_pairs: 10420

Depth: 12
Max max tile: 16
Max score: 64
total_state_action_pairs: 17988

Depth: 13
Max max tile: 16
Max score: 68
total_state_action_pairs: 30208

Depth: 14
Max max tile: 16
Max score: 68
total_state_action_pairs: 48352

Depth: 15
Max max tile: 16
Max score: 72
total_state_action_pairs: 76136

Depth: 16
Max max tile: 16
Max score: 80
total_state_action_pairs: 118472

Depth: 17
Max max tile: 16
Max score: 100
total_state_action_pairs: 183960

Depth: 18
Max max tile: 32
Max score: 132
total_state_action_pairs: 276396

Depth: 19
Max max tile: 32
Max score: 136
total_state_action_pairs: 412604

Depth: 20
Max max tile: 32
Max score: 144
total_state_action_pairs: 607604

runtime: 75.277 seconds
```