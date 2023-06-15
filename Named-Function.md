Named Function is a Function that has name. Named Function contains multiple Argument Arms. Each Argument Arm will match by Pattern Matching mechanism. Each Argument Arm also has Guard for complicated matching. Guard only work with thing that has value at compile time. Only one or None Argument Arm will match and Pattern Matching will apply from top to bottom, left to right.

Named Function is a Statement and can not be nested. Name of Named Function must be snake case.

Each Argument of Function must has type at compile time. Return value of Function must has type at compile time. The last expression in Function will become return value.

Ex: Named Function with one Argument Arm and no Guard

```
fn validate_age(age Int8) -> Bool:
    age >= 18
end
```

Ex: Named Function with two Argument Arms and no Guard

```
fn validate_age
    (age Int8) -> Bool:
        age >= 18
    end

    (age String) -> Bool:
        False
    end
```

Ex: Named Function with two Argument Arms and one Guard

```
fn validate_age
    (age Int8) -> Bool guard age >= 18:
        True
    end

    (age Any) -> Bool:
        False
    end
```