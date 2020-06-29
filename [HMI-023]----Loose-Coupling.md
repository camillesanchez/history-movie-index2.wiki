# Overall information about Loose Coupling:

Quotes from [Article explaining Loose Coupling](https://livebook.manning.com/book/code-like-a-pro/chapter-10/):

* Loose coupling is what allows you to **make changes in different areas of your code without worrying that you’ll break something elsewhere.** It allows you to **work on one feature while your coworker tackles another**. It’s also the **foundation for other desirable characteristics, like extensibility**. Without loose coupling, the job of maintaining your code can quickly grow out of hand.

* Loose Coupling VS Tight Coupling:
![differences between loose and tight coupling](https://github.com/camillesanchez/history-movie-index/blob/master/loose%20coupling.jpg)





### **You can effectively identify coupling by assessing the likelihood that any given change to a module will require a change to the code that uses it.**



# How does it impact the programming

## 1. Tight Coupling - pieces of code are interconnected:

* A class that stores another object as an attribute
* A class whose methods call functions from another module
* A function or method that does a lot of procedural work using methods from another object

Tight coupling isn’t inherently bad. Occasionally, it’s just trying to tell you something. Because display_book_info operates only on info from Book and does something book-related, the function and the class have high cohesion. It’s so **tightly coupled to Book that it makes sense for you to move it inside the Book class as a method**

    class Book:
     
        def __init__(self, title, subtitle, author):

             self.title = title

             self.subtitle = subtitle

             self.author = author

         def display_info(self):

             print(f'{self.title}: {self.subtitle} by {self.author}')

In general, tight coupling is problematic when it exists between two separate concerns. Some tight coupling is a sign of high cohesion that isn’t structured well.

## 2. **Loose Coupling** - pieces of code are interconnected:

"Loose coupling is the ability of **two pieces of code to interact to accomplish a task without either relying heavily on the details of the other**." 

"Loose Coupling is the **degree of independence of a function from other functions.** If we have a number of functions which all depend on each other to work, then we have not done a good enough job of generalizing their functionality." [link to the article](https://courses.p2pu.org/en/courses/1099/content/2343/)

GOAL: **Achieve Loose Coupling and Strong Cohesion:**
* Strong Cohesion: function with the least amount of lines 
* Loose Coupling: each line will directly relate to the purpose of the function.

    i.e. def addition(numbers): will only add numbers together. This function will not ask for user inputs, but get_number(question) will. This way there is no dependency between the two functions.

        def get_number(question):

            response = raw_input(question)

            num = 0

            try:

                num = float(response)

            except:

                num = 0

            return num

        def addition(numbers):

            total = 0

            for i in numbers:

                total = total + i

            return total

        num_numbers = get_number("How many values would you like to add? ")

        numbers = []

        for i in range(0, num_numbers):

            numbers.append(get_number("Please enter a number: "))

        answer = addition(numbers)

        print "The answer to the addition is: %d" % (answer)

# CONCLUSION: I will try to use Loose Coupling as much as I can.