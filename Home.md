## TODO before 1.0

##### General
* IE9 support

##### List
* UTs for all functions
* UT: Props that depend on 'length' should trigger own change events when length changes

##### Record
* How to destroy Records? Will they be garbage collected in their current state?

##### Event emitter
* UTs for emitArgsAsArray()

##### Event listener
* UTs for listenTo(anArray, ...)

##### View
* Delegated events 'mouseenter' and 'mouseleave' does not work
* FTs

##### Patch DOM
* Option: idAttributes: [], a list of node attributes used to differentiate a list of otherwise indistinguishable nodes
* FTs

##### Extend
* Add UTs that mirrors the JSDoc examples


## Roadmap

##### Record
* Cache calculated property values
* Use constructors (Number, String, ...) instead of string identifiers for type declarations (maybe)

##### Patch DOM
* SVG support