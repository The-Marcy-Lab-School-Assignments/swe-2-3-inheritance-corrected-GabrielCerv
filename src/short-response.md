# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1
Inheritance is allowing objects to recieve information (methods/properties)from Parent class; allows sub classes to inherit from Parent class. Developers benefit from using Inheritance because it mimimizes the amount of code they have to write and provides more concise easy to read code, especially when working with other team members. 
---

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2
When rex.eat() is invoked, javascript climbs up the prototype chain to search for the parent of rex which is an instance of Puppy, Puppy inherits from dog, which inherits from Animal, which ends up being Animal.prototype. Javascript searches for when eat is invoked, and the reason for this is because of each class inheriting from the next. 
--- 

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name, salary);
    this.department = department;
    
  }
  getDetails() {
    return `${super.getDetails()} ${this.department}`

    // YOUR CODE HERE - should include both the Employee details 
    // AND the department info
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3
Super is used in each method because you need to refer to the parent class that stores both methods and properties. If you dont invoke super it would cause a reference error because "this" needs to be derived from the parent constructor before calling upon "this".