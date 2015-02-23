## Overview

Encapsulation and moddability are two important concepts when designing an API. We want to allow for the ability to easily add new features with minimal, or even no, impact on any existing systems. A popular technique is to create a manager style class which other classes register with.

This is effective and allows for other authors to easily add new functionality. Unfortunately naive implementations force the new author to manually register and expose the new class to the manager. This may be acceptable if said author has full source-code access, but what if they are working with a library? They then have no way of extending the functionality available. This can cause APIs to stagnate and see fewer users, and no one wants to see all of their hard work go unused.

So what is the solution? Self-registering classes. These automatically register themselves with the manager object, and the best part is that the manager does not need to have any knowledge of the registrant. 

## Design

A self-registering system can be broken into the following components.

### Manager

This is the class that needs to know about the registrant. These typically are based around a container or map. The user provides some form of identifier (integer UID, string, etc.) and is returned the associated registered object.

### Registrant

This is the class that the manager tracks and will be either invoked for or returned to the user.

### Registrar 

This is a simple class that exists solely to handle the registering of a class with the manager.

## Implementation

The following C++ example implementation demonstrates how you may create your own self-registering system.

### Product

**IProduct.hpp**

    class IProduct
    {
    public:

        virtual std::string GetMessage() = 0;

    protected:

    private:
    }

Very basic and generic interface.

### Manager

**ProductManager.hpp**

    #include "IProduct.hpp"

    class ProductManager
    {
    public:

        static ProductManager& Get()
        {
            static ProductManager instance;
            return instance;
        }

        void AddProduct(std::shared_ptr<IProduct> product)
        {
            m_StoredProducts.push_back(product);
        }

        unsigned GetNumProducts()
        {
            return static_cast<unsigned>(m_StoredProducts.size());
        }

    protected:

    private:

        std::list<std::shared_ptr<IProduct>> m_StoredProducts;
    };

A very simple singleton implementation of a 'Product' manager. New products can be added and the user can query the number of products registered with it.

### The Magic

What do we have so far? A very basic product and manager. 

So now what?

Here we begin using the power of C++ templates to handle the class registering.

**ProductRegistrar.hpp**

    #include "IProduct.hpp"

    template<class T>
    class ProductRegistrar
    {
    public:

        ProductRegistrar()
        {
            T* t = new T();
            IProduct* product = dynamic_cast<IProduct*>(t);

            if(product != nullptr)
            {
                ProductManager::Get().AddProduct(std::shared_ptr<IProduct>(product));
            }
            else
            {
                delete t;
                t = nullptr;
            }
        }

    protected:

    private:
    };

    #define REGISTER_PRODUCT(T) ProductRegistrar<T> __RegisteredProduct;

Using the power of templates, we can attempt to add an object of any class to the manager. Let's carry on quickly to using this new template class before explaining why this is so crucial.

**ProductOne.hpp**

    #include "IProduct.hpp"

    class ProductOne : public IProduct
    {
    public:

        ProductOne();
        ~ProductOne();

        virtual std::string GetMessage();

    protected:

    private:
    }

**ProductOne.cpp**

    #include "ProductOne.hpp"
    #include "ProductRegistrar.hpp"

    REGISTER_PRODUCT(ProductOne)

    ProductOne::ProductOne()
    {
        // ...
    }

    ProductOne::~ProductOne()
    {
        // ...
    }

    std::string ProductOne::GetMessage()
    {
        // ...
    }

Here we have an implementation of our `IProduct` class. If you look at the source file, we do not care at all about the actual inner-workings of `ProductOne`. This is in contrast to some other methods of class registering that may require the class to register with the manager in it's constructor or some other initialization step.

Simply invoking the `REGISTER_PRODUCT` macro adds a new `ProductOne` instance to the manager. Nothing else needs to be done.

Other registering techniques require some parent header that explicitly registers each class with the manager. This works until a developer adds a new product but forgets to update the parent header. Or a user wishes to add additional functionality but does not have access to the header. Or some other situation where poor encapsulation prevents expansion of the system.

## In Action

Using the above source examples, we can construct a very simple program that shows self-registration in action.

### main.cpp

    #include "ProductManager.hpp"
    #include <iostream>

    void main(int argc, char** argv)
    {
        unsigned numProducts = ProductMananger::Get().GetNumProducts();
        std::cout << "Number of registered products: " << numProducts << std::endl;
    }

### Output

    Number of registered products: 1

And voilà! No need for some giant parent header, or manual registration, or anything else. Simply run the program and the products are automatically registered with the manager.

### Uses

While very effective at what it does, the above technique of registration does have some downfalls. Chief among these is that it is only suitable for situations where only a single instance of a class is desired.

An example of this situation is a resource system. This system naturally requires a manager to determine when to load/unload a resource. It can also use specialized resource loaders that each handle a specific type of resource.

Only one of each of these loaders will be necessary. It is also not practicable to manually register these loader classes. So for this, self-registration is perfect.

But, if we have a manager that can have multiple instances of the same object (for example an event distributor that relays messages to listeners), then other techniques will be required.