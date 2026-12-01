 **Problem Name:** Matrix Chain Multiplication  
**Problem Link:** [GeeksforGeeks - Matrix Chain Multiplication](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)


```java
class Solution {
    static Integer[][] dp;
    static int mcm(int arr[], int i, int j) {
        if(i>=j) return 0;
        if(dp[i][j] != null) return dp[i][j];
        int minCost = Integer.MAX_VALUE;
        for(int k=i;k<j;k++) {
            int tempCost = mcm(arr,i,k) + mcm(arr,k+1,j) + (arr[i-1] * arr[k] * arr[j]);
            minCost = Math.min(minCost,tempCost);
        }
        dp[i][j] = minCost;
        return dp[i][j];
    }
    static int matrixMultiplication(int arr[]) {
        int n = arr.length;
        dp = new Integer[n][n];
        return mcm(arr,1,arr.length-1);
    }
}
```
