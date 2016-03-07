### General

In order for a variable to be visible by the editor, and for it to be saved to and/or loaded from disc, then a class must inherit from `ObjectIO`. By default, numerous core classes already inherit from `ObjectIO`, including:

* `SceneObject`
* `ARenderable`
* `ARoutine`
* `Transform`

Once your class derives from `ObjectIO`, numerous methods and members are inherited. Of primary interest are the `onSave` and `onLoad` methods, as well as the `OCULAR_EXPOSE` macro.

### Exposing Variables

To expose any trivial variables, one must simply call `OCULAR_EXPOSE(x)` where `x` is the variable you wish exposed. This call must be made before any arbitrary `onLoad` or `onSave` invocations, so ideally it should be placed in the constructor(s). If the variable is trivial, then nothing else needs to be done as the `ObjectIO` implementation of the save and load methods will handle these automatically (see [`is_trivial`](http://www.cplusplus.com/reference/type_traits/is_trivial/) for what defines a trivial type).

If the variable is not trivial, then it must also inherit from `ObjectIO` or it must be directly transformable to and from a string (see Ocular::Utils::String). Aside from that, once again it will be automatically saved and loaded.

Example:

    class MyRoutine : public ARoutine
    {
    public:

        MyRoutine();
        virtual ~MyRoutine();

        float someFloat;

    protected:

        Matrix4x4 m_SomeMatrix;

    private:

        Transform m_SomeTransform;
    };

    MyRoutine::MyRoutine()
        : ARoutine()
    {
        OCULAR_EXPOSE(someFloat);          // float is a trivial type
        OCULAR_EXPOSE(m_SomeMatrix);       // Matrix4x4 can be converted directly to a string
        OCULAR_EXPOSE(m_SomeTransform);    // Transform inherits from ObjectIO
    }

In general, if there is a valid `Ocular::Utils::TypeName<T>::name` for the type or it inherits from `ObjectIO`, then it may be exposed. In order to expose custom types, see the **Exposing Custom Types** section.

### Exposing Pointers

### Exposing Custom Types