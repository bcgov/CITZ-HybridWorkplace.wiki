## Background
React components can be written in two different forms:
* Functional Components
  * Implemented by defining a function which returns a single React element
* Class Components
  * Implemented by defining a class which extends the "Component" React element

## Class Components Pros and Cons
### Pros
* State is stored as a single object for the component, which allows for easier readability
* Conforms to Object Oriented Programming practices
* Easy to understand lifecycle functions such as componentDidMount()

### Cons
* Verbose syntax
  * return statement must be within the objects render function
  * Must use "this" keyword when referring to component values
* Will be deprecated in the near future

## Functional Components Pros and Cons
### Pros
* Concise syntax
* Hooks allow for easy use of otherwise complex functionality

### Cons
N/A

## Comparison
Both functional and class components offer the same functionality and performance. The difference comes when deciding the ease of development.

## Conclusion
For this project we have decided to go with functional components. They provide a simple and concise syntax which will be tremendously beneficial. The deprecation of class components is another major reason to step away from them. Thankfully, in the event of refactoring components from class to functional, conversion is relatively easy.
