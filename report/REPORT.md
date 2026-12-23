# ICS 2175 – Laboratory 01 Report

## 1. Cover Information

- **Student Full Name:** MURIUKI RISPER MUKAMI
- **Registration Number:** ENB211-0011/2025
- **Programme:** BSc in Agricultural and Biosystems Engineering
- **GitHub Username:** mukamimuriuki-ui
- **Assigned Scenario:** Total Computer Workstations
- **Variant ID:** V15
- **Date:** 18-11-2026

## 2. Objectives

The objectives of this laboratory were:

1. To set up and use a C programming environment with Code::Blocks and GCC.
2. To write, compile and execute basic C programs.
3. To practise declaring and initialising variables using different C data types.
4. To perform a personalised arithmetic calculation using assigned input values.
5. To practise version control and submission using GitHub, including forking, branching, committing and creating a pull request.

## 3. Software and Hardware Environment

- **Operating System:** Windows 11
- **IDE:** Code::Blocks 25.03
- **Compiler:** GCC 14.2.0 (MinGW-W64 x86_64-ucrt-posix-seh)
- **Hardware:** HP EliteBook 845 G7 Notebook PC (AMD Ryzen 5 PRO 4650U, 16 GB RAM)

## 4. Code::Blocks Installation and Configuration

I used Code::Blocks 25.03 as my integrated development environment for writing and running C programs. I selected the GNU GCC Compiler as the compiler for my project.

I created a Console Application project, selected C as the programming language, and selected the GNU GCC compiler. I then opened the source files and used the IDE to build and run the programs.

The installation and project setup were verified using the Code::Blocks About window, the open project and the successful build output.

The following screenshots provide evidence of the development environment and project setup:

- Screenshot 01: Code::Blocks About window.
- Screenshot 02: Project opened in Code::Blocks.
- Screenshot 03: Successful build.

## 5. Hello Kioto Implementation

The first exercise introduced the basic structure of a C program and the use of `printf()` to display text.

The program includes the standard input/output header and defines the `main()` function. It prints a greeting and a second line introducing the C programming language.

The main statements are:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, Kioto!\n");
    printf("I am learning the C language.\n");

    return 0;
}
```

The program produced the following output:

```text
Hello, Kioto!
I am learning the C language.
```

The program compiled and executed successfully.

**Evidence:** Screenshot 04 shows the Exercise 01 console output.

## 6. Explanation of C Program Structure

The main elements of the C programs include:

- `#include <stdio.h>` includes standard input/output declarations, including the declaration of `printf()`.
- `int main(void)` defines the main function, where program execution begins.
- `{ }` enclose the function body.
- `printf()` displays text and formatted values.
- `\n` moves output to a new line.
- `return 0;` indicates successful program completion.
- `;` terminates a C statement.

I learned that C requires correct syntax, including semicolons and matching parentheses and braces. The newline character `\n` is useful for displaying output on separate lines.

## 7. Variables and Data Types

This exercise involved declaring and initialising four variables using different C data types.

The program used the following variables:

| Variable | Data type | Value | Format specifier |
|---|---|---:|---|
| `numberOfCourses` | `int` | 6 | `%d` |
| `averageMark` | `float` | 68.5 | `%f` |
| `distanceToCampusKm` | `double` | 3.75 | `%f` |
| `section` | `char` | `'B'` | `%c` |

The program uses `printf()` to display each variable with an appropriate label and format specifier.

The output was:

```text
Number of courses: 6
Average mark: 68.500000
Distance to campus (Km): 3.750000
section: B
```

The `%f` format specifier displays six decimal places by default for floating-point values. Precision can be controlled using formats such as `%.1f` or `%.2f`.

**Evidence:** Screenshot 05 shows the Exercise 02 source code, while Screenshot 06 shows its console output.

## 8. Personalised Calculation

The personalised calculation was based on the assigned variant obtained using the repository's `tools/variant_lookup.py` script.

My assigned details were:

- **Registration Number:** ENB211-0011/2025
- **Variant ID:** V15
- **Scenario:** Total computer workstations
- **Workstations per laboratory:** 20
- **Number of laboratories:** 6
- **Operation:** Multiplication
- **Required output label:** Total workstations

The calculation is:

```text
20 × 6 = 120
```

The C program declares variables for the number of workstations per laboratory and the number of laboratories. It multiplies these values and stores the result in a variable named `totalWorstations`.

The program displays:

```text
Workstations per lab: 20
Number of labs: 6
Operation: multiply
Total workstations: 120
```

The calculation was also checked by temporarily changing the number of laboratories to 7. The resulting calculation was:

```text
20 × 7 = 140
```

The original value of 6 was then restored, giving the required result of 120.

