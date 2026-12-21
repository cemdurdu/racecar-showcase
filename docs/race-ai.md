# Race AI

A short description of how the AI cars race, with a few excerpts. The excerpts come from the private source; comments are shortened. They are marked "excerpt".

## Five states

Each AI car is in exactly one of five states at any moment:

| State | Meaning |
|---|---|
| FREE (shown as "racing") | No car close ahead; drive the line at the planned speed. |
| FOLLOW | A car is ahead in the same lane; keep a safe gap and use its slipstream. |
| ATTACK | Close enough behind a slower car; move to another lane and pass, using boost. |
| DEFEND | A car is attacking from behind; hold the line without squeezing it off the road. |
| SIDE BY SIDE | Overlapped with another car; keep the minimum gap, the car on the inside gets the room. |

On top of the five states there are overlays: a start lane at the grid, a blue-flag yield for lapped cars, and a cool-down after the finish. Safety limits (distance to the car ahead, road edge) run on every tick in every state.

Excerpt (state definition and staged build-up):

```gdscript
enum State { FREE, FOLLOW, ATTACK, DEFEND, SIDE }
const STATE_NAMES := ["RACING", "FOLLOW", "ATTACK", "DEFEND", "SIDE BY SIDE"]

# Behaviours were switched on in stages, each stage adding to the previous one.
const STAGE_TABLE := {
	"A": {"attack": false, "defend": false, "dive": false, "start_lane": true, "sbs": false, "fight_turbo": false},
	"B": {"attack": true,  "defend": false, "dive": false, "start_lane": true, "sbs": true,  "fight_turbo": true},
	"C": {"attack": true,  "defend": true,  "dive": false, "start_lane": true, "sbs": true,  "fight_turbo": true},
	"D": {"attack": true,  "defend": true,  "dive": true,  "start_lane": true, "sbs": true,  "fight_turbo": true},
}
```

## Lanes and racing lines

A car drives one of three lanes: the main racing line, a left line, or a right line. Every lane is stored relative to the main line: per vertex of the main path, a sideways offset and a speed ratio against the main speed plan. If the main line is improved later, the side lanes follow it automatically, and speed plans can be replaced without redoing the lanes (ratios, not absolute speeds).

Braking zones are found from the speed plan. Lane changes are only allowed on straights, never inside a braking zone.

Excerpt (lane data layout):

```gdscript
const MAIN := 0
const LEFT := 1
const RIGHT := 2

var off: Array[PackedFloat32Array]    # per lane: sideways offset (px) per main-path vertex
var ratio: Array[PackedFloat32Array]  # per lane: speed ratio against the main plan
var zones: Array[Dictionary]          # braking zones {brake_i, apex_i, exit_i, inside, outside}
var room_left := PackedFloat32Array() # usable room to the road edge, left of the main line
var room_right := PackedFloat32Array()
```

Excerpt (a lane change may start only when it is safe):

```gdscript
# A change of `dist` px may start: on a straight, with enough runway to blend
# and hold it, and with the car calm.
func _change_ok(s: float, v: float, dist: float, margin := 1.0, rate := 1.0, steer_ok := STEER_OK) -> bool:
	if _zone_at(s) != -1: return false
	var t_blend := dist / (LANE_SLOPE * rate * maxf(v, LANE_SPEED_MIN))
	if lanes.runway(s) < v * (t_blend + T_COMMIT) * margin: return false
	return absf(last_steer) < steer_ok and absf(car.slip_angle) < SLIP_OK
```

Distances and times in the AI are written as ratios of the car's own size and speed where possible, not as fixed pixel limits.

## How it is measured

- **Human reference**: the AI's time-trial lap on each circuit is compared with the owner's own best laps. The target is a lap at least as fast as the human one.
- **Headless simulation**: full races (20 cars, dry and wet, several seeds) run without a window. The gate looks at passes, track-limit events (all four wheels off), penalties, contacts and retirements. A change is kept only if these do not get worse.
- **Scenario tests**: situations from real play (an attacker braking on a straight, a defender squeezing, a start-line pile-up) are written as small reproducible tests so they cannot come back unnoticed.
- **Setup checks**: every measurement first asserts that all cars move and that the setup is what it claims to be, so a broken setup cannot produce convincing numbers.
