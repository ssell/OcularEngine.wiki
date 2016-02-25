Below is a program that explores so nifty template functionality (namely using specific template implementations for different types of objects). Unfortunately, it doesn't fully work due to the `void_cast` failing on trivials with size > `sizeof(void*)`. Alas.

    #include <iostream>
    #include <type_traits>
    #include <limits>

    template<typename T>
    union VoidCast_Internal
    {
        T var;
        void* ptr;
    };

    template<typename T>
    static typename std::enable_if<std::is_trivial<T>::value, T>::type void_cast(void* val)
    {
        union VoidCast_Internal<T> vcintern;
        vcintern.ptr = val;

        return vcintern.var;
    }

    template<typename T>
    static typename std::enable_if<std::is_trivial<T>::value, void*>::type void_cast(T const& t)
    {
        union VoidCast_Internal<T> vcintern;
        vcintern.var = t;

        return vcintern.ptr;
    }

    template<typename T>
    static typename std::enable_if<!std::is_trivial<T>::value, T>::type void_cast(void* val) 
    {
        // Potentially undefined behavior (if sizeof(T) != data size in void*)
        // But unions only allow trivial members, so no other option
        return *(T*)(val);
    }

    template<typename T>
    static typename std::enable_if<!std::is_trivial<T>::value, void*>::type void_cast(T const& t) 
    {
        // Potentially undefined behavior (if sizeof(T) != data size in void*)
        // But unions only allow trivial members, so no other option
        return (void*)(&t);
    }

    class Foo
    {
    public:

        Foo() : value(9) { }
        ~Foo() { }

        int value;

    protected:

    private:
    };


    int main(int argc, char** argv)
    {
        float a = 5.0f;
        float b = 3.0f;

        void* vp = void_cast<float>(a);

        b = void_cast<float>(vp);

        std::cout << b << std::endl;

        //--------------------------------------------------------------------

        Foo* fooA = new Foo();
        Foo* fooB = nullptr;

        fooA->value = 6;

        vp = void_cast<Foo*>(fooA);

        if(vp)
        {
            fooB = void_cast<Foo*>(vp);

            if(fooB)
            {
                std::cout << fooB->value << std::endl;
            }
        }

        delete fooA;

        //--------------------------------------------------------------------

        Foo fooC;
        Foo fooD;

        fooC.value = 8;

        vp = void_cast<Foo>(fooC);
        fooD = void_cast<Foo>(vp);

        std::cout << fooD.value << std::endl;

        //--------------------------------------------------------------------

        double da = 13.37;
        double db = 10.00;

        vp = void_cast<double>(da);
        db = void_cast<double>(vp);

        std::cout << db << std::endl;

        return 0;
    }