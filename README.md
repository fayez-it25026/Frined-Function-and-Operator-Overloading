# Friend Function and Operator Overloading in C++
 
A small guide with five runnable programs. It explains how a class can let one outside function use its private data, and how to make your own classes work with operators like `+`, `*` and `<<`.
 
## What you will learn
 
After reading this you should be able to:
 
- Say why a class would make a function its friend.
- Tell a friend function apart from a member function.
- Overload arithmetic, stream and comparison operators for your own class.
- Decide when an operator should be a member and when it should be a friend.
- Keep each operator doing what people expect it to do.
 
## 1. Friend function
 
A class hides its data with `private`. A **friend function** is a normal function, outside the class, that the class has allowed to look inside. The class gives the permission by writing `friend` in its own body. The function itself is written outside like any other function.
 
```cpp
class Account {
private:
    double balance;
public:
    Account(double b) : balance(b) {}
    friend void printStatement(const Account& acc);   // permission
};
 
void printStatement(const Account& acc) {              // normal function
    std::cout << acc.balance << '\n';
}
```
 
![Only the friend can reach the private data](figures/friend-access.png)
 
### Things to remember
 
- Call it like a normal function: `printStatement(a)`, not `a.printStatement()`.
- It has no `this` pointer, so the object comes in as a parameter.
- The class decides who its friends are. A function cannot make itself a friend.
- A whole class can be a friend too: `friend class Librarian;`.
- Friendship is not mutual, not inherited and not transitive.
- Every friend weakens data hiding a little, so keep the list short.
 
![What friendship does not do](figures/friendship-rules.png)
 
## 2. Operator overloading
 
Operator overloading gives an existing operator a meaning for your own class. The symbol, precedence and number of operands stay the same. Only what it does for your type is new. An operator is really a function named `operator` plus the symbol, for example `operator+`.
 
```cpp
Money total = price + tax;        // easy to read
Money total = price.add(tax);     // same idea, more to type
```
 
Two ways to write it:
 
```cpp
// member
class Type {
public:
    Type operator+(const Type& other) const;
};
 
// non-member, friend if it needs private data
class Type {
    friend Type operator+(const Type& left, const Type& right);
};
```
 
For the member version the compiler turns `a + b` into `a.operator+(b)`. For the non-member version it becomes `operator+(a, b)`.
 
![How the compiler reads a + b](figures/how-a-plus-b-is-read.png)
 
## 3. Friends and operators together
 
Friend operators exist because of the **left operand**.
 
**The left side is not your class.** `pen * 5` can be a member, because `pen` is on the left. But `5 * pen` starts with an `int`, and an `int` has no members you can add. You need a non-member `operator*(int, const Money&)`, and a friend if it reads private data.
 
![Why 5 * pen needs a non-member](figures/why-5-times-pen-needs-friend.png)
 
**Stream operators.** In `cout << student` the left side is `cout`, an `ostream`. You cannot add a member to it, so `operator<<` must be a non-member. Make it a friend so it can read the private fields, and return the stream by reference so output can be chained.
 
```cpp
friend std::ostream& operator<<(std::ostream& out, const Student& s);
```
 
![Returning the stream allows chaining](figures/chained-output.png)
 
## 4. Examples
 
| File | Shows |
| --- | --- |
| `examples/01_friend_function.cpp` | basic friend function |
| `examples/02_friend_class.cpp` | friend class (`Book` and `Librarian`) |
| `examples/03_member_operator_plus.cpp` | `+` as a member function |
| `examples/04_friend_operator_multiply.cpp` | `*` as a friend, so `5 * pen` works |
| `examples/05_stream_operators.cpp` | `<<` and `>>` as friends |
 
### Build and run
 
```bash
g++ -std=c++17 -Wall -Wextra -pedantic examples/01_friend_function.cpp -o demo
./demo
```
 
Change the file name to run another one. On Windows run `demo.exe`. Example 05 reads input, so type `Nabil 101 3.75` when asked.
 
| Example | Output |
| --- | --- |
| 01 | `Owner   : Rafi` and `Balance : 25000 BDT` |
| 02 | `Issued: Data Structures`, `Data Structures is already issued`, `Returned: Data Structures`, `Issued: Data Structures` |
| 03 | `4 + 6i` |
| 04 | `60 taka` twice |
| 05 | `Nabil (Roll 101) CGPA: 3.75` |
 
## 5. Rules and limits
 
- Only existing operators can be overloaded. You cannot invent `**`.
- Precedence, associativity and operand count cannot change.
- At least one operand must be a user-defined type.
- These cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof`.
- These must be members: `=`, `[]`, `()`, `->`.
- Overloaded `&&` and `||` lose short-circuiting, so avoid them.
- Keep the normal meaning. A `+` that subtracts will confuse everyone.
- Take big objects by `const` reference.
- A `friend` line gives access only. It does not make the function a member.
 
## 6. Member or friend?
 
| Point | Member operator | Friend / non-member operator |
| --- | --- | --- |
| Written | inside the class | outside, with `friend` inside if needed |
| Binary operator parameters | one (left side is the object) | two |
| Left operand | must be the class | any type, like `int` or `ostream` |
| `cout << obj` | not possible | the normal way |
| `5 * obj` | not possible | works |
 
Rule of thumb: operators that change the left object (`+=`, `++`, `=`) are usually members. Operators that make a new value or compare (`+`, `==`, `<<`) are usually non-members.
 
## References
 
- cppreference, Friend declaration: https://en.cppreference.com/w/cpp/language/friend
- cppreference, Operator overloading: https://en.cppreference.com/w/cpp/language/operators
- ISO C++ FAQ, Friends: https://isocpp.org/wiki/faq/friends
- ISO C++ FAQ, Operator overloading: https://isocpp.org/wiki/faq/operator-overloading
 
