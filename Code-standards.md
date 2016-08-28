#Code Standards#

##Comments##
All public members and all classes must be prefixed with a triple backslash comment describing the purpose of said member. Beyond that code should be commented where there isn't immediately clear from the code what it does, or why it is written in a certain way.

Private members at class level should also be commented, preferably with a triple backslash comment.

##Variables##
I write most of my variables with prefixes and descriptive names, and I wish for this project to comply with this as it makes the code quicker to understand. There is a why behind the practise and I'll try to outline it as I go.

Public or protected variables are not prefixed as they are exposed outside the class, and as such should look like other class members.

Constants are not prefixed either, but are written in all upper case, unless they are part of an enumeration; they are then written unprefixed in normal camel case.

As prefixes can become long and cumbersome at times, a certain lenience is allowed, but should generally be avoided.

###Scope###
Prefixes are use for scopes as follows: p for private, s for static and l for local, ps for private static. All lower case. This is so the location of the declaration should be easier to find.

###Type###
Prefixes for types are used for private and local variables. The standard ones are:
- bo for bool
- sb for signed byte
- by for byte
- sh for short
- us for ushort
- in for int
- ui for uint
- lo for long
- ul for ulong
- fl for float
- do for double
- dt for DateTime
- ts for TimeSpan
- ch for char
- st for string

###Arrays###
Arrays are prefixed with a just after the type prefix, and lists are prefixed with l. Dictionaries are prefixed with d after the type prefix and then another type prefix for the list content.


###Examples###
    private bool pboFirst = true;
    private int pinSecond = 2;
    private static ulong psulStorage = 1039846571UL;
    private Dictionary<int, string> pindstStringMap;
