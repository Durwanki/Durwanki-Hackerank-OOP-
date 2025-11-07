#include <iostream>
#include <cstdio>
using namespace std;

int main() {
    printf("Hello, World!");
    return 0;
}





#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;


int main() {
    int a, b, c;
    cin >> a >> b >> c;   // Read three integers from input
    cout << a + b + c << endl;  // Print their sum  
    return 0;
}





#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;


int main() {
    int a, b, c;
    cin >> a >> b >> c;   // Read three integers from input
    cout << a + b + c << endl;  // Print their sum  
    return 0;
}





#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;  // Read the input number

    if (n == 1) {
        cout << "one";
    }
    else if (n == 2) {
        cout << "two";
    }
    else if (n == 3) {
        cout << "three";
    }
    else if (n == 4) {
        cout << "four";
    }
    else if (n == 5) {
        cout << "five";
    }
    else if (n == 6) {
        cout << "six";
    }
    else if (n == 7) {
        cout << "seven";
    }
    else if (n == 8) {
        cout << "eight";
    }
    else if (n == 9) {
        cout << "nine";
    }
    else {
        cout << "Greater than 9";
    }

    return 0;
}





#include <iostream>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;  // Read input values

    for (int i = a; i <= b; i++) {
        if (i == 1)
            cout << "one" << endl;
        else if (i == 2)
            cout << "two" << endl;
        else if (i == 3)
            cout << "three" << endl;
        else if (i == 4)
            cout << "four" << endl;
        else if (i == 5)
            cout << "five" << endl;
        else if (i == 6)
            cout << "six" << endl;
        else if (i == 7)
            cout << "seven" << endl;
        else if (i == 8)
            cout << "eight" << endl;
        else if (i == 9)
            cout << "nine" << endl;
        else if (i > 9 && i % 2 == 0)
            cout << "even" << endl;
        else
            cout << "odd" << endl;
    }

    return 0;
}





#include <iostream>
using namespace std;

// Function to return the maximum of four integers
int max_of_four(int a, int b, int c, int d) {
    int max1 = (a > b) ? a : b;       // Compare a and b
    int max2 = (c > d) ? c : d;       // Compare c and d
    return (max1 > max2) ? max1 : max2; // Return the greater of max1 and max2
}

int main() {
    int a, b, c, d;
    cin >> a >> b >> c >> d;          // Input four integers

    cout << max_of_four(a, b, c, d);  // Print the maximum
    return 0;
}





#include <iostream>
#include <cmath>   // For abs()
using namespace std;

// Function to update values using pointers
void update(int *a, int *b) {
    int sum = *a + *b;           // Calculate the sum
    int diff = abs(*a - *b);     // Calculate the absolute difference
    *a = sum;                    // Update value at pointer a
    *b = diff;                   // Update value at pointer b
}

int main() {
    int a, b;
    cin >> a >> b;       // Read input values

    update(&a, &b);      // Pass addresses (pointers) to the function

    cout << a << endl;   // Print updated a (sum)
    cout << b << endl;   // Print updated b (absolute difference)

    return 0;
}





#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;  // Read the number of elements
    
    int arr[n];  // Declare array of size n
    
    // Input n integers
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }
    
    // Print in reverse order
    for (int i = n - 1; i >= 0; i--) {
        cout << arr[i] << " ";
    }
    
    return 0;
}





#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n, q;
    cin >> n >> q;  // n = number of arrays, q = number of queries

    vector<vector<int>> arr(n);  // Vector of n variable-length arrays

    // Read each variable-length array
    for (int i = 0; i < n; i++) {
        int k;
        cin >> k;                // Number of elements in this array
        arr[i].resize(k);        // Resize the inner vector
        for (int j = 0; j < k; j++) {
            cin >> arr[i][j];    // Input each element
        }
    }

    // Process each query
    for (int qi = 0; qi < q; qi++) {
        int i, j;
        cin >> i >> j;           // Query: array index i, element index j
        cout << arr[i][j] << endl;
    }

    return 0;
}





#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, q;
    cin >> n >> q;
    cin.ignore();  // Ignore newline after numbers

    unordered_map<string, string> attr_map;
    vector<string> tag_stack;

    for (int i = 0; i < n; i++) {
        string line;
        getline(cin, line);

        if (line.substr(0, 2) == "</") {
            // Closing tag
            tag_stack.pop_back();
        } else {
            // Opening tag
            line = line.substr(1, line.size() - 2); // remove < and >
            stringstream ss(line);
            string tag;
            ss >> tag;  // get tag name

            // Build current tag path
            string cur_path = tag_stack.empty() ? tag : tag_stack.back() + "." + tag;
            tag_stack.push_back(cur_path);

            // Process attributes
            string attr, eq, value;
            while (ss >> attr >> eq >> value) {
                // Remove quotes from value
                value = value.substr(1, value.size() - 2);
                attr_map[cur_path + "~" + attr] = value;
            }
        }
    }

    // Answer queries
    while (q--) {
        string query;
        cin >> query;
        if (attr_map.find(query) != attr_map.end()) {
            cout << attr_map[query] << endl;
        } else {
            cout << "Not Found!" << endl;
        }
    }

    return 0;
}





