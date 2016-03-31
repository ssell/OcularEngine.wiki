#include <iostream>
    #include <type_traits>
    #include <string>

    #include "header.hpp"

    class Resource
    {
    public:

        std::string name;

    protected:

    private:
    };

    struct Var
    {
        void* data;
    };

    //------------------------------------------------------------------------------------------

    int main(int argc, char** argv)
    {
        Resource* resA = new Resource();
        resA->name = "Test";

        Resource* resB = new Resource();
        resB->name = "Hello";
        
        std::cout << resA->name << std::endl;

        //--------------------------------------------------------------------

        Var var;
        var.data = &resA;

        // Mock convert

        Resource** temp = (Resource**)(var.data);
        *temp = resB;

        // Print
        
        std::cout << resA->name << std::endl;
        
        //--------------------------------------------------------------------
        
        delete resA;
        delete resB;

        return 0;
    }