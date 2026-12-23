# Lesson: 3: Company Card

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# program that asks the user for their name, age and company, then prints them as a formatted card using your own method.

## Concepts

Reading input with Console.ReadLine(), string variables in camelCase, methods in PascalCase, passing values to a method as parameters, and formatted output.

## Instructions (step by step)

Lesson: Company Card. The student writes a program that asks for a name, an age and a company, then prints a card through a method they write.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Asking for input. Explain Console.Write vs Console.WriteLine for prompts, then Console.ReadLine to read what the user types into a string variable. Show the input example. Remind them variable names are camelCase (userName style). Age is kept as a string for this assignment; no number conversion yet.
3. Methods that take values. Recap assignment 2 (a method is a named block you call). New idea: parameters. Show the temperature example: the method receives values in its parentheses and uses them. Method names are PascalCase.
4. Calling with values. Show calling a method with different values. Then the student writes their own card method that receives the three values and prints a header line with the company, labeled name and age lines, and a bottom line, and calls it from Main after the input.
5. Explain it. Ask the student, in their own words, why the card printing lives in a method and how the three answers get from Main into the method.

Common mistakes: reading input before printing the prompt, PascalCase variables or camelCase methods, printing the card inside Main instead of the method, typing fixed values inside the method instead of using the parameters, mixing up the order of the values in the call.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Design the card so someone reading it instantly sees whose card it is: a clear header and a label on every line. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)
- **Critical Thinking**: Decide what information the card method needs from Main and explain why it is passed in instead of typed inside the method. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Ask for the details**
   Student must show: The program prompts for name, age and company, and stores each answer in its own camelCase string variable.
3. **Card method**
   Student must show: A PascalCase method that receives the name, age and company as parameters and prints the card: a header line with the company, a labeled name line, a labeled age line, and a closing line.
4. **Show the card**
   Student must show: Main calls the card method once, after the input, passing the three variables; running it shows the card with what the user typed.
5. **Explain it**
   Student must show: The student explains in their own words why the card is printed by a method and how the values get from Main into it.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 5 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Reading what the user types

```csharp
Console.Write("Favorite color: ");
string favoriteColor = Console.ReadLine();
Console.WriteLine("You picked " + favoriteColor);
```

### A method that takes values (parameters)

```csharp
static void ShowTemperature(string city, int degrees)
{
    Console.WriteLine(city + ": " + degrees + " degrees");
}
```

### Calling a method with different values

```csharp
ShowTemperature("Denver", 41);
ShowTemperature("Miami", 78);
```

### Building a line of output from variables

```csharp
string item = "Desk lamp";
string price = "24.99";
Console.WriteLine("*** " + item + " ***");
Console.WriteLine($"Price: {price}");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
