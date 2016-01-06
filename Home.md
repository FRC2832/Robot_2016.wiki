# **2016 Robot Wiki**
Welcome to the wiki! Individual pages are found in the sidebar on the right. Feel free to add/edit pages as necessary.

If you need help with the syntax used in editing this wiki, [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) is a good source.

### Table of Contents
[Getting Started](#gs)

[Using GitHub](#ug)

[Programming Practices](#pp)

[Programming Cheatsheet](#pc)

[[Code Documentation|Code Documentation]]
***

<a name="gs">
# Getting Started
* [Here](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java) is the official documentation to take you through installing Eclipse and adding WPILib

* [Download Eclipse Mars](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-win64.exe)

* [Download FRC Update Suite](http://wpilib.screenstepslive.com/s/4485/m/13809/l/144150-installing-the-frc-2016-update-suite-all-languages) (Will become available by kickoff, this is just documentation again)

### WPILib
WPILib is an FRC-supplied library that provides us with a variety of classes and structures with which we can interface with the robot. Without this library, our robot-specific code will not compile.

WPILib can be installed through Eclipse. Simply select *`Help > Install New Software`* then enter http://first.wpi.edu/FRC/roborio/release/eclipse/ within the box.
***
<a name="ug">
# Using GitHub
***
<a name="pp">
# Programming Practices
###Comments
*Please* use comments whenever possible. Comments allow others/your future self to understand your work. Comments in java work as follows:

```java
//this is a single-line comment; it affects only one line
<CODE HERE>
/*This is a paragraph comment;
it doesn't end until
you use these ending characters: */
<CODE HERE>
```

Comments can also be used to "comment-out" lines of code (e.g., `\\System.out.println())`) if you want to keep some code around but don't want it running.

###Documentation
The most important form of commenting is documentation. PLEASE DOCUMENT whenever possible, as it makes coding within other classes of the project much easier. Documentation is placed above each function and has the following format:

```java
/**
 * Describe your function here. Tell us what it does.
 *
 * @param param_name explain what each function parameter is used for
 * @param foo        each parameter gets its own line
 * @return           explain what the function returns
*/
public int doSomething(int param_name, float foo)
{
...
}
```

###Data types
Know and understand the different data types, especially for numbers. `int` can only give integer values. `double` and `float` both describe any real value; while `double` is more accurate, many WPILib function require the use of `float`s, so plan accordingly.

In Java, all decimal numbers (e.g. `3.6`) are treated as doubles; to treat them as floats, add an "f"
 to the end (e.g. `3.6f`)

To convert between applicable data types, use casting:
```java
int num = 5;
float num_in_float = (float)(num);
```
<a name="pc">
#Programming Cheatsheet
The following are WPILib-specific classes/functions that come up fairly frequently:
<please add.

[Full WPILib Javadoc](http://first.wpi.edu/FRC/roborio/release/docs/java/index.html)