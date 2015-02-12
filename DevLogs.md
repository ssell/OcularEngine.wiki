DevLogs cover any weird, difficult, obscure, etc. issues or ideas that have been encountered during development. These are recorded to help with solving them, or similar problems, in the future.

## DevLog 0001

When using `shared_ptr`s, attention must be given that the smart pointer does not prematurely destroy it's referenced object.

This issue was encountered in an early implementation of the `EventManager`. 

The deconstructor of the `PriorityList` that managed event listeners would create a run-time crash. This is because a raw pointer was provided to the manager (in the form of a `this`), then this raw was converted to a smart shared pointer. At time of deconstruction, the shared pointer incorrectly deleted the raw pointer. This caused the following crash:

    Debug Assertion Failed!
    
    Program: ...\projects\vs2013\OcularTest\..\..\..\bin\Debug\OcularTest.exe
    File: f:\dd\vctools\crt\crtw32\misc\dbgdel.cpp
    Line: 52
    
    Expression: _BLOCK_TYPE_IS_VALID(pHead->nBlockUse)

A minimal reconstruction of this crash:

    class Foo
    {
    public:

        Foo() {}

        ~Foo() {}
    };

    class Bar
    {
    public:

        Bar() {}

        ~Bar() {}

        void add(Foo* foo, unsigned index)
        {
            m_Array[index] = std::shared_ptr<Foo>(foo);
        }

        void add(std::shared_ptr<Foo> foo, unsigned index)
        {
            m_Array[index] = foo;
        }

        std::shared_ptr<Foo> m_Array[5] = {};
    };


    int main(int argc, char** argv)
    {
        Foo* original = new Foo();

        {
            Bar bar;
            bar.add(original, 0);
        }

        delete original;
    }

In general, any error containing 

    Expression: _BLOCK_TYPE_IS_VALID(pHead->nBlockUse) 

is referring to a double deletion.

## DevLog 0002

If you experience the following "Internal Compiler Error":

![](http://i.imgur.com/TrOX1qR.png)

    1>c:\ocularengine\ocularcore\include\utilities\structures\prioritylist.hpp(371): fatal error C1001: An internal error has occurred in the compiler.
    1>  (compiler file 'f:\dd\vctools\compiler\cxxfe\sl\p1\c\convert.cpp', line 9609)
    1>   To work around this problem, try simplifying or changing the program near the locations listed above.
    1>  Please choose the Technical Support command on the Visual C++ 
    1>   Help menu, or open the Technical Support help file for more information
    1>          c:\ocularengine\ocularcore\include\utilities\structures\prioritylist.hpp(49) : while compiling class template member function 'Ocular::Utils::PriorityList<Ocular::Core::AEventListener *,256>::PriorityList(void)'
    1>          c:\ocularengine\ocularcore\src\events\eventmanager.cpp(31) : see reference to function template instantiation 'Ocular::Utils::PriorityList<Ocular::Core::AEventListener *,256>::PriorityList(void)' being compiled
    1>          c:\ocularengine\ocularcore\include\events\eventmanager.hpp(65) : see reference to class template instantiation 'Ocular::Utils::PriorityList<Ocular::Core::AEventListener *,256>' being compiled
    1>  AEvent.cpp
    1>c1xx : fatal error C1001: An internal error has occurred in the compiler.
    1>  (compiler file 'msc1.cpp', line 1325)
    1>   To work around this problem, try simplifying or changing the program near the locations listed above.
    1>  Please choose the Technical Support command on the Visual C++ 

Then you need to update your Visual Studio 2013. Upgrading from `Update 2 RC` to `Update 4 RC` resolved the issue for myself.