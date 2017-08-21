[Linked List](https://en.wikipedia.org/wiki/Linked_list) are one of the most fundamental data structures used to associate linked or "chained" data in memory.
Ds-Lib provides the **DsLib.LinkedList** interface for Linked List
   
## Members
* [constructor](#new_LinkedList_new)
* [.length](#LinkedList+length)
* [.addItem(itemValue)](#LinkedList+addItem) ⇒ <code>void</code>
* [.addItemAtStart(itemValue)](#LinkedList+addItemAtStart) ⇒ <code>void</code>
* [.addItemAtIndex(index, data)](#LinkedList+addItemAtIndex) ⇒ <code>void</code>
* [.getLastItem()](#LinkedList+getLastItem) ⇒ <code>any</code>
* [.getFirstItem()](#LinkedList+getFirstItem) ⇒ <code>any</code>
* [.getItemAtIndex(index)](#LinkedList+getItemAtIndex) ⇒ <code>any</code>
* [.removeFirstItem()](#LinkedList+removeFirstItem) ⇒ <code>void</code>
* [.removeLastItem()](#LinkedList+removeLastItem) ⇒ <code>void</code>
* [.removeItemAtIndex(index)](#LinkedList+removeItemAtIndex) ⇒ <code>void</code>
* [.updateItem(index, value)](#LinkedList+updateItem) ⇒ <code>void</code>
* [.map(callback)](#LinkedList+map) ⇒ <code>void</code>
* [.toArray()](#LinkedList+toArray) ⇒ <code>Array.&lt;any&gt;</code>
    
<a name="new_LinkedList_new"></a>

### constructor
Creates an instance of LinkedList.
```
var linkedList = new DsLib.LinkedList()
```

<a name="LinkedList+length"></a>

### linkedList.length
The length of the linked list

**Kind**: instance property of [<code>LinkedList</code>](#LinkedList)  
**Read only**: true  
<a name="LinkedList+addItem"></a>
```
console.log(linkedList.length); // Outputs the current length of the linked list
```

### linkedList.addItem(itemValue) ⇒ <code>void</code>
Adds a new item in the tail of linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type | Description |
| --- | --- | --- |
| itemValue | <code>any</code> | Item to be added |
```
linkedList.addItem(1);
linkedList.addItem("John");
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, "John", 3]
```

<a name="LinkedList+addItemAtStart"></a>

### linkedList.addItemAtStart(itemValue) ⇒ <code>void</code>
Adds an item at the head of the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type | Description |
| --- | --- | --- |
| itemValue | <code>any</code> | Item to be added |
```
linkedList.addItem(1);
linkedList.addItem(2);

console.log(linkedList.toArray()); // [1, 2]

linkedList.addItemAtStart(0); // Adds 0 as the start element of linked list
linkedList.addItemAtStart(58); // Adds 58 as the new start element before 0

console.log(linkedList.toArray()); // [58, 0, 1, 2]
```

<a name="LinkedList+addItemAtIndex"></a>

### linkedList.addItemAtIndex(index, data) ⇒ <code>void</code>
Adds an item in the linked list at the given index

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index |
| data | <code>any</code> | Item to be added |
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, 2, 3]

linkedList.addItemAtIndex(1, 44); // Adds 44 at index 1
console.log(linkedList.toArray()); // [1, 44, 2, 3]
```

<a name="LinkedList+getLastItem"></a>

### linkedList.getLastItem() ⇒ <code>any</code>
Gets the last item of the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  
**Returns**: <code>any</code> - The last item  
<a name="LinkedList+getFirstItem"></a>
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.getLastItem()); // 3
```

### linkedList.getFirstItem() ⇒ <code>any</code>
Gets the first item of the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  
**Returns**: <code>any</code> - The first item  
<a name="LinkedList+getItemAtIndex"></a>
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.getFirstItem()); // 1
```

### linkedList.getItemAtIndex(index) ⇒ <code>any</code>
Gets an item from the linked list at the given index

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  
**Returns**: <code>any</code> - The item  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index |
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.getItemAtIndex(1)); // 2
```

<a name="LinkedList+removeFirstItem"></a>

### linkedList.removeFirstItem() ⇒ <code>void</code>
Removes the first item from the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList) 
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, 2, 3]

linkedList.removeFirstItem();
console.log(linkedList.toArray()); // [2, 3]
``` 

<a name="LinkedList+removeLastItem"></a>

### linkedList.removeLastItem() ⇒ <code>void</code>
Removes the last item from the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, 2, 3]

linkedList.removeLastItem();
console.log(linkedList.toArray()); // [1, 2]
``` 

<a name="LinkedList+removeItemAtIndex"></a>

### linkedList.removeItemAtIndex(index) ⇒ <code>void</code>
Removes an item at the given index of linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type |
| --- | --- |
| index | <code>number</code> | 
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, 2, 3]

linkedList.removeItemAtIndex(1); // Removes item at index 1 i.e 2
console.log(linkedList.toArray()); // [1, 3]
``` 

<a name="LinkedList+updateItem"></a>

### linkedList.updateItem(index, value) ⇒ <code>void</code>
Updates an item of the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | The index |
| value | <code>any</code> | New value |
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

console.log(linkedList.toArray()); // [1, 2, 3]

linkedList.updateItem(1, 77); // Updates item at index 1 to 77
console.log(linkedList.toArray()); // [1, 77, 3]
``` 


<a name="LinkedList+map"></a>

### linkedList.map(callback) ⇒ <code>void</code>
Map function for the linked list

**Kind**: instance method of [<code>LinkedList</code>](#LinkedList)  

| Param | Type |
| --- | --- |
| callback | <code>function</code> | 
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

// callback is called for each item in the list with index and value of the element
linkedList.map(function(index, val) {
	console.log(index, val);
});

// callback is called for each item in the list with value of the element
linkedList.map(function(val) {
	console.log(val);
});
```

<a name="LinkedList+toArray"></a>

### linkedList.toArray() ⇒ <code>Array.&lt;any&gt;</code>
Returns the linked list in the form of an array
```
linkedList.addItem(1);
linkedList.addItem(2);
linkedList.addItem(3);

// Returns all the elements of the linked list in the form of an array
console.log(linkedList.toArray()); // [1, 2, 3]
```
