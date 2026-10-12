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
    String(const char& arg)
    {
        data = new string[strlen(arg.s) + 1];
        strcpy(data, arg.s);
    }
    ~String
    {
        delete[] data;
    }
	
    void append(const char* s) 
    {
	s += "!";     // O - string 은 가능
	cout << s1 << endl;   
	    
    }
    void c_str(const char* s) 
    {
	    s1[0] = 'Z';
	    
    }
    char& (int idx)
    {
       return data[idx];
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
/*
#include <iostream>
#include <cstring>
#include <string>

class String {
    String* s;
public:
    String(const String* s = const char[1])
    {
        at = new string[strlen(s) + 1];
        strcpy(data, s);
    }
    String(const String& arg)
    {
        at = new String[strlen(arg.s) + 1];
        strcpy(data, arg.s);
    }
    ~String()
    {
        delete[] at;
    }
    void append(const char* s) 
    {
	int tlength = tlength + (Size_type)strlen(s);   // 합친 길이
	char* t = new char[tlength + 1];               // 1. 더 큰 메모리를 새로 잡고
	strcpy_s(t, length + 1, buf);                  // 2. 기존 내용을 옮겨 담고
	strcat_s(t, tlength + 1, s);                   // 3. 새 내용을 이어 붙인다

	delete[] buf;                                  // 4. 예전 메모리 해제
	buf = t;                                       // 5. 새 메모리로 교체
	length = tlength;
    }
	
	void at(const char* s) 
	{
	delete[] buf;                     // 1. 기존 메모리 해제

	length = (size_t)strlen(s);    // 2. 새 길이 계산
	buf = new char[length + 1];       // 3. 새 메모리 확보
	strcpy_s(buf, length + 1, s);     // 4. 복사
    }
	
	const String* c_str() { return ""; }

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

}*/

```