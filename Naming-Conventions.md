## Files

Files, in general, should contain information of only a single class. Therefor, the file's name should match that of the class. The exception is with abstract classes where the `A` should not be included in the file name.

In addition, C++ header files are to use the `.hpp` and the source files use `.cpp`.

Example:

**SomeClass.hpp**

    class ASomeClass
    {

    };

If the file does not contain a specific class, then the name should clearly illustrate what is inside.

## Namespaces

A namespace should use pascal-case:

    namespace Ocular
    {
        namespace Core
        {

        }
    }

## Classes and Structs

The name of a `class` or `struct` should use pascal-case. Example:

    class SomeClass;

Abstract classes should be appended by `A`:

    class ASomeClass;

## Functions and Methods

Standalone (and static) functions should use pascal-case. Example:

    namespace Math
    {
        template<typename T>
        static T Clamp(T const value, T const lower, T const upper);
    }

Methods should use camel-case:

    class SomeClass
    {
    public:

        void doSomething();
    };

## Variables

Public member variables should use camel-case, while private member variables should use pascal-case and be appended by `m_`. Private member pointers should be appended by `m_p`. 

    class SomeClass
    {
    public:

        float length;

    private:

        int  m_RealLength;
        int* m_pLengthPointer;
    };
 