## Ruby, Javascript, Elixir (WIP): Side-by-Side

- [Data Types](#data-types)
- [Falsy](#falsy)
- [Operators](#operators)
- [Parsing / Coercion](#parsing--coercion)
- [Destructuring](#destructuring)
- [Splat, Spread](#splat-spread)
- [Freeze](#freeze)
- [Clone](#freeze)
- [Data Checking](#data-checking)
- [Number](#number)
- [Date](#date)
- [String](#string)
- [Array](#array)
- [Case/Switch Statement](#caseswitch-statement)
- [Math](#math)
- [Classes](#classes)
- [Reopen Classes/Prototype](#reopen-classesprototype)
- [Mixins](#mixins)
- [This/Self](#thisself)
- [Closures](#closures)
- [Benchmark](#benchmark)
- [View Callstack](#view-callstack)

### Data types

**Ruby**

There are no primitive data types in Ruby. Everything is an object, even literals.

<code>Numeric (Integer, Fixnum, Float, Rational, Complex, Bignum, BigDecimal), String, True, False, Nil, Symbol, Array, Hash</code>.

Don't use `Float` for serious calculations (i.e., [currency](http://vaidehijoshi.github.io/blog/2015/02/10/money-makes-the-world-go-round-using-money-rails-and-bigdecimal/)) - it's not precise. Use `BigDecimal` instead.

Symbols are immutable. Beware of [Symbol DoS](https://www.sitepoint.com/symbol-gc-ruby-2-2/)
in Ruby < 2.2 (garbage collection of symbols). Like a enum but the symbol is the value itself,
i.e., like states - :success, :fail, :canceled. Why use them? Like numeric or true/false,
it points to the same object no matter where it's used so it reduces memory.

```ruby
# See all symbols with `Symbol.all_symbols`.

 :foo
 :'foo'
 'foo'.to_sym
 %s{foo}
 ```

```ruby
1.3 - 1.0 == 0.3 # false (returns 0.30000000000000004)
BigDecimal.new('1.3') - BigDecimal.new('1.0') == BigDecimal.new('0.3') # true
```
Beware of unexpected behavior:

```ruby
1/2 == 0.5 # false (returns 0)
(1/2.0) == 0.5 # true
```

**Javascript**

Primitive: <code>Boolean, Null, Undefined, Number, String, Symbol (new in ECMAScript 6)</code>

TODO: map

...and <code>Object (functions, classes, object literals are instanceof Object).</code>

### Falsy

**Ruby**: `false` and `nil` are falsy values.

```ruby
a = nil || []  # a => []
false || 3 # => 3
"" || 0 # => ""
0 || -1; # => 0
nil || false # => false (last falsy value if no truthy)
```

**Javascript**: `false`, `0`, `""`, `null`, `undefined`, and `NaN` are falsy.

The || operator takes the leftmost “truthy” value, and if none exists, the last “falsy” value.

```javascript
// short-circuits on the truthy.

false || 3; // 3
undefined || 2; // 2
null || 1; // 1
undefined || null;  // null (last falsy)
"" || 0; // 0
"something" || "foo"; // something
"something" || null; // something
0 || -1; // -1
```

The `&&` operator takes the rightmost “truthy” value or the first “falsy” value. When all elements are “truthy”, && will return the LAST “truthy” value found.

```javascript
// short-circuits on the falsy.

undefined && 42; // undefined (first falsy, short-circuits)
"" && undefined; // "" (first falsy, short-circuits)
[1,2,3] && 0 // 0 (first falsy is 0)
￼"King" && "Arthur"; // Arthur (last truthy when all truthy)
"Arthur" && "King"; // King (last truthy when all truthy)
```

### Operators

**Ruby**

EQUALITY:
- `a.equal?(b)` True if they have the same object_id. **Never override**.
- `a.eql?(b)` True if same type and equal values.
- `a == b` True if the value of two operands are equal.
- `a <=> b`  0 if first operand equals second, 1 if first operand is greater than the second and -1 if first operand is less than the second
- `a === b` Is not like Javascript operator! Used to test equality within a when clause of a case statement. (1...10) === 5 returns true.

```ruby
a = b = "foo"
a.equal?(b) # true
a = "foo"; b = "foo"
a.equal?(b) # false
{a: 1, b: 2, c: {d: 3}}.eql?({a: 1, b: 2, c: {d: 3}}) # true

1 == 1.0 # true
1 == '1' # false - ** in Javascript, this is true
1.eql?(1.0) # false - not same type, in Javascript, like 1 === 1
1 <=> 1.0 # 0
```

**Javascript**

EQUALITY:
- `a === b` True if same type and equal values (no implicit conversions). If Objects, true if refer to same location in memory. For objects, it's like Ruby `a.equal?(b)`. Use Lodash [_.isEqual(value, other)](https://lodash.com/docs#isEqual) to compare Object values.
- `a == b` True if the value of two operands are equal after implicit conversion.

```javascript
let items = [1,2,3];
let itemsCopy = [...items];
items === items; // true
items === itemsCopy; // false - behaves like Ruby equal?
_.isEqual(items, itemsCopy); // true - behaves like Ruby eql?

1 === 1.0; // true!
1 == 1.0; // true
1 == '1'; // true - ** in Ruby, this is false
```

### Parsing / Coercion

**Ruby**

```ruby
# String() converts arg to a String by calling its to_s method.
String(123) # '123'
String(nil) # => ''
String([1,:a,'foo']) # => "[1, :a, \"foo\"]"
nil.to_s # => ''s
Integer(1) # => 1
Integer(1.2) # => 1
Integer('1') # => 1
Integer('1.3') # invalid value for Integer()
Integer(nil) # type error

# to_i defaults to 0 on failure
'1.3'.to_i # => 1
''.to_i # => 0
nil.to_i # => 0
'xyz'.to_i # => 0

Float('8.0989') # => 8.0989
Float('8') # => 8.0

# to_f defaults to 0 on failure
'8.0989'.to_f # => 8.0989
nil.to_f # => 0.0
'xyz'.to_f # => 0.0

BigDecimal('').to_f # => 0.0
BigDecimal('1.234').to_f # => 1.234

DateTime.strptime('07/06/2015', '%m/%d/%Y').iso8601(0) # => "2015-07-06T00:00:00+00:00"
DateTime.parse('2001-02-03T04:05:06.123456789+07:00').iso8601(2) # => "2001-02-03T04:05:06.12+07:00"
DateTime.parse('2001-02-03') # => #<Date: 2001-10-12...
# change the time zone
DateTime.now.new_offset('-07:00').strftime('%m/%d/%Y %l:%M:%S %p %Z').squeeze(" ") # => "07/13/2017 2:35:03 PM -07:00"
```

**Javascript**

Use parseInt or parseFloat when you don't know/care what other non-numeric characters there may be on the right-hand side. Otherwise, use coercion.

```javascript
parseInt("42");	// 42
parseInt("42px");	// 42
parseInt(""); // NaN
parseFloat("45.1243em");  // 45.1243

Number("42");	// 42
Number("42px");	// NaN
Number("45.1243");	// 45.1243
Number("45.1243em");	// NaN

Date.parse('2017-07-12T19:40:10Z'); // 1499888410000
new Date('2017-07-12T19:40:10Z'); // Wed Jul 12 2017 12:40:10 GMT-0700 (PDT)
Date.parse('bad'); // NaN

Boolean(''); // false (for all falsy values)
Boolean(1.11) // true (for truthy values)

String(16.76) //  '16.76'
String([1,2,3]); //  '1,2,3'
[1,2,3].map(v => String(v)); // ['1', '2', '3']
new Date('2017-07-12T19:40:10Z').toLocaleDateString('en-US', {timeZone: 'America/Los_Angeles'}); // '7/12/2017'
new Date('2017-07-12T19:40:10Z').toLocaleDateString('en-US', {timeZone: 'America/Los_Angeles',  year: 'numeric', month: 'long', day: 'numeric', timeZoneName: 'short'}); // 'July 12, 2017, 12:40:10 PM PDT'
```

### Destructuring

**Ruby**

```ruby
# array
a,b,c = [1,2,3] # a = 1, b = 2, c = 3
a, *b = [1,2,3] # a = 1, b = [2,3]
a, *b, c = [1,2,3,4] # a = 1, b = [2,3], c = 4
a, *, b = [1,2,3,4] # a = 1,  = 4

# hash
hash = {a: 1, b: 2, c: 3}
a, b = hash.values_at(:a, :b) # returns array

# similar, multiple assignment on same line
a, b, c = 1, 2, 3 # a = 1, b = 2, c = 3
```
**Javascript**

- [MDN Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

```Javascript
// array
let [a,b,c] = [1,2,3]; // a => 1, b => 2, c => 3
let [a,b] = [1,2,3]; // a => 1, b => 2
let [a, ...b] = [1,2,3]; // a => 1, b => [2,3]
let [a, ,b, ,c] = [1,2,3,4,5,6,7]; // a => 1, b => 3, c => 5

// hash
let o = {p: 42, q: true, r: 5};
let {p, q} = o; // p = 42, q = true

// similar, assignment on same line
let a = 1, b = 2, c = 3;
```

#### Splat, Spread

**Ruby**

```ruby
# Arrays

first, *remainder = [1, 2, 3, 4, 5] # first => 1, remainder => [2, 3, 4, 5]
*before, last = [1, 2, 3, 4, 5] # before => [1, 2, 3, 4], last => 5
*, last = [1, 2, 3, 4, 5] # last => 5
first, *, last = [1, 2, 3, 4, 5] # first => 1, last => 5
[1, 2, *[3, 4, 5]] # => [1, 2, 3, 4, 5]
val = *"a b c d e f" # => ["a b c d e f"]

class Foo
  @attrs = [:top, :bottom, :left, :right]
  attr_accessor *@attrs
end

# Hash Double Splat
options = { a: 1, b: 2 }
{ c: 3, **options } # => {:c=>3, :a=>1, :b=>2}

# better than options={} because it enforces a hash object
def pet(name, **options)
  puts name
  puts options
end
pet("fido") # prints... fido {}
```

**Javascript**

```Javascript
let [a, ...b] = [1, 2, 3]; // a => 1, b => [2,3]
let c = [1,2,3];
let d = [...c, 5,6,7]; // [ 1, 2, 3, 5, 6, 7 ]

let o = {p: 42, q: true};
let {p, q} = o; // p = 42, q = true
```

### Freeze

**Ruby**

- [`Object.freeze`](https://ruby-doc.org/core-2.4.1/Object.html#method-i-freeze) is shallow.
- Alternative to setting a constant to a deep object -> use a static method which returns a new object each time (eliminates need to freeze and deep clone if calling methods mutate it).

```ruby
a = [1,2,3].freeze
a << 4 # can't modify frozen Array

b = [{a: 1}, {b: 2}].freeze
b[0][:a] = 5
p b # => [{:a=>5}, {:b=>2}]

# Alternative to setting constant to deep object. It returns a new object each time.
class Foo
  def self.deep_config
    {beard: {length: '8in', type: 'pointy'}}
  end
end
Foo.deep_config.object_id == Foo.deep_config.object_id # => false
```

**Javascript**

`Object.freeze` is shallow. To avoid mutating a deep object, create a deep clone with [Lodash  _.cloneDeep(value)](https://lodash.com/docs/#cloneDeep).

```javascript
var shallow = Object.freeze([1,2,3]);
shallow.push(4); // Type error - attempt to assign readonly property

var deep = Object.freeze([['a'], ['b']]);
deep[0].push(4);  // [['a', 4], ['b']] oops!
```

### Clone

**Ruby**

- A shallow clone can be made with `clone` (copies the frozen state) or `dup`.
- A deep dup can be created with Rails' [deep_dup method](http://api.rubyonrails.org/files/activesupport/lib/active_support/core_ext/object/deep_dup_rb.html) which extends Object, Hash and Array.
- Classes should implement their own dup methods.
- Deep dup with Marshall.dump (see example below) but it's *unsafe* (Marshal.load of user supplied data can result in malicious code executing shortly after deserialization) and *slow*.

```ruby
a = [1,2,3]
b = a.dup
a.equal?(b) # false

# Quick and dirty deep dup - Marshal.dump serializes an object to a
# binary character string and Marshal.load does the opposite.
c = {a: {b: 'string', c: [1,2,3]}}
c_dup = Marshal.load(Marshal.dump(c))
c.equal?(c_dup) # false
```

**Javascript**

- A shallow clone can be made with `Object.assign` or `[...array]` for arrays.
- A deep clone can be created with [Lodash  _.cloneDeep(value)](https://lodash.com/docs/#cloneDeep).

```javascript
// array
let items = [1,2,3];
let itemsCopy = [...items];
let itemsCopy1 = Object.assign([], items);
items === itemsCopy // false

// object
let obj = { a: 0 , b: 1, c: 2};
let objCopy = Object.assign({}, obj);

// copy a string - string operations like slice should return a 
// copy but this varies from browser to browser -> 
// https://stackoverflow.com/questions/31712808/how-to-force-javascript-to-deep-copy-a-string
let str = "one two three";
let strCopy = new String(str);
str === strCopy // false
```

### Data Checking

**Ruby**

`respond_to?` returns true if obj responds to the given method. Private methods are included in the search only if the optional second parameter evaluates to true.

```ruby
class Foo
  def bar; end
  def self.baz; end

  private
  def qux; end
end

# Duck typing
Foo.new.respond_to?(:bar) # true
Foo.new.respond_to?(:qux) # false (private method)
Foo.new.respond_to?(:qux, true) # true
Foo.respond_to?(:baz) # true

# Check if Class defined 
defined? Bar # => nil 
class Bar; end 
defined? Bar # => "constant"

# Because there is no Boolean type...
!!foo == foo  # will tell you if it's true or false
```

`is_a?` returns true if class or module is in the object's class's ancestors array.

```ruby
module M; end
class A
  include M;
end
class B < A; end

a = A.new # a.class.ancestors => [A, M, Object, Kernel, BasicObject]
b = B.new # b.class.ancestors => [B, A, M, Object, Kernel, BasicObject]
a.is_a?(A) # true
b.is_a?(A) # true
b.is_a?(B) # true
b.is_a?(M) # true
```

**Javascript**

[Lodash](https://github.com/lodash/lodash) has a number of methods:
[isObject](https://github.com/lodash/lodash/blob/master/isObject.js),
[isObjectLike](https://github.com/lodash/lodash/blob/master/isObjectLike.js),
[isFunction](https://github.com/lodash/lodash/blob/master/isFunction.js),
[isEmpty](https://github.com/lodash/lodash/blob/master/isEmpty.js),
[isBoolean](https://github.com/lodash/lodash/blob/master/isBoolean.js),
[isNull](https://github.com/lodash/lodash/blob/master/isNull.js),
[isNil](https://github.com/lodash/lodash/blob/master/isNil.js),
[isDate](https://github.com/lodash/lodash/blob/master/isDate.js),
[isMap](https://github.com/lodash/lodash/blob/master/isMap.js), [isString](https://github.com/lodash/lodash/blob/master/isString.js) and more.

```javascript
// or use lodash method.
function isObject(value) {
  // typeof null === 'object' => true  typeof [] === 'object' => true
  return (value !== null) && (typeof value === "object")
}

// or exclude arrays too...
function isObject(value) {
  return (value !== null) && (typeof value === "object") && !(value instanceof Array)
}

// Use typeof with primitive types:

typeof 21 === 'number' // true
typeof 21.5465 === 'number' // true
typeof NaN === 'number' // true
typeof 'foo' === 'number' // false
typeof 'foo' === 'string' // true 
typeof true === 'boolean' // true
typeof null === 'object' // true
const f = function() {}
typeof f === 'function' // true

// Use instanceof if a value is an instance of a class or a constructor:

class Car {}
car = new Car();
car instanceof Car; // true 
new Date() instanceof Date; // true

// Or use Built-in checks

Number.isInteger(21) // true
Number.isInteger('21') // false

Number.isNaN(NaN) // true
Number.isNaN(3) // false
Number.isNaN('a string') // false
isNaN(NaN) // true - better browser support but Number.isNaN is a better implementation

Array.isArray([1, 2, 3]);  // true
Array.isArray({foo: 123}); // false
```

`instanceof` is similar to Ruby `is_a?` but [beware of exception cases!](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof#Demonstrating_that_String_and_Date_are_of_type_Object_and_exceptional_cases)

```javascript
class Rectangle {}
class Square extends Rectangle {}

const r = new Rectangle();
const s = new Square();
const a = [1,2,3];
const d = 21;
const e = new Number(21);
// Object.getPrototypeOf(r) === Rectangle.prototype
console.log(r instanceof Rectangle); // true
console.log(r instanceof Object); // true
console.log(s instanceof Square); // true
console.log(s instanceof Rectangle); // true - in prototype chain
console.log(s instanceof Object); // true
console.log(s instanceof Array); // false
console.log(a instanceof Array); // true

console.log(d instanceof Number); // false! NOTE: not created with new Number(x)
console.log(e instanceof Number); // true! NOTE: Safer to use typeof num === 'number'
```

Check if variable is defined...

```javascript
if (typeof SomeLib !== 'undefined') { 
// ...
}

```

### Number

**Ruby**

```ruby
3.even? # false
3.odd? # true

(3.14159265359).round(3) # => 3.142
(3.14159265359).round(3).to_s # => '3.142'
(3).round(2) # => 3.0
(-34.56).abs # => 34.56

3.14159265359.truncate # => 3
3.84159265359.truncate # => 3 - doesn't round up.
3.84159265359.to_int # 3

3.84159265359.floor # 3 (smaller)
3.84159265359.ceil # 4 (larger)
-3.84159265359.floor # -4 (smaller)
-3.84159265359.ceil # -3 (larger)
3.ceil # 3
3.floor # 3

# %[flags][width][.precision]type - NOTE: round is better for rounding
sprintf('%05.3f', 3.84159265359) # "03.842"
sprintf('%06.3f', 3.84159265359) # "03.842"
sprintf('%.3f', 3.84159265359) # => "3.842"
```

**Javascript**

```javascript
var n = 12345.6789;

// .toFixed returns a string, not a number.
n.toFixed();       // '12346'
n.toFixed(1);      // '12345.7' with rounding
n.toFixed(6);      // '12345.678900' with added zeros

// Find min/max - skip NaN if found, handles infinity.

Number.max = function(array) {
  let v = Math.max.apply(null, array);
  return isNaN(v) ? Math.max.apply(null,
    array.filter(e => !isNaN(e))) : v;
};

Number.min = function(array) {
  let v = Math.min.apply(null, array);
  return isNaN(v) ? Math.min.apply(null,
    array.filter(e => !isNaN(e))) : v;
};

let a = [3, 1.2, -2.6, 0, 2.6, 7, NaN];
let a1 = [3, 1.2, -2.6, 0, 2.6, Infinity, 7, NaN];
Number.max(a); // 7
Number.min(a); // -2.6
Number.max(a1); // Infinity
```

### Date

**Ruby**

- [Time](https://ruby-doc.org/core-2.4.1/Time.html) - internally stored as the number of seconds and microseconds since the epoch, January 1, 1970 00:00 UTC.
- [Date](https://ruby-doc.org/stdlib-2.4.1/libdoc/date/rdoc/Date.html) - represented as an Astronomical Julian Day.
- [DateTime (inherits from Date)](https://ruby-doc.org/stdlib-2.4.1/libdoc/date/rdoc/DateTime.html) -
- [TimeWithZone (ActiveSupport::TimeWithZone)](http://stevenyue.com/blogs/date-time-datetime-in-ruby-and-rails/)
- [ActionView::Helpers::DateHelper](http://api.rubyonrails.org/v5.1/classes/ActionView/Helpers/DateHelper.html)
- [Cheetsheet](https://www.shortcutfoo.com/app/dojos/ruby-dates/cheatsheet)

**Be careful** with `DateTime.new` and `Time.new`. `Time.new `initializes to the **current system time** if no offset argument is given. DateTime.new defaults to UTC. However, DateTime.now uses the system's time zone. If writing a RoR app/gem, use ActiveSupport::TimeWithZone.

```ruby
dt = DateTime.new(2017, 07, 1, 10, 12) # 2017-07-01T10:12:00+00:00, dt.to_time => 2017-07-01 03:12:00 -0700!
t = Time.new(2017, 07, 1, 10, 12) # => 2017-07-01 10:12:00 -0700,  Time.now.zone => "PDT"
```

[When should use you use DateTime and when should you use Time?](https://ruby-doc.org/stdlib-2.3.0/libdoc/date/rdoc/DateTime.html) Use Time when your app is dealing with current dates and times (it has support for timezones - system/local and UTC). Time doesn't take into consideration calendar reform so use DateTime (or Date) if you need to deal with historical dates/times, however, UTC support is not great ( [ActiveSupport::TimeWithZone](http://api.rubyonrails.org/classes/ActiveSupport/TimeWithZone.html) has DateTime enhancements).

```ruby
shakespeare = DateTime.iso8601('1616-04-23', Date::ENGLAND) # => Tue, 23 Apr 1616 00:00:00 +0000
cervantes = DateTime.iso8601('1616-04-23', Date::ITALY) #=> Sat, 23 Apr 1616 00:00:00 +0000
shakespeare - cervantes # => (10/1) 10 day difference

# Date::ENGLAND The Julian day number of the day of calendar reform for England and her colonies.
# Date::GREGORIAN The Julian day number of the day of calendar reform for the proleptic Gregorian calendar
# Date::ITALY The Julian day number of the day of calendar reform for Italy and some catholic countries.
# Date::JULIAN The Julian day number of the day of calendar reform for the proleptic Julian calendar
```

```ruby
# NOW

Time.now
DateTime.now
Date.today # warning! uses the system's local time, not UTC.
Time.now.utc.to_date # better
Time.zone.today # RoR ActiveSupport::TimeWithZone

# CHECKS

Date.valid_date?(2001,2,29) # => false

# True if a Date, DateTime or Time object.
def date_or_time?(date)
  date.respond_to?(:month)
end

# PARSE

d1 = DateTime.strptime('07/06/2015', '%m/%d/%Y') # => <DateTime: 2015-07-06T00:00:00+00:00 ...>
Date.strptime('07/06/2015', '%m/%d/%Y') # => <Date: 2015-07-06 ...>
DateTime.strptime('bad', '%m/%d/%Y') #  ArgumentError: invalid date
DateTime.iso8601('2001-02-03T04:05:06.123456789+07:00') # => DateTime: 2001-02-03T04:05:06+07:00
Date.iso8601('2001-02-03') # => Date: 2001-02-03

d2 = DateTime.parse('2001-02-03T04:05:06.123456789+07:00') # => <DateTime: 2001-02-03T04:05:06+07:00 ...>
DateTime.parse('bad') # => ArgumentError: invalid date
Date.parse('2001-02-03T04:05:06.123456789+07:00') # => <Date: 2001-02-03 ...)

# TimeWithZone
Time.zone.parse("2012-5-30")

# DUP

dup = d1.dup

# UTC

t = Time.now # => 2017-07-20 15:09:54 -0700, t.zone => "PDT"
t.getgm # creates new Time object => 2017-07-20 22:09:54 UTC
t.utc # modifies in place, => 2017-07-20 22:09:54 UTC
d = DateTime.now # => DateTime: 2017-07-20T15:12:10-07:00
d.new_offset(0) # => DateTime: 2017-07-20T22:12:10+00:00, TimeWithZone -> DateTime.now.utc

# CONVERSION

Date.today.to_time
DateTime.now.to_time
Date.today.to_datetime
DateTime.now.new_offset(0).to_date
DateTime.parse(Time.now.to_s) # preserves time zone

# to string
DateTime.now.strftime('%m/%d/%Y %l:%M:%S %p %Z').squeeze(' ') # => "07/20/2017 4:02:02 PM -07:00"
DateTime.parse('2001-02-03T04:05:06.123456789+07:00').iso8601(2) # => "2001-02-03T04:05:06.12+07:00"
Date.today.iso8601 # => "2017-07-20"

# ZONES

Time.now.zone # => "PDT"
DateTime.now.zone # => "-07:00"
DateTime.now.new_offset('-09:00') # change the time zone

# list time zones...

include ActiveSupport
TimeZone.all

require 'tzinfo' # more lightweight
TZInfo::Timezone.all_country_zone_identifiers
TZInfo::Timezone.all_country_zones

# OPERATIONS

d_1 = DateTime.parse('2001-02-03T04:05:06.123456789+07:00')
d_2 = DateTime.parse('2001-02-02T04:05:02.123456789+07:00')
d1.to_time - d2.to_time  # 86404 seconds

# from http://jacopretorius.net/2013/12/convert-seconds-to-hoursminutesseconds-in-ruby.html
def seconds_to_time(seconds)
  [seconds / 3600, seconds / 60 % 60, seconds % 60].map { |t| t.to_s.rjust(2,'0') }.join(':')
end
seconds_to_time((d_1.to_time - d_2.to_time).to_i) # => "24:00:04"

d_1 > d_2 # true
d_1 < d_2 # false
d_1 + 1 # adds a day

# TimeWithZone
now = Time.zone.now
now + 24.hours
now - 3.days
distance_of_time_in_words(starting_time, ending_time, options = {include_seconds: true })

# NAVIGATING

d_3 = DateTime.parse('2001-02-03T04:05:06.123456789+07:00') # 2001-02-03T04:05:06+07:00
d_next_day = d_3.next_day # 2001-02-04T04:05:06+07:00
d_prev_day = d_3.prev_day # 2001-02-02T04:05:06+07:00
# prev_month, next_month, prev_year, next_year, monday?, tuesday?, etc.
```

**Javascript**

- https://lodash.com/docs/#isDate
- http://momentjs.com (Parse, validate, manipulate, and display dates and times in JavaScript) - with locales 64k, otherwise, 16k.

```javascript
// CHECKS

/* lodash has _.isDate(value), or this, courtesy of
 https://stackoverflow.com/questions/10589732/checking-if-a-date-is-valid-in-javascript
 */
Date.isDate = function(date) {
  return date instanceof Date && !isNaN(date.valueOf());
}

// PARSE

Date.parse('2017-07-12T19:40:10Z'); // 1499888410000  (use when you want an integer)
new Date('2017-07-12T19:40:10Z'); // Wed Jul 12 2017 12:40:10 GMT-0700 (PDT) (use when you want a Date object)
Date.parse('bad'); // NaN
new Date('bad'); // Invalid Date RangeError https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/Invalid_date

// DUP

let d1 = new Date('2017-07-12T19:40:10Z');
let d2 = new Date(d1);

// CONVERSION

new Date(Date.parse('2017-07-12T19:40:10Z'));  // => Wed Jul 12 2017 12:40:10 GMT-0700 (PDT)
new Date('2017-07-12T19:40:10Z').getTime(); // => 1499888410000, date to integer, or .valueOf();

// COMPARISON

let d1 = new Date('2017-07-12T19:40:10Z');
let d2 = new Date('2017-07-12T19:41:10Z');
let d3 = new Date('2017-07-12T19:41:10Z');
d1 > d2 // false
d1 == d3 // false
d1.getTime() === d3.getTime(); // true - convert to integer first

// ADDING TIME

/* Use moment.js or methods from
https://stackoverflow.com/questions/1197928/how-to-add-30-minutes-to-a-javascript-date-object */

Date.prototype.addSeconds = function(seconds) {
    this.setSeconds(this.getSeconds() + seconds);
    return this;
};

Date.prototype.addMinutes = function(minutes) {
    this.setMinutes(this.getMinutes() + minutes);
    return this;
};

Date.prototype.addHours = function(hours) {
    this.setHours(this.getHours() + hours);
    return this;
};

Date.prototype.addDays = function(days) {
    this.setDate(this.getDate() + days);
    return this;
};

Date.prototype.addWeeks = function(weeks) {
    this.addDays(weeks*7);
    return this;
};

Date.prototype.addMonths = function (months) {
    var dt = this.getDate();
    this.setMonth(this.getMonth() + months);
    var currDt = this.getDate();
    if (dt !== currDt) {this.addDays(-currDt); }
    return this;
};

// TO STRING, WITH TIME ZONE

new Date('2017-07-12T19:40:10Z').toLocaleDateString('en-US', {timeZone: 'America/Los_Angeles'}); // '7/12/2017'
new Date('2017-07-12T19:40:10Z').toLocaleDateString('en-US', {timeZone: 'America/Los_Angeles',  year: 'numeric', month: 'long', day: 'numeric', timeZoneName: 'short'}); // 'July 12, 2017, 12:40:10 PM PDT'

// MIN / MAX

let dates = [new Date('2017-07-12T19:40:10Z'),
new Date('2017-07-12T19:38:10Z'),
new Date('2017-07-12T19:45:10Z'),
new Date('2017-07-11T19:40:10Z')];

// if Date objects use below, if integers, just use Math.max/min.
Date.max = function(array) {
  if (array.length === 0) { return undefined; }
  const dates = dates.map(d => d.getTime());
  const max = Math.max(...dates);
  // or const max = Math.max.apply(null, d);
  return array[dates.indexOf(max)];
};

Date.min = function(array) {
  if (array.length === 0) { return undefined; }
  const dates = array.map(d => d.getTime());
  const max = Math.min(...dates);
  // or const max = Math.max.apply(null, d);
  return array[dates.indexOf(max)];
};
```

### String

- Ruby `gsub` is like Javascript's `replace` with global option.
- Ruby `slice` behaviour is different from Javascript's.
- Javascript regexes behave like Ruby's when the global flag is present.

**Ruby**

- Test regexes - (http://rubular.com)
- https://ruby-doc.org/core-2.4.0/Regexp.html

```ruby
# CAST

nil.to_s # => ""
[1,2,3].to_s # => "[1, 2, 3]"
{a: 1, b: 2}.to_s # => "{:a=>1, :b=>2}"

# TRANSFORM

'Blue Whale'.downcase # => "blue whale"
'Blue Whale'.upcase # => "BLUE WHALE"
s = '   a lot of    extra space   '
s.strip # => "a lot of    extra space"
s.squeeze(' ') # => " a lot of extra space "
s.strip.squeeze(' ') # => "a lot of extra space"
# note: gsub is global (g in gsub vs. sub) - Javascript replace is *not* by default
'What ho! What ho!'.gsub(/ho/i, 'ho-hum') # =>"What ho-hum! What ho-hum!"

# SPLIT AND SLICE

str = 'A string with    variable white  space'
str.split(/\s+/) # => ["A", "string", "with", "variable", "white", "space"]
'12345'.split('') # => ["1", "2", "3", "4", "5"]

# behaves like array slice
'Whoa now!'.slice(2) # => o
'Whoa now!'.slice(0, 2) # => "Wh"
'Whoa now!'.slice(-4, 3) # => "now"

# INCLUDE

str1 = 'A clear conscience is usually the sign of a bad memory.'
str1.include?('sign') # true
str1.upcase.include?('sign') # false - case sensitive!!!!

# REGEX

# modifiers - i(case) m(match multiple lines)

# $ captures return nil if no match
'202	DC Washington, D.C.' =~ /\A([0-9]+)\s+\S+\s+(.+)/ # 0
$1 # "202"  
$2 # "Washington, D.C."
$3 # nil

# named captures (example from Stack Overflow)
m = "555-333-7777".match(/(?<area>\d{3})-(?<city>\d{3})-(?<number>\d{4})/)
m # => #<MatchData "555-333-7777" area:"555" city:"333" number:"7777">
if (m) # can be nil if no match
  m[:area] # => "555"
  m[:city] # => "333"
end

# multiple captures
str = 'with 55 and 66 or 77 or 88'
match = str.scan(/\d{2}/) # => ["55", "66", "77", "88"]
```

**Javascript**

- **Beware**: String operations that should return a copy of a string may still retain a reference to the original string. [It depends on browser implementation](https://stackoverflow.com/questions/31712808/how-to-force-javascript-to-deep-copy-a-string).

```javascript
/* EQUALITY */

// its a primitive so this works...
a = 'abc';
b = 'abc';
a === b // true

/* CAST */

String('A string');
String(null) // => "null"
String([1,2,3]) // => "1,2,3"
String({a: 1, b: 2}) // "[object Object]"

/* TRANSFORMS */

'Blue Whale'.toLowerCase() // "blue whale"
'Blue Whale'.toUpperCase() // "BLUE WHALE"
'  Blue Whale   '.trim() // "Blue Whale"
'What ho! What ho!'.replace(/ho/i, 'ho-hum') // "What ho-hum! What ho!"
'What ho! What ho!'.replace(/ho/ig, 'ho-hum') // "What ho-hum! What ho-hum!" - NOTE: g flag!

/* SPLIT AND SLICE */

let str = 'A string with    variable white  space'; // cast if untrusted string
str.split(/\s+/) // => ['A', 'string', 'with', 'variable', 'white', 'space']
'12345'.split('') // => ["1", "2", "3", "4", "5"]
// could be implemented as...
String.prototype.toArray = function() {
  return this.split('');
}

let str1 = String(' foo, bar,see, saw  ');
str1.split(/\s*,\s*/).map((v) => v.trim())
// => ['foo', 'bar', 'see', 'saw']

'Whoa now!'.slice(2) // => "oa now!" Note: different from Ruby!
'Whoa now!'.slice(0, 2) // => "Wh"
'Whoa now!'.slice(-4) // => "now" Note: different from Ruby!
'Whoa now!'.slice(-4, -2) // => "no"

/* INCLUDE */

'Blue Whale'.includes('blue'); // false - case sensitive!
'Blue Whale'.toLowerCase().includes('blue'); // true

/* REGEX */

// modifiers - i(case) m(match multiple lines)

// get $ captures using regex.test(string)
let s = '202	DC Washington, D.C.';
let r = /^([0-9]+)\s+\S+\s+(.+)/g;
r.test(s); // => true
RegExp.$1; // 202
RegExp.$2; // Washington, D.C.
RegExp.$3; // undefined

/* multiple captures as an array - like Ruby scan but be sure to include g flag! */
let s = 'with 55 and 66 or 77 or 88';
s.match(/\d{2}/g); // => ["55", "66", "77", "88"]
```

### Array

There are differences in Ruby and Javascript behavior which are noted in the Javascript section. Be careful with return values in Javascript - it might return the index of elements, the element removed, or the array.

**Ruby**

https://ruby-doc.org/core-2.4.1/Array.html

```ruby
a = [1,2,3,4]
a1 = %w(albatross dog horse)

a.any? # => true
[].any? # => false
a.any? {|v| v > 5} # => false
a.count # => 4 (enumerator)
a.count {|v| v > 2} # => 2
a.length # => 4

# ADDING ELEMENTS

a.push(5,6) # => [1, 2, 3, 4, 5, 6] modifies array
a << 5 # => [1, 2, 3, 4, 5] modifies array
a.concat([7,8]) # => [1, 2, 3, 4, 7, 8] modifies array
a.unshift(-1,0) # => [-1, 0, 1, 2, 3, 4] modifies array
a + [9,10,11] # => [1, 2, 3, 4, 9, 10, 11] *new* array

# REMOVING ELEMENTS

# these modify the array

a.shift # => 1
a.shift(2) # => [1,2]  
a.pop # => 4
a.pop(2) # => [3, 4]
a.slice!(2) # => 3
a.slice!(0,2) # => [1, 2]
a.delete_if {|v| v >= 3 } # => [1, 2] modifies array
a.reject! {|v| v >= 3 } # => [1, 2] modifies array
[1, 2, 2, 3, 4, 5, 1].uniq  # => [1, 2, 3, 4, 5]
["a", nil, "b", nil, "c", nil].compact # => [ "a", "b", "c" ]

# TRANSFORM

# all methods have a ! method that modifies in place - NOTE - may return

a.map {|v| v*2} # => [2, 4, 6, 8]  
a.map! {|v| v*2} # => [2, 4, 6, 8]  
a1.sort {|v1, v2| v1.length <=> v2.length} # => ["dog", "horse", "albatross"]
a1.sort_by {|v| v.length} # => ["dog", "horse", "albatross"]
a.reverse # => [4, 3, 2, 1]
["a", "b", "c"].join(", ") # => "a, b, c"
a.reduce({}){|sum, v| sum[v] = nil; sum } # => {1=>nil, 2=>nil, 3=>nil, 4=>nil}
a.reduce(0){|sum, v| sum += v; sum } # => 10

# can break in reduce
(0..10).inject(true) do |sum, i|
  break unless sum    
  sum = i % 3 == 0
end

# HAS ELEMENT

a.include?(1) # true - javascript is includes
a.index(3) # 2 - javascript is indexOf

# FETCHING

a.first # => 1
a.first(2) # => [1,2]
a.last # => 4
a.last(2) # => [3,4]

a.slice(2) # => 3
a.slice(0,2) # => [1, 2]

a.find{|v| v > 2} # => 3  NOTE: returns first found value.
a.find{|v| v == 33} # => nil
a.select{|v| v.even? } # => [2, 4]
a.select{|v| v == 'b' } # => []
a.reject{|v| v.even? } # => [1,3]
a.reject{|v| v > 0 } # => []

a.min # => 1
a.max # => 4
a1.max_by { |x| x.length } # => "albatross"
a1.max_by(2) {|x| x.length } #=> ["albatross", "horse"]
```

**Javascript**

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array

Methods available by other libraries

- https://lodash.com/docs/#compact
- https://lodash.com/docs/#uniq, https://lodash.com/docs/#sortedUniq, https://lodash.com/docs/#sortedUniqBy

Note:

- .sort() is unstable so be sure to pass a comparer function to it (i.e., `.sort((a, b) => a - b)`).
- No min/max like Ruby Array.min/max - use `Math.min(...array)`/`Math.max(...array)` for numbers.

```javascript
let a = [1, 2, 3, 4];
let b = [7, 8, 9];

a.length; // => 4
Array.isArray(a);  // true

// CREATE

// closest thing to Ruby range?
Array.from({length: 5}, (v, i) => i); // [0, 1, 2, 3, 4]

// lodash _.range([start=0], end, [step=1])
_.range(10); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

// MAKE A COPY

a_copy = [...a]; // ES6
a_copy1 = Object.assign([], a); // ES6
a_copy2 = a.slice();

// ADDING ELEMENTS

a.push(5,6) // => 6 (length), a = [1, 2, 3, 4, 5, 6] modifies array
a.unshift(-2,-1,0) // => 7 (length), a = [-2, -1, 0, 1, 2, 3, 4] modifies array
a.concat([7,8]) // => [1, 2, 3, 4, 7, 8] NOTE: *new* array, unlike ruby!

// ruby concat equiv which modifies in place
Array.concat = function(array, array1) {
  return array1.forEach(v => array.push(v));
};

// a << 5 NOTE: Not in JS.
a + [9,10,11] // => "1,2,3,49,10,11" NOTE: Not like ruby! Its a string!

// REMOVING ELEMENTS

a.shift(); // => 1  modifies array note -> a.shift(2) not in JS
a.pop(); // => 4 modifies array - note -> a.pop(2) not in JS
a.slice(2); // => [3,4] - different from ruby!
a.slice(0,2); // => [1, 2]
a.splice(3, 1); // remove at index 3 => returns 4, a = [ 1, 2, 3 ]

/* lodash _.compact removes all falsy values including 0 and false.
   compact ruby equiv -> remove null, undefined and NaN.
   Returns new array.
*/
Array.prototype.compact = function() {
  return this.filter((e) => {
    return e!== null && e !== undefined && !Number.isNaN(e);
  });
};

/* lodash has a uniq, uniqBy, and uniqWith methods.
 https://stackoverflow.com/questions/1960473/unique-values-in-an-array
 Returns new array.
*/
Array.prototype.uniq = function() {
  // return [...new Set(this)]; ES6 solution
  let a = [];
  for (let i=0, l=this.length; i<l; i++)
      if (a.indexOf(this[i]) === -1)
          a.push(this[i]);
  return a;
};

// TRANSFORM

["a", "b", "c"].join(", ") // => "a, b, c"
["a", "b", "c"].map(e => e + '-1') // => [ 'a-1', 'b-1', 'c-1' ]
["a", "b", "c"].reverse() // => ["c", "b", "a"]

// NOTE: sort modifies in place
[2, 1.2, 5, 1.1].slice().sort((a, b) => a - b); // => [ 1.1, 1.2, 2, 5 ] - slice creates copy
["bar", "foo", "bet", "Foo"].sort((a, b) => a < b ? -1 : 1); // ["Foo", "bar", "bet", "foo"]
["bar", "foo", "bet", "Foo"]
  .sort((a, b) => a.toLowerCase() < b.toLowerCase() ? -1 : 1); // [ 'bar', 'bet', 'foo', 'Foo' ]
a.reverse //  => [4, 3, 2, 1] modifies in place!

a.reduce((sum, value) => {
  sum[value] = null;
  return sum; },
  {}); // => {1: null, 2: null, 3: null, 4: null}
a.reduce((sum, value) => { return sum + value; }, 0); // => 10

// HAS ELEMENT

a.includes(2); // true
a.indexOf(2); // 1
a.indexOf(5); // -1

// FETCHING

a.find(v => v % 2 == 0); // 2 NOTE: returns first value.
a.find(v => v > 33); // undefined (Ruby returns nil)
a.filter(v => v % 2 == 0); // => [ 2, 4 ] NOTE: multiple values - like Ruby .select
a.filter(v => v > 33); // [] (like Ruby select)

// see Date, Number sections for min/max methods.

// ITERATING

// if you want to short circuit by returning early...
[1, 2, 3].some(function(el) {
  console.log(el);
  return el === 2;
});
```

### Case/Switch Statement

Note: **Javascript falls through** to the next case without a `break` while Ruby and Elxir don't.

**Ruby**

- [How A Ruby Case Statement Works And What You Can Do With It](http://www.skorks.com/2009/08/how-a-ruby-case-statement-works-and-what-you-can-do-with-it/)

```ruby
letter = "C"
case letter
when "A", "B"
  puts "I'm A or B"
when "C", "D"
  puts "I'm C or D"
when "C", "E"
  puts "I'm C or E"
when "F"
  puts "I'm F"
else
  puts "I'm none of the above letters"
end # "I'm C or D"  (does not hit "I'm C or E" case)
```

**Javascript**

- Falls through to the next case once a match is made (see below example).
- Can't use `return` inside a case statement ('return' outside of function error).

```Javascript
let expr = 'Bananas';
switch (expr) {
  case 'Oranges':
    console.log('Oranges are $0.59 a pound.');
    break;
  case 'Apples':
    console.log('Apples are $0.32 a pound.');
    break;
  case 'Bananas':
    console.log('Bananas are $0.48 a pound.');
    // break;
  case 'Cherries':
    console.log('Cherries are $3.00 a pound.');
    break;
  case 'Papayas':
    console.log('Mangoes and papayas are $2.79 a pound.');
    break;
  default:
    console.log('Sorry, we are out of ' + expr + '.');
}
// =>  Bananas are $0.48 a pound. \n Cherries are $3.00 a pound.
```

**Elixir**

- In additions to the case statement, Elixir has the `cond` statement which checks multiple conditions and returns the first that evaluates to true.

```elixir
￼defmodule Foo do
  # _ is the default case.
  def print_integer(int) do
    case int do
      1 -> IO.puts("I'm one")
      2 -> IO.puts("I'm two")
      3 -> IO.puts("Hi, I'm three")
      _ -> IO.puts("No match!") # catch all
    end
  end

  # example with a guard clause
  def parse_file(filename) do
    case File.read(filename) do
      { :ok, content } when byte_size(content) > 10 -> "Content: (...)"
      { :ok, content } -> "Content: #{content}"
      { :error, type } -> "Error: #{type}"
    end
  end
end

# example of cond
defmodule Bar do
  def generation(age) do
    cond do
      age >= 18 && age <= 34 -> 'Millenial'
      age >= 30 && age <= 50 -> 'GenX'
      age >= 51 && age <= 69 -> 'Boomer'
      age >= 70 && age <= 87 -> 'Silent'
      true -> 'Something else'
    end
  end
end
```

### Math

**Ruby**

```ruby
rand(10...42) # random number between two integers
```

**Javascript**

```Javascript
Math.random(); // fraction, i.e., 0.725, 0.562)
Math.floor(Math.random()*100);  // integer between 1 and 100

// Random between two values.
Math.randomBetween = function(start, end) {
  return start + Math.floor(Math.random()*(end-start));
};
```


### Classes

**Ruby**

```ruby
module Foo

  def self.bar(instance_var)
    Bar.new(instance_var)
  end

  class Bar
    @class_instance_var = 2
    attr_accessor :instance_var

    def initialize(instance_var)
      @instance_var = instance_var || 'default'
    end

    def instance_method_1
      [
        "I'm an instance method",
        self.instance_var,
        instance_method_2,
        self.class.static_method_2,
        self.class.class_instance_var
      ]
    end

    def instance_method_2
      "I'm an instance method too"
    end

    # Class attributes and methods
    class << self
      attr_accessor :class_instance_var

      def static_method_1
        [
          "I'm a static method",
          class_instance_var,
          static_method_2
        ]
      end

      def static_method_2
        "I'm a static method too"
      end
    end

  end

  # Subclassing

  class Baz < Bar
    @class_instance_var = 3 # not inherited from parent so set
    attr_accessor :another_instance_var

    def initialize(var1, var2)
      super(var1)
      @another_instance_var = var2
    end

    # override instance method
    def instance_method_1
      super.push(self.another_instance_var)
    end
  end


end # module Foo

bar = Foo::Bar.new("bar")
p bar.instance_method_1
p Foo::Bar.static_method_1
p Foo.bar("xyz").instance_var
baz = Foo::Baz.new("a", "b")
p baz.instance_method_1
```

**Javascript**

```javascript
// Class with instance and class methods
class Rectangle {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
  /* instance method */
  getArea() {
    this.printSomething();
    // or Rectangle.calcArea(this.height, this.width);
    return this.constructor.calcArea(this.height, this.width);
  }
  printSomething() {
    console.log("I'm an instance method.");
  }
  /* class method */
  static calcArea(height, width) {
    this.printSomething();
    return height * width;
  }
  static printSomething() {
    console.log("I'm a static method.");
  }
}

const r = new Rectangle(5, 10);
console.log(r.width); // 10
console.log(r.getArea()); // 50
console.log(Rectangle.calcArea(3,5)); // 15

// Subclassing

class Square extends Rectangle {
  constructor(height) {
    super(height, height);
  }
  // redefine
  getArea() {
    console.log("subclass redefining this method");
    return super.getArea();
  }
}
const s = new Square(3);
console.log(s.width); // 3
console.log(s.getArea()); // 9 include extra console statement.
```

#### ES5

The constructor function.

```javascript
// Foo is namespace to avoid collisions
var Foo = Foo || {};

Foo.Rectangle = function(height, width) {
    this.height = height;
    this.width = width;
}
Foo.Rectangle.getArea = function(height, width) {
  return height * width;
}
Foo.Rectangle.prototype.getArea = function() {
  return Foo.Rectangle.getArea(this.height, this.width);
}

var r = new Foo.Rectangle(5, 10);
r.getArea(); // 50
```

#### Factory Functions

- https://www.youtube.com/watch?v=ImwrezYhw4w
- https://medium.com/javascript-scene/javascript-factory-functions-with-es6-4d224591a8b1

**Advantages**: This avoids issues with 'this' by not using `this` which is a banana peel waiting to be
stepped on. **Disadvantages**: Each instance re-creates methods, etc. v.s. sharing the prototype
so don't use this technique if creating many, many instances. Updating properties doesn't work.

```javascript
const dog = (name, age) => {
  // don't use this, use local variables
  const sound = 'woof';
  // closure provides access to local variables
  return {
    age: age,
    name: name,
    talk: function() {
      console.log(`I am ${name}. Hear me ${sound}!`);
    }
  }
}
const sniffles = dog('sniffles');
sniffles.talk(); // I am sniffles. Hear me woof!

const z = sniffles.talk;
z(); // I am sniffles. Hear me woof!

sniffles.name = 'spot';
sniffles.talk(); // (woops!) I am sniffles. Hear me woof!
```

### Reopen Classes/Prototype

**Ruby**

Classes are open in ruby. This allows you to add methods, redefine and extend existing classes. **Be careful!**

```ruby
class Foo
    def foo
       puts "foo"
     end
end

class Foo
    # add instance method
   def bar
      puts "bar"
   end
   # add class method
   class << self
     def baz
       puts "baz"
     end
   end
end

foo = Foo.new
foo.foo
foo.bar
Foo.baz
```

**Javascript**

Note: class declarations are not hoisted. The bodies of classes are executed in strict mode i.e.
constructor, static and prototype methods, getter and setter functions.

```javascript
class Dog {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  info() {
    console.log(`Dog ${this.name} is ${this.age} years old.`);
  }
}

// add instance method
Dog.prototype.setWalksPerDay = function(number) {
  this.walksPerDay = number;
  return this.walksPerDay;
}
// add static method
Dog.noises = function() {
  return ['bark', 'yip', 'howl'];
}
```

### Mixins

Live example: https://repl.it/JVaC/latest

**Ruby**

```ruby
module Foo
  def foo
    puts 'heyyyyoooo!'
  end
end

class Bar
  include Foo
end
Bar.new.foo # heyyyyoooo!

class Baz
  extend Foo
end
Baz.foo # heyyyyoooo!

module Foo
  # Callback invoked whenever the receiver is
  # included in another module or class.
  def self.included(base)
    base.extend(ClassMethods)
  end

  module ClassMethods
    def bar
      puts 'class method'
    end
  end

  def foo
    puts 'instance method'
  end
end

class Baz
  include Foo
end

class See
  include Foo

  def foo
    puts "not overridden by *including* Foo"
  end
end

class Saw
  prepend Foo

  def foo
    puts "overridden by *prepending* Foo"
  end
end

Baz.bar # class method
Baz.new.foo # instance method
See.new.foo # # not overridden
Saw.new.foo # # instance method
puts Baz.ancestors.inspect # [Baz, Foo, Object, ...]
puts See.ancestors.inspect # [See, Foo, Object, ...]
puts Saw.ancestors.inspect # [Foo, Saw, Object, ...]
```

**Javascript**

A mixin can be a regular object, a prototype, or a function. Object.assign() copies values of all enumerable own properties from one or more source objects to a target object and returns the target object (first arg).

Live example: https://repl.it/JV8V/latest

```javascript
class Foo {
  constructor(name) {
    this.name = name || 'unknown';
  }
  print() {
    return `My name is ${this.name}. I'm a Foo.`;
  }
}

const AgeMixin = {
  setAge(age) {
    this.age = age;
    return this;
  }
};
AgeMixin.about = function() {
  return "I'm a mixin";
};

const HeightMixin = {
  setHeight(height) {
    this.height = height;
    return this;
  }
};
HeightMixin.notes = function() {
  return "Some notes";
};

const addMixins = function(klass, ...mixins) {
  Object.assign(klass.prototype, ...mixins);
  return Object.assign(klass, ...mixins);
}

/* Add the mixins */
addMixins(Foo, AgeMixin, HeightMixin);

let f = new Foo('Spot');
f.setAge(4);
console.log(f.print()); // My name is Spot. I'm a Foo.
console.log(f.age); // 4
console.log(Foo.about()); // I'm a mixin
console.log(Foo.notes()); // Some notes
```

### This/Self

**Ruby**

- self -> refers to current execution context
- In a class definition, it refers to the class. In instance methods, it refers to the instance.

```ruby
class A
  # self == A
  puts "self is #{self}"

  # Open up self's singleton class so methods can be defined for the current self
  # object (which inside a class or module body is the class or module itself).
  class << self
    # self == Class:A
    puts "self in class << self is #{self}"
    def foo
      # self == A
      puts "self in class method foo #{self}"
    end
  end

  def bar
    # self == instance of A
    puts "self if instance method bar #{self}"
  end
end
```

**Javascript**

When a function executes, it gets the 'this' property -— a variable with the value of the object that **invokes** the function **where 'this' is used**. In **strict mode**, 'this' holds the value of undefined in global functions and in anonymous functions that are not bound to any object.

```javascript
// no use strict
var firstName = "John";
var lastName = "Doe";
​
function fullName() {
  // "this" inside this function will have the value of the window object​
  // because the showFullName() function is defined in the global scope,
  // just like the firstName and lastName​
  console.log(this.firstName + " " + this.lastName);
}
fullName(); // prints John Doe

/* if "use strict"; then => TypeError: undefined is not an object (evaluating 'this.firstName') */
```

`this` can be forced with `Function.prototype.bind()`, `Function.prototype.apply()` and `Function.prototype.call()`.

```html
<a href="#" id="link1">Link with no binding</a><br>
<a href="#" id="link2">Link with binding outside class</a><br>
<a href="#" id="link3">Link with binding in class</a><br>
<p>Look at console for results.</p>
<script>
    class Person {
      constructor(first, last) {
        this.first = first;
        this.last = last;
        // this == Person object because its invoked by person object.
      }
      fullName() {
        // this == Person object because its invoked by person object.
        `${this.first} ${this.last}`;
      }
      clickHandler(event) {
        if (this instanceof Person) console.log(this.fullName());
        if (event && event.target) console.log(event.target.nodeName);
        console.log('this', this);
      }
      setupEventListeners() {
        /* by default this is link3 which is the trigger but it's overridden here by binding
        this to the Person object. */
        document.getElementById('link3').addEventListener('click', this.clickHandler.bind(this));
      }
    }
    let p = new Person('Jane', 'Doe');
    document.getElementById('link1').addEventListener('click', p.clickHandler); // this == #link1 element
    document.getElementById('link2').addEventListener('click', p.clickHandler.bind(p)); // this == p
    p.setupEventListeners(); // this == p
    p.clickHandler(); // this == p
</script>
```

### Closures

A closure is a first-class function that has the lexical environment within which it was declared.

NOTE: Closures store **references** to the outer function’s variables, **not the values themselves**. So it's possible for the outer variables to change before the closure is called.

**Ruby**

- Note: blocks can't be assigned to variables.
- `&proc` converts a proc to a block. `[1,2,3].map(&:to_s)` symbol has `to_proc` method which is converted to a block with `&`.
- `&block` converts a block to a proc.
- proc/lambda differences:
  - `return` called in `proc` returns from its enclosing block/method; doesn't check args.
  - `return` called in `lambda` returns from the lambda; checks args.

Difference between method and proc: a method object is "bound" to an object so that self points to that object when you call the method, and a Proc doesn't have that behavior; self depends on the context in which the Proc was created/called (from [SO](https://stackoverflow.com/questions/27329256/what-is-the-difference-between-a-method-and-a-proc-object)).

```ruby
 # block, can't be assigned to a variable
[1,2,3].each {|x| puts x*2}
# pass block as arg
def execute(&block)
  begin
    block.call # &block converts block to a proc which has a call method
  rescue => ex
    "log error #{ex} somewhere"
  end  
end
execute { 1/0 } # => "log error divided by 0 somewhere"

def foo
  yield if block_given?
  puts 'done'
end
foo { puts 'hey' } # => hey\n done

# procs don't check args
proc = Proc.new {|x| puts x}
proc.call('foo') # => prints foo
proc.call => prints nil

# lambda checks args
l = lamdba {|x, y| puts "#{x} #{y}"}
# l = -> (x,y){puts "#{x} #{y}"} or stabby lambda
l.call('foo') # => wrong number of arguments
l.call('foo', 'bar') # => foo bar

# pass a method as a block, but better to use closures
def foo(arg)
  "foo #{arg}"
end
[1,2,3].map(&method(:foo)) # => ["foo 1", "foo 2", "foo 3"]

# Example - callback
def calculate(val, on_success, on_failure)
   begin
       v = val * 5
       on_success.call(v)
    rescue => ex
       on_failure.call(ex)
    end
end

# Example - proc as argument
def do_calculation
  now = Time.now # outer variable
  success = -> (val) {puts "success. store in database. notify websockets. #{val} #{now}"}
  failed = -> (error) { puts "failed. log somewhere. raise specific error. #{error} #{now}"}
  calculate(5, success, failed)
end

do_calculation

# Example - inner proc
def save_person(first, last)
  full_name = "#{first} #{last}"
  Proc.new { puts "saved to database #{full_name}"  }
end
p = save_person('Jane', 'Doe')
# do stuff
p.call(); # => saved to database Jane Doe
```

**Javascript**

https://javascriptweblog.wordpress.com/2010/10/25/understanding-javascript-closures/
http://ryanmorr.com/understanding-scope-and-context-in-javascript/

All functions in JavaScript form closures. A closure is the combination of a function and the lexical environment within which that function was declared.

A closure is an inner function that has access to the outer (enclosing) function’s variables—scope chain (3 scope chains):
  1. its own scope (variables defined between its curly brackets)
  2. outer function’s variables
  3. global variables ([from javascriptissexy.com])(http://javascriptissexy.com/understand-javascript-closures-with-ease/)


```javascript
var nameCount = 1; // global scope
function logName(first, last){
  let fullName = `${first} ${last}`; // outer function var
  return function(){  // inner function
    nameCount += 1;
    console.log(`Full name is ${fullName}. Name count: ${nameCount}.`)
  }
}

let log = logName('Jane', 'Doe');
nameCount = 5; // different than when closure was created.
log(); // Full name is Jane Doe. Name count: 6.
```

### Benchmark

**Ruby**

- http://rubylearning.com/blog/2013/06/19/how-do-i-benchmark-ruby-code/
- https://ruby-doc.org/stdlib-2.4.1/libdoc/benchmark/rdoc/Benchmark.html

```ruby
require 'benchmark'

array = Array(1..10_000_000)

# 7 is label width. Label = reverse and reverse!
# do side-by-side comparisons
result = Benchmark.bmbm(7) do |bm|
  bm.report('reverse') do
    array.dup.reverse
  end
  bm.report('reverse!') do
    array.dup.reverse!
  end
end
```

**Javascript**

- https://jsperf.com/
- https://benchmarkjs.com

```javascript
// Example at https://repl.it/JXRz/6
const Perf = {
  median: function(sequence) {
    sequence.sort();
    let len = sequence.length;
    if (len % 2 === 0) {
       return (sequence[len / 2 - 1] + sequence[len / 2]) / 2;
    } else {
      return sequence[Math.floor(len / 2)];
    }
  },
  mean: function(sequence) {
    let sum = sequence.reduce((acc, v) => acc + v, 0);
    return (sum / sequence.length);
  },
  execute: function(times, func, calc) {
    let acc = [];

    for (let i = 0; i < times; i++) {
      let t0 = performance.now();
      let result = func.call();
      let t1 = performance.now();
      let time = (t1 - t0);
      acc.push(time);
    }
    return calc ? calc(acc) : acc;
  }
}

let times = Perf.execute(11, function() {
  for (let i = 0; i < 1000000; i++) {
    // just wasting time
  }
});

console.log(times.sort());
let mean = Perf.mean(times);
console.log('(Mean) It took ' + mean.toFixed(4) + ' ms');

let median = Perf.median(times);
console.log('(Median) It took ' + median.toFixed(4) + ' ms');
```

### View callstack

- From https://stackoverflow.com/questions/11122233/get-current-stack-trace-in-ruby-without-raising-an-exception

```ruby
# /tmp/caller.rb

def foo
  puts caller # Kernel#caller returns an array of strings
end

def bar
  foo
end

def baz
  bar
end

baz
Output:

caller.rb:8:in `bar'
caller.rb:12:in `baz'
caller.rb:15:in `<main>'
```

**Javascript**

- From https://til.hashrocket.com/posts/478143b559-print-call-stack-on-javascript

```javascript
console.log(new Error().stack);

// Example from link above

function firstFunction() {
    secondFunction();
}
function secondFunction() {
    thridFunction();
}
function thridFunction() {
    console.log(new Error().stack);
}
firstFunction();

//=> Error
//    at thridFunction (<anonymous>:2:17)
//    at secondFunction (<anonymous>:5:5)
//    at firstFunction (<anonymous>:8:5)
//    at <anonymous>:10:1
```