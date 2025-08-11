# 📜 Check if Two Strings are Anagrams (C++)

## 📌 Problem Statement

Given two strings `s` and `t`, determine if `t` is an **anagram** of `s`.
An anagram is a word or phrase formed by rearranging the letters of another, using all the original letters exactly once.

**Example:**

* `s = "listen"`, `t = "silent"` → ✅ True (They have the same letters)
* `s = "hello"`, `t = "bello"` → ❌ False (Different letters)

---

## 💡 Approach

The solution uses **two hash maps** (`map<char,int>`) to store the frequency of each character in both strings and then compares them.

**Steps:**

1. Create two maps `mpp1` and `mpp2` to store character counts for `s` and `t`.
2. Iterate over `s` and `t` to populate the maps.
3. Compare the frequency of each character from `s` with that in `t`.
4. If all match, return `true`; otherwise, return `false`.

---

## 🖥️ Code Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    bool isAnagram(string s, string t) {
        map<char,int> mpp1;
        map<char,int> mpp2;
        
        for(char it : s){
            mpp1[it]++;
        }
        for(char it : t){
            mpp2[it]++;
        }
        
        for(auto it : mpp1){
            if(mpp1[it.first] == mpp2[it.first]){
                continue;
            }
            else{
                return false;
            }
        }
        return true;
    }
};

int main() {
    Solution sol;
    string s = "listen", t = "silent";
    if(sol.isAnagram(s, t)){
        cout << "True\n";
    } else {
        cout << "False\n";
    }
    return 0;
}
```

---

## ⏳ Time Complexity

* Building frequency maps: **O(n)**
* Comparing maps: **O(n)**
* **Overall:** **O(n)**, where `n` is the length of the strings.

## 📦 Space Complexity

* **O(1)** (since the number of possible characters is limited, here `map<char,int>` stores at most 26 for lowercase alphabets or 256 for extended ASCII)

---

## 🚀 Example Run

**Input:**

```
s = "anagram"
t = "nagaram"
```

**Output:**

```
True
```

**Input:**

```
s = "rat"
t = "car"
```

**Output:**

```
False
n using just one map instead of two** if you want it optimised.