**Evidence:**

- Screenshot 07: Exercise 03 source code, part 1.
- Screenshot 08: Exercise 03 source code, part 2.
- Screenshot 09: Exercise 03 console output.
- Screenshot 10: Variant lookup evidence.

## 9. Testing and Troubleshooting

The three C programs were compiled and executed to check that they worked correctly.

The Python test suite was also executed using:

```bash
python3 -m unittest discover -s tests -v
```

The test suite completed successfully, with 13 tests passing.

The following aspects were checked:

- Exercise 01 produced the expected greeting.
- Exercise 02 displayed the four variables and their values.
- Exercise 03 performed the assigned multiplication and displayed the required output label.
- The variant lookup script returned the V15 assignment for the registration number.

These checks helped verify the programs and identify errors during development.

## 10. GitHub Workflow

The project was submitted using GitHub through the following steps:

1. **Forking:** I forked the Kiotolabs laboratory repository to my GitHub account.
2. **Cloning:** I cloned my fork to my local development environment.
3. **Branching:** I worked on a dedicated branch named `student/ENB211-0011-2025/lab01`.
4. **Committing:** I saved changes using Git commits with descriptive commit messages.
5. **Pushing:** I pushed my working branch to my personal fork.
6. **Pull request:** I opened a pull request against the original Kiotolabs repository for review.

**GitHub details:**

- **Fork:** https://github.com/mukamimuriuki-ui/kioto-ics2175-c-lab01
- **Branch:** `student/ENB211-0011-2025/lab01`
- **Pull Request:** https://github.com/Kiotolabs/kioto-ics2175-c-lab01/pull/18

**Evidence:**

- Screenshot 11: GitHub fork.
- Screenshot 12: Feature branch.
- Screenshot 13: Commit history.
- Screenshot 14: Pull request.

## 11. Screenshots

The following screenshots document the work completed during the laboratory. All image paths are relative to this report file, which is stored in the `report/` directory.

### Code::Blocks Installation and Configuration

**Screenshot 01 – Code::Blocks About window**

- Code::Blocks About window — `screenshots/01-codeblocks-about.png`

**Screenshot 02 – Project opened in Code::Blocks**

- Project opened in Code::Blocks — `screenshots/02-project-open.png`

**Screenshot 03 – Successful build**

- Successful build — `screenshots/03-successful-build.png`

### Exercise 01 – Hello Kioto

**Screenshot 04 – Exercise 01 console output**

- Exercise 01 console output — `screenshots/04-exercise01-output.png`

### Exercise 02 – Variables and Data Types

**Screenshot 05 – Exercise 02 source code**

- Exercise 02 source code — `screenshots/05-exercise02-source.png`

**Screenshot 06 – Exercise 02 console output**

- Exercise 02 console output — `screenshots/06-exercise02-output.png`

### Exercise 03 – Personalised Calculation

**Screenshot 07 – Exercise 03 source code, part 1**

- Exercise 03 source code part 1 — `screenshots/07-exercise03-source-part1.png`

**Screenshot 08 – Exercise 03 source code, part 2**

- Exercise 03 source code part 2 — `screenshots/08-exercise03-source-part2.png`

**Screenshot 09 – Exercise 03 console output**

- Exercise 03 console output — `screenshots/09-exercise03-output.png`

**Screenshot 10 – Variant lookup evidence**

- Variant lookup evidence — `screenshots/10-variant-lookup.png`

### GitHub Workflow

**Screenshot 11 – GitHub fork**

- GitHub fork — `screenshots/11-github-fork.png`

**Screenshot 12 – Feature branch**

- Feature branch — `screenshots/12-feature-branch.png`

**Screenshot 13 – Commit history**

- Commit history — `screenshots/13-commits.png`

**Screenshot 14 – Pull request**

- Pull request — `screenshots/14-pull-request.png`

## 12. Individual Reflection

**What I learned:**

I learned how to write basic C programs, use variables of different data types, perform arithmetic operations and display output using `printf()`. I also gained practical experience using Git and GitHub to organise and submit programming work.

**What was difficult:**

Understanding the correct format specifiers and ensuring that the correct data types were used required attention. I also had to become familiar with the GitHub workflow, particularly the relationship between forks, branches, commits and pull requests.

**What I would improve next time:**

I will continue compiling and testing programs incrementally as I write them. I will also check my report and screenshots against the final source code before submission.

## 13. Conclusion

This laboratory provided practical experience in introductory C programming and version control. I successfully worked with program structure, variables, data types, formatted output and arithmetic operations. I also completed my assigned V15 personalised calculation and used GitHub to submit my work through a pull request.

The exercises helped strengthen my understanding of basic programming concepts and the importance of testing and documenting software development work.