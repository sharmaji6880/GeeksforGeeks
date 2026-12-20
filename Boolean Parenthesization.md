**Problem Name:** Boolean Parenthesization  
**Problem Link:** [GeeksforGeeks - Boolean Parenthesization](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1)


```java
class Solution {
    static Integer[][][] dp;
    static final int MOD = 100_000_000_7;
    public int solve(String s, int i, int j , Boolean flag) {
        if(i > j) return 0;
        if( i == j ) {
            if(flag) {
                return s.charAt(i) == 'T' ? 1 : 0;
            }
            return s.charAt(i) == 'F' ? 1 : 0;
        }
        if(dp[i][j][flag?0:1] != null) {
            return dp[i][j][flag?0:1];
        }
        int ans = 0;

        for(int k=i+1;k<=j-1;k+=2) {
            int lt = solve(s,i,k-1,true);
            int lf = solve(s,i,k-1,false);
            int rt = solve(s,k+1,j,true);
            int rf = solve(s,k+1,j,false);

            if(s.charAt(k) == '&') {
                if(flag) {
                    ans = (int)((ans + (long) lt * rt) % MOD);
                }else {
                    ans = (int) (( ans + (long) lt * rf + (long) lf * rt + (long) lf * rf ) % MOD);
                }
            }else if(s.charAt(k) == '|') {
                if(flag) {
                    ans = (int) ((ans + (long) lt * rt + (long) lt * rf + (long) lf * rt ) % MOD);
                }else {
                    ans =  (int) ((ans + (long) lf * rf) % MOD ) ;
                }
            }else {
                if(flag) {
                    ans = (int) (( ans + (long) lt * rf + (long) lf * rt ) % MOD);
                }else {
                    ans = (int) (( ans + (long) lt * rt + (long) lf * rf ) % MOD);
                }
            }
        }
        
        return dp[i][j][flag?0:1] = ans;
    }
    public int countWays(String s) {
        int n = s.length();
        dp = new Integer[n][n][2];
        int result = solve(s,0,s.length()-1,true);
        return result;
    }
}
```
