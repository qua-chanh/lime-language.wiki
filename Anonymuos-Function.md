Anonymous Function is a Function that not has name. Anonymous Function contains multiple Argument Arms. Each Argument Arm will match by Pattern Matching mechanism. Each Argument Arm also has Guard for complicated matching. Guard only work with thing that has value at compile time. Only one or None Argument Arm will match and Pattern Matching will apply from top to bottom, left to right.

Anonymous Function is a Expression and can be nested. Anonymous Function can be a Argument or as return value.

Each Argument of Function must has type at compile time. Return value of Function must has type at compile time. The last expression in Function will become return value.

Ex: Anonymous Function with one Argument Arm and no Guard

```
fn validate_age(ages Int8) -> Bool:
    f = fn (age Int8) -> Bool:
        age >= 18
    end

    f(ages)

    a = (ags)

    f <- a
end
```

Ex: Anonymous Function as Argument

```
fn operate(arg1 Int8, arg2 Int8, operator (Int8, Int8) -> Int8) -> Int8:
    operator(arg1, arg2)
end
```

Ex: Anonymous Function as Return Value

```
fn generate_operator(operator String) -> (Int8, Int8) -> Int8:
    fn 
        ("+") -> (Int8, Int8) -> Int8:
            fn (arg1 Int8, arg2 Int8) -> Int8: arg1 + arg2 end
        end

        ("-") -> (Int8, Int8) -> Int8:
            fn (arg1 Int8, arg2 Int8) -> Int8: arg1 - arg2 end
        end
        
        ("*") -> (Int8, Int8) -> Int8:
            fn (arg1 Int8, arg2 Int8) -> Int8: arg1 * arg2 end
        end
    <- (operator)
end
```