#include <iostream>
#include <vector>
#include <sstream>
using namespace std;

vector<int> parseInts(string str) {
    vector<int> result;
    stringstream ss(str); // Create a stringstream from the input string
    int number;
    char comma;          // To hold the discarded commas

    while (ss >> number) {    // Extract integer
        result.push_back(number); // Add to vector
        ss >> comma;             // Skip the comma
    }

    return result;
}

int main() {
    string str;
    getline(cin, str);  // Read the entire line of input

    vector<int> integers = parseInts(str);
    for (int n : integers) {
        cout << n << endl;  // Print each integer on a new line
    }

    return 0;
}





#include <iostream>
using namespace std;

int main() {
    string a, b;
    cin >> a >> b;

    // 1. Print the lengths of a and b
    cout << a.size() << " " << b.size() << endl;

    // 2. Print the concatenation of a and b
    cout << a + b << endl;

    // 3. Swap the first characters of a and b
    char temp = a[0];
    a[0] = b[0];
    b[0] = temp;

    cout << a << " " << b << endl;

    return 0;
}





#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
// Define the struct Student
struct Student {
    int age;
    string first_name;
    string last_name;
    int standard;
};
int main() {
    Student st;
    
    cin >> st.age >> st.first_name >> st.last_name >> st.standard;
    cout << st.age << " " << st.first_name << " " << st.last_name << " " << st.standard;
    
    return 0;
}





#include <iostream>

using namespace std;
// Base class
class Rectangle {
public:
    int width;
    int height;

    void display() {
        cout << width << " " << height << endl;
    }
};

// Derived class
class RectangleArea : public Rectangle {
public:
    void read_input() {
        cin >> width >> height;
    }

    // Overriding display method
    void display() {
        cout << width * height << endl;
    }
};

int main()
{
    /*
     * Declare a RectangleArea object
     */
    RectangleArea r_area;
    
    /*
     * Read the width and height
     */
    r_area.read_input();
    
    /*
     * Print the width and height
     */
    r_area.Rectangle::display();
    
    /*
     * Print the area
     */
    r_area.display();
    
    return 0;
}





#include <iostream>
using namespace std;

// Base class
class Triangle {
public:
    void what_am_i() {
        cout << "I am a triangle" << endl;
    }
};

// Derived class
class Isosceles : public Triangle {
public:
    void what_am_i() {
        cout << "I am an isosceles triangle" << endl;
    }
};

// Derived class from Isosceles
class Equilateral : public Isosceles {
public:
    void what_am_i() {
        cout << "I am an equilateral triangle" << endl;
    }
};

int main() {
    Equilateral eq;

    // Call functions in multi-level inheritance
    eq.what_am_i();           // Equilateral
    eq.Isosceles::what_am_i(); // Isosceles
    eq.Triangle::what_am_i(); // Triangle

    return 0;
}





#include <iostream>
#include <vector>
using namespace std;

// Base class
class HotelRoom {
protected:
    int bedrooms;
    int bathrooms;

public:
    HotelRoom(int b, int ba) : bedrooms(b), bathrooms(ba) {}

    // Make price() virtual so that derived class overrides are called
    virtual int price() const {
        return 50 * bedrooms + 100 * bathrooms;
    }

    virtual ~HotelRoom() {} // Virtual destructor for proper cleanup
};

// Derived class
class HotelApartment : public HotelRoom {
public:
    HotelApartment(int b, int ba) : HotelRoom(b, ba) {}

    int price() const override { // override ensures correct overriding
        return HotelRoom::price() + 100;
    }
};

int main() {
    int n;
    cin >> n;
    vector<HotelRoom*> rooms;

    for (int i = 0; i < n; i++) {
        string type;
        int b, ba;
        cin >> type >> b >> ba;
        if (type == "standard") {
            rooms.push_back(new HotelRoom(b, ba));
        } else if (type == "apartment") {
            rooms.push_back(new HotelApartment(b, ba));
        }
    }

    int total = 0;
    for (auto room : rooms) {
        total += room->price();
    }

    cout << total << endl;

    // Clean up
    for (auto room : rooms) {
        delete room;
    }

    return 0;
}
