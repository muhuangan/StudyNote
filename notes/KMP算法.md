---
created_at: "2026-03-20"
updated_at: "2026-12-27"
tags:
    - 计算机基础
archived: true
---

[数据结构](./数据结构.md) / 4. 字符串与特殊矩阵压缩 / 4.1 字符串匹配 / 4.1.2 KMP算法

# KMP算法

基于模式串确定 next 数组  
利用 next 数组完成字符串匹配  
在匹配过程中发生字符不匹配情况时, next 数组用于帮助确定下一次匹配的位置

这里约定 `next[0] = -1`, 对于 `i > 0`, `next[i]` 等于模式串前缀 `pattern[0..i-1]` 的最长相等真前缀与真后缀的长度 (即最长 border 的长度). KMP 算法的时间复杂度为 $O(n + m)$, 其中 $n$ 为主串长度, $m$ 为模式串长度.

1. 遍历模式串, 获取每个字符前面的内容, 根据前, 后缀相同的最大长度填写对应 next 中的值
2. 失配时将不匹配的模式串下标记为 `j`, 取出 `next[j]` 记为 `a`
3. 令 `j = a`, 从模式串下标为 `a` 的元素与主串当前失配位置继续比较

```C
#include <stdio.h>
#include <string.h>

void getNext(char* pattern, int* next){
    int m = strlen(pattern);
    int i = 0;
    int j = -1;
    next[0] = -1;
    while(i < m - 1){
        if(j == -1 || pattern[i] == pattern[j]){
            i++;
            j++;
            next[i] = j;
        }
        else{
            j = next[j];
        }
    }
}

int kmp(char* str, char* pattern){
    int i = 0;
    int j = 0;
    int next[100];
    getNext(pattern, next);
    int n = strlen(str);
    int m = strlen(pattern);

    while(i < n && j < m){
        if(j == -1 || str[i] == pattern[j]){
            i++;
            j++;
        }
        else{
            j = next[j];
        }
    }

    if(j == m){
        return i - j;
    }
    else{
        return -1;
    }
}

int main(){
    char* str = "abaabaabacacaabaabcc";
    char* pattern = "abaabc";
    printf("%d\n", kmp(str, pattern));
    return 0;
}
```

## 相关笔记

- 上一篇: [朴素匹配](./朴素匹配.md)
- 下一篇: [稀疏矩阵](./稀疏矩阵.md)
- 返回索引: [数据结构](./数据结构.md)
