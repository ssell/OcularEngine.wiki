### Overview

This article details when to use the `const` keyword when developing the Ocular API. Some general rules to follow are:

* Do not `const` rvalues (parameters or returns)
* Do `const` any pointer or reference that should not be modified
* Do `const` any public method that will not modify internal state
* When reading method signatures with multiple `const` keywords, always read from right-to-left

Highlighting the last rule:

    //  #1      #2             #3      #4      #5
    int const * const Foo(int const * const&) const;

    // 5: The entire function is const
    // 4: The pointer to the left is const 
    // 3: The int to the left is const
    // 2: The pointer to the left is const 
    // 1: The int to the left is const

### Usage

#### Methods

A method should be made `const` if it does not, or should not, modify any of the internal variables of the class. Common examples of these are getter methods.

Example:

    class Foo
    {
    public:

        int getValue() const
        {
            return m_Value;
        }

    protected:

    private:

        int m_Value;
    };

#### Parameters

If a parameter is a pointer or a reference, and should not be modified, then it should be made `const`.

Example:

    void doNotModify(Foo const& bar);

If the parameter is intended to be modified, or it is a pass-by-value, then it should _not_ be `const`.

Example:

    void updateThis(Foo& bar);
    void doSomething(Foo bar);

#### Return Values

If the return value is a pointer or reference, and it should not be modified, then return it as a `const`.

Example:

    const Foo* const justLookDontTouch();
    Foo const * const justLookDontTouch();  // Equivalent

Else if the return is just a r-value, or a pointer intended to be modified, then it should _not_ be `const`.

Example:

    Foo  getAFoo();
    Foo* getAFoo();