 **Problem Name:** Palindromic Partitioning  
**Problem Link:** [GeeksforGeeks - Palindromic Partitioning](https://www.geeksforgeeks.org/problems/palindromic-patitioning4845/1)


```java
class Solution {
    static Integer[][] dp;
    static boolean[][] palindrome;
    static int helper(String s, int i, int j) {
        if(i==j || palindrome[i][j]) return 0;
        if(dp[i][j] != null) return dp[i][j];
        int minCuts = Integer.MAX_VALUE;
        for(int k=i;k<j;k++) {
            if(palindrome[i][k]) {
                int tempCost = 1 + helper(s,k+1,j);
                minCuts = Math.min(minCuts,tempCost);
            }
        }
        
        return dp[i][j] = minCuts;
    }
    public int palPartition(String s) {
        int n = s.length();
        palindrome = new boolean[n][n];
        for(int i=n-1;i>=0;i--) {
            for(int j=i;j<n;j++) {
                if(s.charAt(i) == s.charAt(j) && (j-i <=2 || palindrome[i+1][j-1])) {
                    palindrome[i][j] = true;
                }
            }
        }
        dp = new Integer[n][n];
        return helper(s,0,n-1);
    }
}
```
