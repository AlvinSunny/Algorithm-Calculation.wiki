N的阶乘等于：n*(n-1)*(n-2).......1 

小知识点: 0的阶乘等于1，是因为1的阶乘等于1，如果0的阶乘等于0的话那连续相乘还有意义吗 ？怎么算都是 0

递归

```

int factorial(int n) {

 if(n==1||n==0) {
  return 1;
 }
 
 return n * factorial(n-1);
  
}

```

迭代

```

int factorial(int n) {

 if(n==1||n==0) {
  return 1;
 }

 int result = 1;
 for(int i = 2;i <= n;i++) {
   result *= i;
 }
 return result;
  
}

```



