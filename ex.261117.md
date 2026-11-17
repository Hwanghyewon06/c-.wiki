```
#include <iostream>
#include <string>
using namespace std;
int g = 10;
int fvalue()
{
	return g;
}
int& fRef() // const 사용불가
{
	return g;
}
int* fPointer()
{
	return &g;
}

int main()
{
	//fvalue() = 100;
	//*fPointer() = 100;
	fRef() = 100;
	cout << g << endl;

}
#include <iostream>
#include <string>
using namespace std;
int g = 10;
int fvalue()
{
	return g;
}
int fRef()
{
	return g;
}
int* fPointer()
{
	return &g;
}

int main()
{
	//fvalue() = 100;
	fPointer()
	cout << g << endl;

}
 
//#include <iostream>
//#include <string>
//using namespace std;
//int g= 10;
//int fvalue()
//{
//	return g;
//}
//int fRef()
//{
//	return g;
//}
//int* fPointer()
//{
//	return &g;
//}
//
//int main()
//{
//	cout << fvalue() << endl;
//	cout << fRef() << endl;
//	cout << *fPointer() << endl;
//
//}
////container 집합 
//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	int& operator[](int idx)
// {
//		if (idx == 0)
//			return x;
//		else if (idx == 1)
//			return y;
//		else
//			throw "알수 없는 예외(정수 0,1만 가능) ";
//
//	}
//};
//int main()
//{
//	string s("Hello");
//	Point p1(2, 3), p2(4, 5), p3, p4;
//
//	p1[0] = 100;
//	cout << p1[0] << endl;
//	cout << p1[1] << endl;
//	s[0] = 'z';
//	cout << s << endl;
//
//}


// p1(1,3) p1[0] x, p1.x
// 
//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	int operator[](int idx) const
//	{
//		if (idx == 0)
//			return x;
//		else if (idx == 1)
//			return y;
//		else
//			throw "알수 없는 예외(정수 0,1만 가능) ";
//
//	}
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5), p3, p4;
//	cout << p1[0] << endl;
//	cout << p1[1] << endl;
//
//}

//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	const Point& operator + (const Point& arg) const
//	{
//
//		return Point(this->x + arg.x, this->y + arg.y);
//	}
//	const Point& operator - (const Point& arg) const
//	{
//
//		return Point(this->x - arg.x, this->y - arg.y);
//	}
//	const Point& operator +=(const Point& arg)
//	{
//		x += arg.x;
//		y += arg.y;
//		return *this;
//
//
//	}
//	const Point& operator =(const Point& arg)
//	{
//		cout << "operator: " << endl;
//		x = arg.x;
//		y = arg.y;
//		return *this;
//
//
//	}
//	const Point& operator++()
//	{
//		++x; ++y;
//		return *this;
//	}
//	const Point operator++(int )
//	{
//		Point pt = *this;
//		x++; y++;
//		return pt;
//	}
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5), p3, p4;
//
//
//	p2 =++p1;
//	p1.Print(); //2,3
//	p2.Print(); // 3,4
//
//	p2 =p1++;
//	p1.Print(); // 3, 4 
//	p2.Print(); // 2,3
//
//}

//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	const Point& operator + (const Point& arg) const
//	{
//
//		return Point(this->x + arg.x, this->y + arg.y);
//	}
//	const Point& operator - (const Point& arg) const
//	{
//
//		return Point(this->x - arg.x, this->y - arg.y);
//	}
//	const Point& operator +=(const Point& arg)
//	{
//		x += arg.x;
//		y += arg.y;
//		return *this;
//
//
//	}
//	const Point& operator =(const Point& arg)
//	{
//		cout << "operator: "<< endl;		
//		x = arg.x;
//		y = arg.y;
//		return *this;
//
//
//	}
//
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5), p3, p4;
//
//	p4 = p3 = p1;
//
//
//	p1.Print();
//	p3.Print();
//	p4.Print();
//
//
//
//}

//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	const Point& operator + (const Point& arg) const
//	{
//
//		return Point(this->x + arg.x, this->y + arg.y);
//	}
//	const Point& operator - (const Point& arg) const
//	{
//
//		return Point(this->x - arg.x, this->y - arg.y);
//	}
//	const Point& operator +=(const Point& arg) 
//	{
//		x += arg.x;
//		y += arg.y;
//		return *this;
//
//
//	}
//
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5);
//	
//	Point p3 = p1 += p2;
//	
//
//
//	p1.Print();
//
//
//}

//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) :x(x), y(y)
//	{
//
//	}
//	void Print() const
//	{
//		cout << x << ',' << y << endl;
//
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	const Point& operator + (const Point& arg) const
//	{
//
//		return Point(this->x + arg.x, this->y + arg.y);
//	}
//	const Point& operator - (const Point& arg) const
//	{
//
//		return Point(this->x - arg.x, this->y - arg.y);
//	}
//	void operator +=(const Point& arg) // void operator const 불가 this 변경가능하기 때문에
//	{
//		x += arg.x;
//		y+= arg.y;
//
//
//	}
//
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5);
//	//Point p3= p1 + p2;
//	//Point p3 = p1.operator + (p2);
//	p1 += p2;
//	//p1.operator += (p2);
//
//
//	p1.Print();
//	
//
//}

//#include <iostream>
//#include <string>
//using namespace std;
//class Point
//{
//	 int x, y;
//public:
//		Point(int x = 0, int y = 0) :x(x), y(y)
//		{
//
//		}
//		void Print() const
//			{
//				cout << x << ',' << y << endl;
//
//			}
//		int Getx() const{return x;}
//		int Gety() const { return y; }
//		const Point& operator + (const Point& arg) const
//		{
//			
//			return Point(this ->x + arg.x, this ->y+arg.y);
//		}
//		const Point& operator - (const Point& arg) const
//		{
//
//			return Point(this->x - arg.x, this->y - arg.y);
//		}
//
//};
//int main()
//{
//	Point p1(2, 3), p2(4, 5);
//	//Point p3= p1 + p2;
//	
//	//Point p3 = p1.operator + (p2);
//
//	Point p3 = p1 - p2;
//
//
//	p1.Print();
//	p3.Print();
//
//}
/*string a("123"), b("45");
	cout << a + b << endl;
	cout << a[0] << endl;
	cout << a [1] << endl;

	a += b;
	cout << a << endl;*/

//단일 상속 부모 1개, 다중 상속 부모 2개 이상
//#include <iostream>
//#include <vector>
//#include <string>
//using namespace std;
////class IPoints
////{
////public:
////	virtual int GetPoint() const = 0;
////};
//struct IPoints
//{
//	virtual int GetPoint() const = 0;
//};
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) : x(x), y(y)
//	{
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	void Print() const {
//		cout << "(" << x << "," << y << ")" << endl;
//	}
//};
//class Shape
//{
//protected:
//	string id;
//public:
//	Shape(const string& id) : id(id) // <-시험 문제!!!!
//	{
//	}
//
//	virtual ~Shape() {}
//	virtual void Draw() const = 0;
//};
//class Rectangle : public Shape, public IPoints// 부모 클래스 사용 shape
//{
//	string id;
//	int x, y;
//	int width;
//	int height;
//public:
//	Rectangle(const string& id, int x = 0, int y = 0, int w = 0, int h = 0) : Shape(id), x(x), y(y), width(w), height(h)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Rect" << id << "-" << x << "," << y << "," << width << ',' << height << endl;
//	}
//	int GetPoint() const {
//		return 4;
//	}
//};
//class Circle : public Shape
//{
//	string id;
//	int x, y;
//	int radius;
//public:
//	Circle(const string& id, int x = 0, int y = 0, int r = 0) : Shape(id), x(x), y(y), radius(r)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Circle:" << id << "-" << x << "," << y << "," << radius << endl;
//	}
//
//};
//class Polygon : public Shape, public IPoints
//{
//	vector<Point>ptList;
//public:
//	Polygon(const string& id, const Point arr[], int size) : Shape(id)
//	{
//		for (int i = 0; i < size; ++i)
//		{
//			ptList.push_back(arr[i]);
//		}
//	}
//	void Draw() const
//	{
//		cout << " Polygon: ";
//		for (int i = 0; i < ptList.size(); ++i)
//		{
//			ptList[i].Print();
//			cout << "";
//		}
//		cout << endl;
//	}
//	int GetPoint() const {
//		return ptList.size();
//	}
//};
//class Fork : public IPoints{
//	public:
//		int GetPoint() const
//		{
//			return 4;
//		}
//};
//int main()
//{
//
//	Shape* s1 = new Rectangle("r1", 0, 0, 100, 50);
//	Shape* s2 = new Circle("c1", 150, 100, 50);
//	Point parr[3] = { Point(1,1), Point(1,1) ,Point(1,1) };
//	Shape* s3 = new Polygon("poly1", parr, 3);
//	s1->Draw();
//	cout << "points:" << ((Rectangle*)s1)->GetPoint() << endl;
//	s2->Draw();
//	s3->Draw();
//	cout << "points:" << ((Polygon*)s3)->GetPoint() << endl;
//
//	Fork* pf = new Fork();
//	IPoints* ip[3] = { (Rectangle*)s1, (Polygon*)s3, pf };
//	for (int i = 0; i < 3; ++i)
//		cout << "IPoints :" << ip[i]->GetPoint() << endl;
//	delete s1; // 정적
//	delete s2; // 정적
//	delete s3; // 정적
//	delete pf;
//
//}


//#include <iostream>
//#include <vector>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) : x(x), y(y)
//	{
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	void Print() const {
//		cout << "(" << x << "," << y << ")" << endl;
//	}
//};
//class Shape
//{
//protected:
//	string id;
//public:
//	Shape(const string& id) : id(id) // <-시험 문제!!!!
//	{
//	}
//
//	virtual ~Shape() {}
//	virtual void Draw() const = 0;
//};
//class Rectangle : public Shape// 부모 클래스 사용 shape
//{
//	string id;
//	int x, y;
//	int width;
//	int height;
//public:
//	Rectangle(const string& id, int x = 0, int y = 0, int w = 0, int h = 0) : Shape(id), x(x), y(y), width(w), height(h)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Rect" << id << "-" << x << "," << y << "," << width << ',' << height << endl;
//	}
//	int GetPoint() const {
//		return 4;
//	}
//};
//class Circle : public Shape
//{
//	string id;
//	int x, y;
//	int radius;
//public:
//	Circle(const string& id, int x = 0, int y = 0, int r = 0) : Shape(id), x(x), y(y), radius(r)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Circle:" << id << "-" << x << "," << y << "," << radius << endl;
//	}
//	
//};
//class Polygon : public Shape
//{
//	vector<Point>ptList;
//public:
//	Polygon(const string& id, const Point arr[], int size) : Shape(id)
//	{
//		for (int i = 0; i < size; ++i)
//		{
//			ptList.push_back(arr[i]);
//		}
//	}
//	void Draw() const
//	{
//		cout << " Polygon: ";
//		for (int i = 0; i < ptList.size(); ++i)
//		{
//			ptList[i].Print();
//			cout << "";
//		}
//		cout << endl;
//	}
//	int GetPoint() const {
//		return ptList.size();
//	}
//};
//int main()
//{
//
//	Shape* s1 = new Rectangle("r1", 0, 0, 100, 50);
//	Shape* s2 = new Circle("c1", 150, 100, 50);
//	Point parr[3] = { Point(1,1), Point(1,1) ,Point(1,1) };
//	Shape* s3 = new Polygon("poly1", parr, 3);
//	s1->Draw();
//	cout << "points:" << ((Rectangle*)s1)->GetPoint() << endl; //다운캐스팅
//	s2->Draw();
//	s3->Draw();
//	cout << "points:" << ((Polygon*)s3)->GetPoint() << endl; // 다운캐스팅
//
//
//	delete s1; // 정적
//	delete s2; // 정적
//	delete s3; // 정적
//
//}


//// 순수 가상 함수 1개이상 클래스
////인터페이스 내부 객체 서버 약속 (함수) 클라이언트 외부 
//#include <iostream>
//#include <vector>
//#include <string>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
//	Point(int x = 0, int y = 0) : x(x), y(y)
//	{
//	}
//	int Getx() const { return x; }
//	int Gety() const { return y; }
//	void Print() const {
//		cout << "(" << x << "," << y << ")" << endl;
//	}
//};
//class Shape
//{
//protected:
//	string id;
//public:
//	Shape(const string& id) : id(id) // <-시험 문제!!!!
//	{
//	}
//
//	virtual ~Shape() {}
//	virtual void Draw() const = 0;
//};
//class Rectangle : public Shape// 부모 클래스 사용 shape
//{
//	string id;
//	int x, y;
//	int width;
//	int height;
//public:
//	Rectangle(const string& id, int x = 0, int y = 0, int w = 0, int h = 0) : Shape(id), x(x), y(y), width(w), height(h)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Rect" << id << "-" << x << "," << y << "," << width << ',' << height << endl;
//	}
//};
//class Circle : public Shape
//{
//	string id;
//	int x, y;
//	int radius;
//public:
//	Circle(const string& id, int x = 0, int y = 0, int r = 0) : Shape(id), x(x), y(y), radius(r)
//	{
//	}
//
//	void Draw() const
//	{
//		cout << "Circle:" << id << "-" << x << "," << y << "," << radius << endl;
//	}
//};
//class Polygon : public Shape
//{
//	vector<Point>ptList;
//public:
//	Polygon(const string& id, const Point arr[], int size) : Shape(id)
//	{
//		for (int i = 0; i < size; ++i)
//		{
//			ptList.push_back(arr[i]);
//		}
//	}
//	void Draw() const
//	{
//		cout << " Polygon: ";
//		for (int i = 0; i < ptList.size(); ++i)
//		{
//			ptList[i].Print();
//			cout << "";
//		}
//		cout << endl;
//	}
//};
//int main()
//{
//
//	Shape* s1 = new Rectangle("r1", 0, 0, 100, 50);
//	s1->Draw();
//	Shape* s2 = new Circle("c1", 150, 100, 50);
//	s2->Draw();
//	Point parr[3] = { Point(1,1), Point(1,1) ,Point(1,1) };
//	Shape* s3 = new Polygon("poly1", parr, 3);
//	s3->Draw();
//
//	delete s1; // 정적
//	delete s2; // 정적
//	delete s3; // 정적
//
//}

//#include <iostream>
//#include <vector>
//using namespace std;
//class Point
//{
//	int x, y;
//public:
// Point(int x= 0, int y =0): x(x), y(y)
// {}
// int Getx() const { return x;}
// int Getx() const { return x;}
// void Print() const {cout << "(" << x << "," << y << ")" << endl;
//int main()
//{
//	vector<int> v;
//	v.push_back(Point(1,2));
//	v.push_back(Point(5, 5));
//	v.push_back(Point(54, 22));
//	v.push_back(Point(12, 12));
//	v.push_back(Point(32, 26));
//
//	for (int i = 0; i < v.size(); ++i)
//	{
//		V[i].Print();
//		cout << "";
//
//	}
//	cout << endl;
//}

///*#include <iostream>
//using namespace std;
//class Shape
//{
//protected:
//	string id;
//public:
//	Shape(const string& id) : id(id) // <-시험 문제!!!!
//	{
//		cout << "Shape()" << endl;
//	}
//	virtual ~Shape() 
//	{
//		cout << "~Shape()" << endl;
//	}
//	virtual void Draw() const = 0;
//};
//class Rectangle : public Shape// 부모 클래스 사용 shape
//{
//	string id;
//	int x, y;
//	int width;
//	int height;
//public:
//	Rectangle(const string& id, int x = 0, int y = 0, int w = 0, int h = 0) : Shape(id), x(x), y(y), width(w), height(h)
//	{
//		cout << "Rectangle()" << endl;
//	}
//	~Rectangle()
//	{
//		cout << "~Rectangle()" << endl;
//	}
//	void Draw() const
//	{
//		cout << "Rect" << id << "-" << x << "," << y << "," << width << ',' << height << endl;
//	}
//};
//class Circle : public Shape
//{
//	string id;
//	int x, y;
//	int radius;
//public:
//	Circle(const string& id, int x = 0, int y = 0, int r = 0) : Shape(id), x(x), y(y), radius(r)
//	{
//		cout << "Circle()" << endl;
//	}
//	~Circle()
//	{
//		cout << "~Circle()" << endl;
//
//	}
//	void Draw() const
//	{
//		cout << "Circle:" << id << "-" << x << "," << y << "," << radius << endl;
//	}
//};
//int main()
//{
//
//	Shape* s1 = new Rectangle("r1", 0, 0, 100, 50);
//	s1->Draw();
//	Shape* s2 = new Circle("c1", 150, 100, 50);
//	s2->Draw();
//	delete s1; // 정적
//	delete s2; // 정적
//}*/
//
```