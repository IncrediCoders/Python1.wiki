![GitHubAvatarPoint](https://user-images.githubusercontent.com/127263132/229932346-0fc0f8a0-e21d-4377-b9f7-efa0a4f6311c.png)

_**Grafika Turtle** added this page on March 14, 2025_

<br/>

Here is a bonus article that will tell you more about Object‐Oriented Programming!

In addition to this bonus article, you can find other bonus articles that teach you the topics I covered in Level 1: [Syntax](https://github.com/IncrediCoders/Python1/wiki/Level-1:-Syntax), [Troubleshooting & Error Handling](https://github.com/IncrediCoders/Python1/wiki/Leve-1:-Troubleshooting-&-Error-Handling) and [Comments](https://github.com/IncrediCoders/Python1/wiki/Level-1:-Comments).

# Learn About Object‐Oriented Programming

When coding gets a little more advanced, programmers use Object-Oriented Programming. That’s just an easy way of saying you organize your code around objects—which are like little bundles of data and actions.

For example, at IncrediCoders Academy, each student has their own backpack, schedule, and favorite subject. Each student is an object with their own information and things they can do. In object‐oriented programming, we use objects in a similar way to build programs that are easier to manage and reuse.

### Why Object-Oriented Programming Matters

As your code gets bigger, it’s helpful to group related things together. Object-oriented programming lets you create classes for things. This makes it easier to keep your code organized and reuse code without rewriting everything. It's like printing a student information sheet, you don’t write everything about each student from scratch, you just fill out the student template.

### Python Example

Let’s say we want to describe a student named Paul Python who goes to school. In Object-Oriented Programming, we can use a class (a kind of blueprint) to tell the computer what a student is and what they can do.

For example:
```python
class Student:
    def go_to_school(self):
        print("Paul Python goes to IncrediCoders Academy.")

paul = Student()
paul.go_to_school()
```
What’s happening here:
* `class Student:` means we’re making a class for a student.
* Inside the class, we created a function called `go_to_school()` that tells what the student does.
* `paul = Student()` means we made a student object named Paul.
* `paul.go_to_school()` tells Paul to go to school!

### Comparing Programming Languages

Different programming languages let you do the same things, but the way you write the code (syntax) can look a little different. 

Let’s compare how Python, Java, and C# all use Object-Oriented Programming to describe a simple situation.

**Scenario:**
Paul Python is a student. We want to tell the computer:
“Paul Python is a student, and he goes to IncrediCoders Academy.”

Let’s see how this looks in three languages:

**Python**
```python
class Student:
    def go_to_school(self):
        print("Paul Python goes to IncrediCoders Academy.")

paul = Student()
paul.go_to_school()
```
**Java**

```java
public class Student {
    public void goToSchool() {
        System.out.println("Paul Python goes to IncrediCoders Academy.");
    }

    public static void main(String[] args) {
        Student paul = new Student();
        paul.goToSchool();
    }
}
```

**C#**

```c#
using System;

class Student
{
    public void GoToSchool()
    {
        Console.WriteLine("Paul Python goes to IncrediCoders Academy.");
    }

    static void Main()
    {
        Student paul = new Student();
        paul.GoToSchool();
    }
}
```

### What's the difference?

* Even though all three languages do the same thing, they each have their own style for how the code is written.

* Python is the simplest and easiest to read. It doesn’t use semicolons or curly braces, just indentation to show what belongs inside the class or function. It also uses the `plain print()` command to show messages.

* Java and C# are a bit more strict. They both use semicolons `;` at the end of each line and curly braces `{}` to group the code.

So while the logic is the same: **"Paul Python is a student who goes to school."** The way we write it changes depending on the programming language.

Just like saying the same sentence in English, Italian, or French, the meaning stays the same, but the way it’s written is a little different.

### Learn More
TBD

# Next Steps

Next, if you need help completing the Turtle Map project in the book, you can find help at [Level 1: Help](https://github.com/CodaKids/Python1/wiki/Level-1:-Help). 

After you complete Level 1 in the book, you can also take on the two extra challenges to add to your Turtle Map program and learn more! When you're done, you can move on to Level 2, the Class Introductions program!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-1:-Challenge-1):** On this page, I show you how to map a different route to our school, the IncrediCoders Academy. This time, we're going to cross the bridge, over the lake.

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-2):** For this challenge, I'll show you how to create a loop, so that you can have the turtle go back and forth between my house and the school, five times.

## More Level 1 Resources

In addition to this Bonus Article and the instructions for our Level 1 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 1: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-1:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about Turtle Graphics.

* **[Level 1: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-1:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them! You'll find the answers to the quiz in the Level 1 Solutions folder.

* **[Level 1: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-1:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the Turtle, and one person is the Programmer!

* **[Level 1: Rewards](https://github.com/CodaKids/Python1/wiki/Level-1:-Rewards)** - If you completed the Turtle Map project that we talked about in the car, then I set up this page to be your reward. You can see some illustrations of me and learn more about who I am! You'll also find the Turtle Award digital download, to show off your accomplishment!

## Level 2

After you're completely done with Level 1 (did you do the challenges?), then it's time to move on to Level 2! While you read through Level 2 in your book, you can check out the resources from Mrs. Scratcher, as she teaches you how to build the Class Introductions program:

* [Level 2: Class Introductions: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-2:-Class-Introductions:-All-Online-Resources)

I hope you had fun learning about the concept of Syntax! After all, my brother was named after it!

-- Grafika Turtle  