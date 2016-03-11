### Overview

The Ocular Engine sometimes requires a generic way to convert to and from strings. This need arises in numerous locations, but most-often during saving and loading of various objects and resources. As there is no native way to perform this task for any arbitrary primitive or data type, the `String` utility class was created. While certain methods of this class are static (such as `IsEqual`, `ToLower`, etc.), the functions related to conversions are not. Fortunately, the Engine maintains an instance accessible via `OcularString`. 

There exists two different variants of the `toString` and `fromString` methods: one for use when the conversion type is available, and one in which only the most generic of information is provided (via `std::string` and `void*`). Most use cases employ the former of these.

Examples of the former:

    std::string str;

    float floatA = 13.37f;
    float floatB = 5.0f;

    str = OcularString->toString<float>(floatA);       // str == "13.37"
    floatB = OcularString->fromString<float>(str);     // floatB == 13.37

    Vector3f vectorA(1.0f, 2.0f, 3.0f);
    Vector3f vectorB(5.0f, 5.0f, 5.0f);

    str = OcularString->toString<Vector3f>(vectorA);   // str == "1.0 2.0 3.0"
    vectorB = OcularString->fromString<Vector3f>(str); // vectorB = (1.0f, 2.0f, 3.0f)

Examples of the latter:

    void foo(void* data)
    {
        std::string str = OcularString->toString(TypeName<float>::name, data);
    }

    void bar(std::string const& str)
    {
        void* value = nullptr;

        if(OcularString->fromString(TypeName<float>::name, str, value))
        {
            float converted = void_cast<float>(value);
        }
    }

While the above examples are contrived, the very generic conversions are a vital part of `SceneObjectLoader` and `ObjectIO`'s implementation of `onLoad` and `onSave`.

### Registering Custom Conversions

While there already exists conversions for all primitive types, and most relevant Ocular classes, one may find they need to convert a custom type to/from strings using the String utility class. A common example of this need is when one wants to be able to save and load their custom types as part of a SceneObject.

In order to support a custom type, there are three registration steps that must occur:

1. Type Registration
2. To String Registration
3. From String Registration

#### Type Registration

First one must register the type so that it can queried via the `TypeName` helper utility.

To do so, simply call 

    OCULAR_REGISTER_TYPE(CustomType);

or 

    OCULAR_REGISTER_TYPE_CUSTOM(CustomType, "CustomName");

in the type's header.

For example, Ocular already performs (among numerous other registrations):

    OCULAR_REGISTER_TYPE(float);
    OCULAR_REGISTER_TYPE_CUSTOM(Ocular::Math::Matrix3x3, "Matrix3x3");

In order to ensure that your type was registered correctly, make sure the following compiles and outputs the expected result:

    std::cout << Utils::TypeName<CustomType>::name << std::endl;

Example:

    #include "Utilities/Types.hpp"

    // ...

    std::cout << Ocular::Utils::TypeName<float>::name << std::endl;
    std::cout << Ocular::Utils::TypeName<Ocular::Math::Matrix3x3>::name << std::endl;

    // Outputs:
    //    float
    //    Matrix3x3

#### To String Registration

The simplest way to register a to-string conversion for your type is with the `OCULAR_REGISTER_TO_STRING` and `OCULAR_TO_STRING_LAMBDA` macros. For example:

    OCULAR_REGISTER_TO_STRING(CustomType, OCULAR_TO_STRING_LAMBDA
    {
        std::string result;
        CustomType* instance = void_cast<CustomType*>(raw);

        // ... perform instance to result conversion

        return result;
    });

As the `registerToString` method expects a `std::function<std::string(void*)>`, then the lambda provided by `OCULAR_TO_STRING_LAMBDA` is defined as:

    [](void* raw)->std::string

So one must first convert the `void* raw` into your desired type (internally Ocular uses the `void_cast` helper utility), and then convert that type into it's string representation.

The macros may be found at `Core/Utilities/StringRegistrar.hpp`. They should also be called in the global space (outside of a function). For example, Ocular tends to use them as follows:

    #include "ExampleType.hpp"
    #include "Utilities/StringRegistrar.hpp"
    #include "OcularEngine.hpp"

    OCULAR_REGISTER_TO_STRING(ExampleType, OCULAR_TO_STRING_LAMBDA
    {
         // ... 
    }

    ExampleType::ExampleType()
    {
        // ...
    }

    ExampleType::~ExampleType()
    {
        // ...
    }

    // ... etc.

#### From String Registration

Registering from-string conversions follows nearly identically to that of to-string conversions. The only difference is that the `OCULAR_REGISTER_FROM_STRING` and `OCULAR_FROM_STRING_LAMBDA` macros are used instead. Example:

    OCULAR_REGISTER_FROM_STRING(CustomType, OCULAR_FROM_STRING_LAMBDA
    {
        if(raw)
        {
            CustomType* result = void_cast<CustomType*>(raw);

            // ... perform string conversion

        }
    });

Where `OCULAR_FROM_STRING_LAMBDA` is defined as:

    [](std::string const& str, void* raw)->void