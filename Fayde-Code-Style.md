The following document is a list of conventions that will help improve the quality of any Fayde codebase.  All of these conventions are intended to improve performance and readability, reduce errors, while increasing the terseness of the code.

## Equality comparison
Javascript has 2 different sets of equality operators double-equals(==,!=) and triple-equals(===,!==).  It is recommended that you use triple-equals unless there is a very intentional reason.  Using double-equals can introduce unintended behavior.  While the following example may not hurt the code itself, it could have rippling unintended effects.
```
Bad
"1" == 1 //true
1 == 1 //true

Good
"1" === 1 //false
1 === 1 //true
```

## Code style
When declaring classes, interfaces, functions, and enums; always put the opening '{' on the same line as the function call.  This is a general javascript style that Visual Studio enforces when it autoformats code.
Typescript: Always tag input parameters and function output with a type.
```
Bad
class Test
{
    DoSomething(a, b)
    {
        return b + (a + 2);
    }
}

Good
class Test {
    DoSomething(a: number, b: string): string {
        return b + (a + 2);
    }
}
```

## Interface-based design