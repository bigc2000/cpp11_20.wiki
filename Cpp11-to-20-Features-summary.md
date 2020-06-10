cpp11_20 
## 11: final & override

<table>
<th><tr><td>C++0x</td><td>cpp 11</td></tr></th>
<tbody>
<tr>
<td></td>
<td>
同java的@override和final功能
<pre>
struct Printable {
  virtual std::string toString() = 0;
  virtual void print() = 0;
};

struct A :public Printable {
  virtual void print() final override {
  }
  virtual std::string toString() override {
    return "A object";
  }
};
struct B : public A {
  virtual void print();//error
  virtual std::string toString();//ok
};
</pre>
</td>
</tr>
<tr>
<td>右值引用&& 左值，右值，左值引用，左值const引用,const 左值
左值：即可以和合法取地址（&）

</td>
<td>
限定强弱关系，
const 左值引用，可以绑定到临时变量，右值上。 const A &a = foo();
c17中引入glvalue (“generalized” lvalue)；a prvalue (“pure” rvalue)；an xvalue (an “eXpiring” value) ；
an lvalue is a glvalue that is not an xvalue;
an rvalue  is a prvalue or an xvalue.
</td>
</tr>
<tr>
<td>构造函数，copy构造；
forward 和move
move语义和完美转发
</td>
<td>

std::move(arg) 并不移动任何东西，而是决定使用何种构造函数
std::forward(arg) 
forward对左值和右值都定义了函数；用于实现完美转发，即左值还是左值，右值还是右值（不同与move，move会强制转为右值，但const T&类型，是不能通过move为右值的）
lvalue (1)	
template <class T> T&& forward (typename remove_reference<T>::type& arg) noexcept;
rvalue (2)	
template <class T> T&& forward (typename remove_reference<T>::type&& arg) noexcept;
只要arg不是左值引用，都转换为右值引用；如果arg左值引用，那么不变
 具体实现都是：
static_cast<decltype(arg)&&>(arg)
<pre>
完美转发与move区别
struct A {
    A(int&& n) { std::cout << "rvalue overload, n=" << n << "\n"; }
    A(const int& n)  { std::cout << "lvalue overload, n=" << n << "\n"; } //必须带const 修饰
};
 
class B {
public:
    template<class T1, class T2, class T3>
    B(T1&& t1, T2&& t2, T3&& t3) :
        a1_{std::forward<T1>(t1)},
        a2_{std::forward<T2>(t2)},
        a3_{std::forward<T3>(t3)}
    {
    }

private:
    A a1_, a2_, a3_;
};
 
template<class T, class U>
std::unique_ptr<T> make_unique1(U&& u)
{
    return std::unique_ptr<T>(new T(std::forward<U>(u)));
}
 
template<class T, class... U>
std::unique_ptr<T> make_unique2(U&&... u)
{
    return std::unique_ptr<T>(new T(std::forward<U>(u)...));
}

template<class T, class... U>
std::unique_ptr<T> make_unique3(U&&... u)
{
  return std::unique_ptr<T>(new T(std::move(u)...));
}
int main(int argc, char*argv[])
{
  auto p1 = make_unique1<A>(2); // rvalue
  int i = 1;
  auto p2 = make_unique1<A>(i); // lvalue

  std::cout << "B\n";
  auto t = make_unique2<B>(2, i, 3);
  const int &j = 2;
  const int &k = 3;
  int&& a = std::move(i);
  make_unique2<B>( i,j,k);
  std::cout << "std::move" << std::endl;
  int x = 4;
  int y = 5;
  make_unique3<B>(i, x, y);//R,R,R

  make_unique3<B>(i, j, k);//R,L,L
 // auto t3 = make_unique3<B>(2, i, 3);

 // std::cout << (t3.get()) << std::endl;
  return 0;
}
</pre>
</td>
</tr>
<tr>
<td>
template< class T, class U >
struct is_same;
T和U属于同一类型 （const，volatile 
typeid
</td>
<td>
<pre>
std::cout<<typeid(decltype(std::move(2))).name()<<std::endl; //输出 int 或者i，即const & ，&& ，&都去掉了
  std::cout << std::boolalpha << std::is_same<decltype(2), decltype(std::move(2))>::value << std::endl; // false

  std::cout << std::boolalpha << std::is_same<decltype(2), decltype(std::forward<int&&>(2))>::value << std::endl; //false.但  std::is_same<int &&, decltype(std::forward<int&&>(2))>::value是true
</pre>
</td>
<tr>
<td>
constexpr；
noexcept
</td>
<td>

</td>
</tr>
</tbody>
</table>

