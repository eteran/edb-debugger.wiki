When working in a group environment, it is important to have a consistent style. Here are some general guide lines. Since the style has evolved over time, there are violations in the current code base. We will try to make things more consistent over time.

## C++ Version

edb is built using C++11. Any feature which is well supported by gcc, clang and VC++ is fair game.

## Tabs

Tabs have a size of `4` spaces. As a general rule of thumb, tabs are used for indenting, spaces are used for alignment. In simple terms, a tab may be preceded by either nothing or a tab.

## Braces

It is preferred to always use braces. The only exception is for conditionals that are so simple that they can go on the same line, and have no else clause. The "One True Brace" style is used, braces are not cause for a newline. Here's some examples:

    void myFunction() {
        if(cond) {
            // some code
        }

        if(cond2) x = 10;
    }



## Namespaces

Use anonymous namespaces for `private` `static` data and functions. Namespaces should not be cause for an indent.

## Constants

For macros use `ALL_UPPER_CASE` names with underscores separating words. For non macros use `CamelCase`. When possible, prefer non-macros.

## Classes

* Classes should be named using `CamelCase`. Additionally, Acronyms should not be all caps. For example, the class `Http` instead of `HTTP`.

* The order of accessibility types is `public`, `protected`, `private`. But feel free to use several of each to divide up things logically.

## Class Member Variables

* member variables should have a `_` suffix so they are easily distinguishable from other variables. This has the additional benefit of avoid variable shadowing and almost all need to use `this->` explicitly.

## Variable scope

* Limit the scope of variables as much as possible. When appropriate, create/initialize/test in one condition. This has the benefit of being more terse while being easier to read. Additionally, it prevents using the variable outside of the test as it will be limited to the conditional. This is especially useful for `dynamic_cast`

        // GOOD
        if(T *p = func()) {
            // code that uses p
        }

        // BAD
        T *p = func();
        if(p) {
            // code that uses p
        }

## Examples

	// MyClass.h
	class MyClass {
	public:
		MyClass();
		~MyClass();

	public:
		void some_method();

	private:
		int value_;
	};

---

	// MyClass.cpp
	#define MY_MACRO 42
	namespace {
	const int TheMeaningOfEverything = 42;
	}

	MyClass::MyClass() : value_(TheMeaningOfEverything) {
	}

	MyClass::~MyClass() {
	}

	void MyClass::some_method() {
		switch(value_) {
		case 1:
			std::cout << "Hello World\n";
			break;
		default:
			std::cout << "Another Value\n";
			break;
		}
	}