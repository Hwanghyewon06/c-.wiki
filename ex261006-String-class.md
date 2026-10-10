```
#include <iostream>
#include <string>

class String {
    string* s
public:
    String(const char* s = "")
    {
        data = new string[strlen(s) + 1];
        strcpy(data, s);
    }
    String(const String& arg)
    {
        data = new string[strlen(arg.s) + 1];
        strcpy(data, arg.s);
    }
    ~String
    {
        delete[] data;
    }
    void SetX(const String* s)
    {
        
        
    }
	
	void append(const string* s) 
	{
	    
	    
	}
	const string* c_str() { return ""; }

};
using namespace std;

int main()
{
	string s1("Hello");
	// string s1 = "Hello";


	cout << s1.c_str() << endl;
	s1.at(0) = 'Z'; // s1[0] = 'Z';
	cout << s1.c_str() << endl;
	s1.append ("!");
	cout << s1 << endl;

	string s2 = s1;
	s1.at(0) = 'K';
	cout << s1 << endl;
	cout << s2.c_str() << endl;

}

```