# EX-4: RECOGNITION OF A VALID VARIABLE USING YACC

**Experiment Title:** Letter Followed by Any Number of Letters or Digits Using YACC

**Name:** RISHI BALA KARTHICK K  
**Register Number:** 212225240337  
**Department:** Computer Science and Engineering  
**Date:** 07-12-2026

---

## AIM

To write a YACC program to recognize a valid variable that starts with a letter followed by any number of letters or digits.

## ALGORITHM

1. Start the program.
2. Write a program in the text editor and save it with the `.l` extension.
3. In the LEX program, write the translation rules to recognize identifiers starting with a letter followed by any number of letters or digits.
4. Write a program in the text editor and save it with the `.y` extension.
5. Compile the LEX program using the FLEX compiler to produce the output file `lex.yy.c`.

   Example: `flex filename.l`

6. Compile the YACC program using the BISON compiler to produce the output files `y.tab.c` and `y.tab.h`.

   Example: `bison -dy filename.y`

7. Compile the generated files using the C compiler.

   Example: `gcc y.tab.c lex.yy.c -w -o output.exe`

8. Enter a variable name as input and verify whether it is valid or invalid.
9. Stop the program.

---

## PROGRAM

### 1. LEX PROGRAM

**File Name:** `exp4_0337.l`

```c
%{
#include "y.tab.h"
#include <string.h>
%}

%%
[a-zA-Z][a-zA-Z0-9]*    { yylval.str = strdup(yytext); return IDENTIFIER; }
\n                      { return '\n'; }
.                       { return yytext[0]; }
%%

int yywrap() {
    return 1;
}
```

### 2. YACC PROGRAM

**File Name:** `exp4_0337.y`

```c
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

extern int yylex();
void yyerror(const char *msg);

%}

%union {
    char *str;
}

%token <str> IDENTIFIER

%%
start:
    IDENTIFIER '\n' {
        printf("Valid variable: %s\n", $1);
        free($1);
    }
    ;
%%

int main() {
    printf("Enter a variable name:\n");
    return yyparse();
}

void yyerror(const char *msg) {
    printf("Invalid variable name\n");
}
```

---

## COMPILATION AND EXECUTION

Execute the following commands in PowerShell.

### Step 1: Generate the LEX analyzer

```powershell
flex exp4_0337.l
```

### Step 2: Generate the YACC parser

```powershell
bison -dy exp4_0337.y
```

### Step 3: Compile the generated C files

```powershell
gcc y.tab.c lex.yy.c -w -o exp4_0337.exe
```

### Step 4: Execute the program

```powershell
.\exp4_0337.exe
```

---

## OUTPUT


### 1. Valid Variable

**Input:**
```text
rishi777
```

*Output:**
<img width="1917" height="385" alt="image" src="https://github.com/user-attachments/assets/aabd97b1-c198-4a4d-9684-28c6a89d110f" />

### 2. Invalid Variable

**Input:**
```text
2007rishi
```

**Output:**

<img width="1917" height="322" alt="image" src="https://github.com/user-attachments/assets/fc94b08d-68fd-44c3-9af1-24636c936ad5" />


---

## RESULT

Thus, a YACC program to recognize a valid variable that starts with a letter followed by any number of letters or digits was successfully executed, and the output was verified.
