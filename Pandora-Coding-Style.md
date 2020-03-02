# Class, function and variable naming conventions

Pandora uses camel case for naming classes, functions and variables. [Camel case](https://en.wikipedia.org/wiki/Camel_case) is the convention by which words or abbreviations in the middle of a phrase begin with a capital letter. Classes and functions use **upper camel case** and so also start with a capital letter:

```C++
void MyClassName::MyFunctionName();
```

Non-class member variables use **lower camel case**, starting with a lower case letter:

```C++
int myVariableName{};
```

For member variables in classes, the camel case convention is followed, but with a `m_` prefix to denote the member variable status:

```C++
int m_myMemberVariableName;
```

The use of underscores between (lowercase) words and abbreviations in phrases is known as [snake case](https://en.wikipedia.org/wiki/Snake_case) (which is the preferred coding style for Python variables and functions, with upper camel case used for class names).

More generally, names should be as descriptive as reasonably possible. So a Monte Carlo particle list might be called `mcParticleList`. Variables that are pointers are prefixed with a lowercase `p` to indicate that they are pointer types, so a pointer to a Monte Carlo particle list might take the name `pMCParticleList`.

# Variable initialisation

Local variables should be initialised at the time of declaration (i.e. when you state the variable name and its type), while class member variables should be initialised in the constructor initialisation list. Historically direct initialisation has been preferred over copy initialisation, as it is more efficient:

```C++
int myVariableName = 0;   // Copy initialisation
int myVariableName(0);    // Direct initialisation
```

Unfortunately, direct initialisation is not always syntactically correct - it can't be used for arrays for example. A solution to this is to use brace initialisation, which is functionally equivalent to direct initialisation:

```C++
int myVariableName{0};    // Brace initialisation
```

This allows for a consistent form of initialisation across variable types.

Constructor initialisation lists are defined for each constructor of a class and have the form:

```C++
MyClassName::MyClassName() :
   m_myVariable1{0},
   m_myVariable2{0},
   m_myVariable3{0}
{
   ...
}
```

with each variable initialised in the order in which it was declared in the class.

# Formatting

...