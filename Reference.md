# Types

## String

String work like most other languages. Single quotes or double quotes, whatever you like. Fair warning though: when string interpolation gets implemented it will likely use double quotes.

```
name = 'Joe Schmoe'
class = "fighter"
```

Strings have lengths:

```
system.print(name.length)

>> 10
```

Strings can be indexed (starting with 0):

```
system.print(name[0])

>> J
```

Strings can be reverse-indexed (starting with -1):

```
system.print(name[-1])

>> e
```

Strings indexed beyond the bounds are undefined:

```
system.print(name[100])

>> undefined
```

Strings can be concatenated:

```
first_name = 'Joe'
last_name = 'Schmoe'
system.print(first_name + ' ' + last_name)

>> Joe Schmoe
```

Numbers get converted to strings when adding to strings:

```
system.print(99 + ' bottles of ale on the wall')

>> 99 bottles of ale on the wall
```

Strings can be multiplied:

```
system.print('sneak attack ' * 3)

>> sneak attack sneak attack sneak attack
```

Strings have a variety of build-in methods too:

```
name = 'Joe Schmoe'
system.print(name.split(' '))

>> ["Joe","Schmoe"]

system.print(name.startsWith('Joe'))

>> true

system.print(name.endsWith('DiMaggio'))

>> false

system.print(name.indexOf('S'))

>> 4

system.print(name.includes('ch'))

>> true

system.print(name.slice(4))

>> Schmoe

system.print(name.slice(4, 7))

>> Sch

system.print('*' + '   Padded   '.trim() + '*')
# .trimLeft()
# .trimRight()

>> *Padded*
```

## Number

## Boolean

A boolean value can be `true` or `false`. Standard boolean logic operators (see below) are available.

## Undefined

`undefined` is more a value than a type. It can be compared to other values to test for things like undefined variables, undefined object properties, undefined array elements, and undefined table entries.

## Object

## Array

## Function

## Table

# Expressions

## if/else

## Math

## Logic

Standard logic operators: `and`, `or`, and `not`.

## Comparison

Standard comparison operators: `==`, `!=`, `<`, `>`, `<=`, and `>=`.

# System Object

## assert()

## choose()

## keys()

## print()

## range()

## require()
