A [util] function that provides a [first-in-first-out](https://en.wikipedia.org/wiki/Queue_(abstract_data_type)) data structure.

| Table of Contents |
| --- |
[util.Queue()](#utilqueue)
[Queue:Push()](#queuepush)
[Queue:Pop()](#queuepop)
[Queue:Count()](#queuecount)
[Queue:Empty()](#queueempty)

## util.Queue()
```c
[SHARED]
Queue = util.Queue()
```
### Description
Returns a new Queue object.

## Queue:Push()
```c
[SHARED]
Queue:Push(any item)
```
### Description
Pushes an item onto the back of the queue.

### Arguments
1. **item**<br>The item to push onto the queue.

## Queue:Pop()
```c
[SHARED]
any = Queue:Pop()
```
### Description
Removes the next item in line and returns it.

## Queue:Count()
```c
[SHARED]
number = Queue:Count()
```
### Description
Returns the number of items currently in the queue.

## Queue:Empty()
```c
[SHARED]
Queue:Empty()
```
### Description
Removes all of the items from the queue.

<!-- Types -->
[util]: https://wiki.facepunch.com/gmod/util
[bool]: https://wiki.facepunch.com/gmod/boolean
[number]: https://wiki.facepunch.com/gmod/number
[string]: https://wiki.facepunch.com/gmod/string
[table]: https://wiki.facepunch.com/gmod/table
[function]:https://wiki.facepunch.com/gmod/function
[Entity]: https://wiki.facepunch.com/gmod/entity
[IMesh]: https://github.com/TankNut/glua-extensions/wiki/IMesh
[Color]: https://wiki.facepunch.com/gmod/Color
[Vector]: https://wiki.facepunch.com/gmod/Vector
[Angle]: https://wiki.facepunch.com/gmod/Angle