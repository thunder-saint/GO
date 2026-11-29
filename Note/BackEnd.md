# Basic
- global -> init -> main -> function
- go mod init "name"
---

# Function
- IIFE = Immediately Invoked Function Expression
- Higher Order Function can have function as parameter, return function
- Higher Order Function is also called First Class Function
- Function that is passed to Higher Order Function as parameter is called Callback Function
- A closure is a function that captures and retains access to variables from its surrounding scope, even after that scope has finished executing
- Escape Analysis: When an inner function references an outer variable, the Go compiler performs escape analysis to move that variable from the stack to the heap
- Receiver Function:
  - type user struct {
   -	name string
   -	roll int
  - }
  - func (me user) printDetails(a int) {
    - fmt.Println(me.name)
    - fmt.Println(a)
  - }
  - func main() {
	 - u := user{
	  	- name: "xyz",
		- roll: 05,
     - }
  - u.printDetails(20)
  - }
---

# Internal Memory
- Code Segment: holds all functions and constants
- Data Segment: holds global info
- Stack:
  - functions are called here
  - portion that is allocated for a function in here is called Stack Frame
---
# Important Stuffs
- Slice : has 3 things -> ptr, len, cap
