# Ruby notes
##### Things I learned about Ruby

## String

You can use `%()` to make a string.

    >> %(some string)
    => "some string"


## Fixnum


## Array

You can use `%w()` to make an array of strings

    >> %w(1 two 3 four)
    => ["1", "two", "3", "four"]

## Enumerable

## Range


## Object

`.equal?` is meant to compare objects identity, with full equality in
that it is the exact same object.  This is done by comparing the
object id.  It is not meant to be overwritten or redefined.  We need to
be able to rely that the behavior does not change.

Equality in other less -exacting- terms can be redefined.  This includes
the methods `:==` and `:===`

    >> 1.equal?(1) # Always the same object_id even among different architectures
    => true
    >> (1.0).equal?(1.0)  # same object id so same object
    => true

    >> 'This string'.equal?('This string')
    => false

    >> a = 'This string'
    >> b = 'This string'
    >> a == b  # equal in "content" or appearance is identical
    => true
    >> a.equal? b  # Not the same object
    => false
    >> a << '!'
    >> b == 'This string!'
    => false

    >> a = b = 'This string'
    >> c = a
    >> b << '!' # This modifies b in place, it modifies the object.
    >> a.equal?(b) # B is the same object as A and the same object was modified
    => true
    >> c.equal?(a)
    => true


    >> a = 'Audi' # Son of Byford, Brother of Al
    >> b = 'Audi' # Bad as his Mamma, Run's his pal
    >> c = b
    >> def legal_name_change(person)
          person << ' Now known as something else'
          end
    >> legal_name_change(a)
    >> a == c
    => false
