![Scratcher_PointSide](https://user-images.githubusercontent.com/127263132/232710172-2d36f5a6-38f1-4194-924a-9392e6929800.png)

_**Mrs. Scratcher** added this page on March 14, 2025_

<br/>

Hello class! I prepared this bonus article that will help explain **_Events_** in Python programming!

In addition to this bonus article, you can find other bonus articles that teach you the topics I covered in Level 2: [Variables & Lists](https://github.com/IncrediCoders/Python1/wiki/Level-2:-Variables-&-Lists), [Conditional Statements: If Then Else](https://github.com/IncrediCoders/Python1/wiki/Level-2:-Conditional-Statements:-If-Then-Else), [Initialization Files](https://github.com/IncrediCoders/Python1/wiki/Level-2:-Initialization-Files), [Displaying Text](https://github.com/IncrediCoders/Python1/wiki/Level-2:-Displaying-Text), and [While Loops](https://github.com/IncrediCoders/Python1/wiki/Level-3:-While-Loops).

# Learn about Events

An event is something that happens, and your code can be set up to respond when it does. Events are like signals or triggers that tell your program. Imagine you hear the school bell ring. That’s an event! It tells you it’s time to head to class.

In coding, events can be things like clicking a button, pressing a key, moving the mouse, or tapping the screen.

### Why Events Matter

Events make your programs interactive! Without events, your code just runs straight through. But with events, your program can wait and respond to what the user does.

That’s how video games work, how apps know when to scroll, and how Paul Python knows where to walk across the map.

### Python Example

Let’s look at a simple example using Paul Python.

**Scenario:** Paul Python is playing a game where he only starts walking to school when the spacebar is pressed.

```python
key_pressed = "space"

if key_pressed == "space":
    print("Paul Python walks to school!")
```

**What does this mean?**

If the spacebar is pressed, the program prints a message saying Paul Python is walking.

Even though this is a simple example, it shows how an event works. You can write code that waits for something to happen, then takes action.

### Comparing Programming Languages

Many programming languages use events, but they write them a little differently. No matter the language, the idea is the same: **wait for something to happen, then do something.** 

Let’s look at how three different languages respond to a simple event, pressing a button.

**Python**

```python
button_pressed = True

if button_pressed:
    print("Button was pressed!")
```

**Java**
```java
button.addActionListener(e -> {
    System.out.println("Button was pressed!");
});
```

**C#**
```C#
button.Click += (sender, e) => {
    Console.WriteLine("Button was pressed!");
};
```

**What’s the Difference?**

All three languages can handle events, like pressing a button or a key. But the way you write the code is a little different:

* Python is the easiest to read. It often uses plain words and simple structure, which is great for beginners.
* Java and C# need a bit more setup. They use something called event listeners to wait for actions like button clicks.
* In Java and C#, you have to tell the program exactly what kind of event you're waiting for and how to respond, using a bit more code.

No matter which language you use, the main idea stays the same: **your code waits for something to happen, then does something in response.**

### Learn More

In the Wiki, we tackle the topic of **Events** on this page:
* On the [Level 5: Help](https://github.com/IncrediCoders/Python1/wiki/Level-5%3A-Help) page's [Glossary of Terms](https://github.com/IncrediCoders/Python1/wiki/Level-2%3A-Help#2-glossary-of-terms), we define events in #6.

# Next Steps

Next, if you need help completing your Class Introductions assignment from the book, go to [Level 2: Help](https://github.com/CodaKids/Python1/wiki/Level-2:-Help).

After you complete Level 2 in the book, you can take on the two extra challenges to add to your Class Introductions program and learn more! When you're done, you can move on to Level 3, the Classroom Quiz!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1):** Add the introduction for RAM and ROM and one for Amphib Ian, totaling 14 introductions!

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-2):** Instead of using an if/else ladder, you will put the text and images into a Python list (it's a list of variables).

## More Level 2 Resources

In addition to this Help page and the instructions for our Level 2 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 2: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about variables, events, and if statements, in addition to what you're learning in our Class Introductions project. 

* **[Level 2: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 2: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 2: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you completed the Class Introductions project that we covered in class, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment! Make sure you complete the Level 2 project from the book first though!

## Level 3

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 3! While you read through Level 3 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 3: Classroom Quiz: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-3:-Classroom-Quiz:-All-Online-Resources)

<br>

I hope you learned more about Events! They are an essential part of Python programming.

-- Mrs. Scratcher