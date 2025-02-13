Intro 

# Amethyst Programming Language

**Amethyst** is a modern, lightweight, and object-oriented programming language designed for simplicity, flexibility, and performance. It combines the ease of use of high-level languages like Python with the control and efficiency of low-level languages like C. Amethyst is currently in the **planning and early development stages**, and this repository is the home of its design and implementation.

---

## **Key Features**

### **1. Syntax**
- **Comments**: Single-line (`//`) and multi-line (`/* ... */`).
- **Indentation**: Statements are terminated by a newline character.
- **Statements and Expressions**: Supports both typed and untyped variables, with optional type enforcement.

### **2. Primitive Types**
- `byte`, `bool`, `int`, `float`, `long`, `char`, and `null`.
- Example:
  
  ```amethyst
  var t = int(22)  // Type enforcement
  t = 6            // Valid
  t = 2.4          // Error: Type mismatch
  ```

### **3. Control Flow**
- **Loops**: `for`, `foreach`, and `loop` (infinite loop).
- **Conditionals**: `if` (with potential future support for `switch` or `match`).
  
  Example:
  
  ```amethyst
  for(i = 0 i < 10 i++) {
      print(i)
  }
foreach(item in array)
{
     print(item)
}  


loop{
     // to exit return , break or throw Error() 
  }
   
  ```

### **4. Functions**
- **Declaration**: Functions can have optional return types and parameters.
- **Overloading**: Supported, but functions with the same number of arguments cannot have one with `ANY` type and another with specific types.
- **Lambdas**: Anonymous functions with concise syntax.
  
  Example:
  
  ```amethyst
  
  function Hello() {
      print("Hello, World!!!")
    // return null by default 
  }
Hello() // to call the function 
  
// function with a return type
function int Number() 
{
     return 4
}
//function with a public identifier 
//required to make the method visible inside a class
pub function print(){

} 

//function with parameters
function Test(a,b) // no type enforcement 
{
   print("{a} : {b}")  
}
function int Sum(int a , int b) // type enforcement
{
return a+b
}
//Anonymous functions

let t = (){
  // without any type enforcement 
}

let z = int (){
return 2*4  // if this value is not valid will throw an error 
}

  ```

### **5. Objects and Classes**
- **Encapsulation**: `pub` (public) and `pri` (private) keywords for properties and methods.
- **Inheritance**: Supports single and multiple inheritance.
  
  Example:
  
  ```amethyst
  class Vehicle ,Inheritance...{
      pub color = Color.rgb(0, 0, 0)
      pri model_number = 384972348
  
      pub function print_model_number() {
          print(model_number)
      }
  }
  ```

### **6. Arrays**
- Arrays are zero-indexed and support type enforcement if all elements are of the same type.
  
  Example:
  
  ```amethyst
  var numbers = int[2, 3, 4, 5]  // Typed array
  var data = [233, "some value", 255]  // Mixed-type array
  ```

### **7. Memory Management**
- **Manual Deallocation**: Currently, memory must be manually deallocated using `free()`.
- Future plans include automatic garbage collection.

### **8. Modules and Packages**
- **Imports**: Supports importing files and directories.
  
  Example:
  
  ```amethyst
  import calculator from projects
  include "../../F.ame"
  ```

### **9. Concurrency**
- **Threads**: Basic threading support with `thread()` and `Task.run()`.
  
  Example:
  
  ```amethyst
  const long_operation = thread({
      // Long-running task
  })
  long_operation.start()
  ```

### **10. Standard Libraries**
- **Collections**: Arrays (with future support for `List`, `Map`, `Queue`, etc.).
- **I/O**: File, directory, and network operations.
- **Serialization**: JSON, XML, TOML, and HTML support.
- **Utilities**: Math, random, string manipulation, and date/time.

---

## **Development Status**
Amethyst is currently in the design and planning phase. The following milestones are planned:

- **Phase 1**: Finalize language syntax and semantics.
- **Phase 2**: Implement the compiler (source code → Intermediate Language).
- **Phase 3**: Build the Virtual Machine (VM) to interpret the IL.
- **Phase 4**: Add standard libraries and tools.
- **Phase 5**: Optimize and expand (e.g., garbage collection, JIT compilation).

---

## **Getting Involved**
Amethyst is an open-source project, and contributions are welcome! Whether you're interested in language design, compiler development, or virtual machines, there's a place for you here. Here’s how you can help:

- **Share Feedback**: Open an issue to discuss ideas, suggestions, or questions.
- **Contribute Code**: Once the implementation begins, contributions to the compiler, VM, or standard libraries will be greatly appreciated.
- **Spread the Word**: Star this repository and share it with others who might be interested.

---

## **Roadmap**
- **Phase 1**: Finalize language design and specification.
- **Phase 2**: Implement the compiler and IL.
- **Phase 3**: Build the VM and basic standard libraries.
- **Phase 4**: Add garbage collection and optimize performance.
- **Phase 5**: Explore JIT compilation and advanced features.

---

## **License**
Amethyst is open-source and licensed under the **GNU General Public License v3.0**. Feel free to use, modify, and distribute the code under the terms of this license.

For more details, see the [LICENSE](LICENSE) file.

---

Thank you for visiting the Amethyst repository! If you're excited about the future of this language, don't forget to star this repo and stay tuned for updates. Let's build something amazing together! 🚀
