There are times when the Ocular Engine must create special instances, variables, etc. for internal use. One such is example is during automatic class registration to managers.

During these occasions, the Ocular Engine will begin the name of such objects with

    OCULAR_RESERVED_

For example, with the `ResourceLoaderRegistrar`, there is the following macro definition:

    #define OCULAR_REGISTER_RESOURCE_LOADER(T) Ocular::Core::ResourceLoaderRegistrar<T> OCULAR_RESERVED_RegisterResourceLoader();

Under no circumstances should any object beginning with `OCULAR_RESERVED_` be invoked, referenced, etc. by the user.