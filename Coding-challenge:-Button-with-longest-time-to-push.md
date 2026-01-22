## [Description](https://leetcode.com/problems/button-with-longest-push-time/)

You are given a 2D array events which represents a sequence of events where a child pushes a series of buttons on a keyboard.

Each events[i] = [indexi, timei] indicates that the button at index indexi was pressed at time timei.

The array is sorted in increasing order of time.
The time taken to press a button is the difference in time between consecutive button presses. The time for the first button is simply the time at which it was pressed.

Return the index of the button that took the longest time to push. If multiple buttons have the same longest time, return the button with the smallest index.

 
```
Example 1:

Input: events = [[1,2],[2,5],[3,9],[1,15]]

Output: 1

Explanation:

    Button with index 1 is pressed at time 2.
    Button with index 2 is pressed at time 5, so it took 5 - 2 = 3 units of time.
    Button with index 3 is pressed at time 9, so it took 9 - 5 = 4 units of time.
    Button with index 1 is pressed again at time 15, so it took 15 - 9 = 6 units of time.
```

```
Example 2:

Input: events = [[10,5],[1,7]]

Output: 10

Explanation:

    Button with index 10 is pressed at time 5.
    Button with index 1 is pressed at time 7, so it took 7 - 5 = 2 units of time.
```


Constraints:

    1 <= events.length <= 1000
    events[i] == [indexi, timei]
    1 <= indexi, timei <= 105
    The input is generated such that events is sorted in increasing order of timei.


## test cases

```
[[12,2],[8,3],[18,5],[4,6],[3,7],[1,9],[2,17],[18,20]]
[[1,2],[2,5],[3,9],[1,15]]
[[10,5],[1,7]]
[[9,4],[19,5],[2,8],[3,11],[2,15]]
[[1,4],[18,5],[15,7],[12,9],[1,11],[18,13],[16,17]]
[[13,11],[14,12],[8,16],[13,18],[20,19],[11,20]]
```

## rough code that passes
```go
func buttonWithLongestTime(events [][]int) (longestPushIdx int) {
    longestPushTime := 0

    // Each events[i] = [indexi, timei] indicates that the button at index indexi was pressed at time timei.
    // sorted by time asc
    for idx, ev := range events {
        if idx == 0 {
            longestPushTime = ev[1]
            longestPushIdx = ev[0]

            continue
        }
        
        // ev[1] time will be higher than ev[idx-1] because we're sorted asc
        pushTime := ev[1] - events[idx-1][1]

        if pushTime > longestPushTime {
            longestPushIdx = ev[0]
            longestPushTime = pushTime
        } else if pushTime == longestPushTime && ev[0] < longestPushIdx  {
            // If multiple buttons have the same longest time, return the button with the smallest index.
            longestPushIdx = ev[0]
            longestPushTime = pushTime
        }

    }

    // Return the index of the button that took the longest time to push
    return longestPushIdx   
}
```

## comments

Great example of a simple problem that requires a clean model.

Modelling *anything* as a crude []int tuple is _bad_ and this problem will punish you for it.
Description is OK, but event[1] is the time the button was released, not pressed.

- it's easy make mistakes since everything's an int. 
- It's necessary to track the longest time difference seen, and this value is easily confused with the event time, specially because for the first element they are the same.
- Not obvious: need to track two values, longest press button index and longest time difference.
- Tracking an event is a mistake, but you're tempted to do it because it fits the input model.
- Handling the first element is a special case that requires attention.
- The sort order makes the comparison of elements happen in reverse, which is unorthodox.

Key insights to solve

- Use types to fix int everywhere
- Track the longest time difference and track the button index. Careful to not assign event time to the tracking var.
- Because of the sort order, the tracking vars are initialized to the first element's values. This handles the case where input has length = 1 and sets up success by not skipping the first element.

## polished code that passes

```go
type (
	KeyupEventIndex int
	KeyupEventTime  int
)

type KeyupEvent = struct {
	Index KeyupEventIndex
	Time  KeyupEventTime
}

func keyupEventfromSlice(in []int) KeyupEvent {
	return KeyupEvent{
		Index: KeyupEventIndex(in[0]),
		Time:  KeyupEventTime(in[1]),
	}
}

func buttonWithLongestTime(events [][]int) int {
	longestPushIndex := KeyupEventIndex(-1)
	longestPushTime := KeyupEventTime(-1)

	// Each events[i] = [indexi, timei] indicates that the button at index indexi was pressed at time timei.
	// sorted by time asc
	for idx, rawEvent := range events {
		ev := keyupEventfromSlice(rawEvent)

		if idx == 0 {
			longestPushIndex = ev.Index
			longestPushTime = ev.Time

			continue
		}

		prevEv := keyupEventfromSlice(events[idx-1])
		// ev time will be higher than prevEv because we're sorted asc
		elapsedTime := ev.Time - prevEv.Time

		if elapsedTime > longestPushTime {
			longestPushIndex = ev.Index
			longestPushTime = elapsedTime
			// If multiple buttons have the same longest time, return the button with the smallest index.
		} else if elapsedTime == longestPushTime && ev.Index < longestPushIndex {
			longestPushIndex = ev.Index
			longestPushTime = elapsedTime
		}
	}

	// Return the index of the button that took the longest time to push
	return int(longestPushIndex)
}
```

