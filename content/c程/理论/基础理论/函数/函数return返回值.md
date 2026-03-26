
在大多数主流编程语言（如 C、C++、Java、Python 等）的函数定义中，`return` 语句**只能返回一个值**或一个对象。

- **语法限制：** 函数的声明通常只指定一个返回类型。当执行到 `return` 语句时，函数立即终止，并将该单个值返回给调用方。

#### 实际应用中返回多个数据的技巧：**否**

尽管语法上只能返回一个“东西”，但这个“东西”可以是一个**复合数据结构**，从而实现返回多个数据的效果。主要有以下几种方法：

#### A. 封装成结构体或类（C/C++、Java、C#）

这是最常见和最规范的方法。你可以定义一个结构体 (`struct`) 或类 (`class`)，将所有需要返回的数据作为其成员，然后返回这个结构体的**单个实例**。

- **例如 (C 语言)：**
    
    C
    
    ```
    struct Result {
        int code;
        char *message;
    };
    
    struct Result process_data() {
        // ... 计算过程 ...
        struct Result res;
        res.code = 0;
        res.message = "Success";
        return res; // 返回单个结构体实例
    }
    ```
    

#### B. 使用元组 (Tuple)（Python、C++11/17、C#）

某些语言（如 Python）直接支持元组，允许你像返回多个值一样简洁地书写代码：

- **例如 (Python)：**
    
    Python
    
    ```
    def calculate_stats(data):
        min_val = min(data)
        max_val = max(data)
        return min_val, max_val  # 实际上返回了一个包含两个元素的元组
    
    minimum, maximum = calculate_stats([10, 20, 5])
    ```
    

#### C. 使用引用或指针作为“输出参数”（C/C++）

这种方法是通过**修改传入的参数**来实现数据返回，这被称为**传址调用**或**传引用调用**，它虽然没有用到 `return` 关键字，但达到了返回数据的目的。

- **例如 (C++ 引用传递)：**
    
    C++
    
    ```
    void get_coords(int& x, int& y) { // x 和 y 是引用
        x = 10;
        y = 20;
        // 函数本身返回 void，但修改了外部变量
    }
    
    int main() {
        int a, b;
        get_coords(a, b); // 调用后 a=10, b=20
        return 0;
    }
    ```