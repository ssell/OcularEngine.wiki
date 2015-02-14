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

**ProductRegister.hpp**

    template<class T>
    class ProductRegister
    {
    public:

        ProductRegister()
        {
            T t = new T();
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

    #define REGISTER_PRODUCT(T) ProductRegister<T> __RegisteredProduct;

Using the power of templates, we can attempt to add an object of any class to the manager. Let's carry on quickly to using this new template class before explaining why this is so crucial.

**ProductOne.hpp**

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

