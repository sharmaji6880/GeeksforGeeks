 **Problem Name:** Max Path Sum Between Two Leaves  
**Problem Link:** [GeeksforGeeks - Max Path Sum Between Two Leaves](https://www.geeksforgeeks.org/problems/maximum-path-sum/1)


```java
class Solution {
    public int solve(Node root, Result r) {
        if(root == null) return 0;
        if(root.left == null && root.right == null) {
            return root.data;
        }
        if(root.left == null) {
            int right = solve(root.right,r);
            return right + root.data;
        }
        if(root.right == null) {
            int left = solve(root.left,r);
            return left + root.data;
        }
        int left = solve(root.left,r);
        int right = solve(root.right,r);
        int temp = Math.max(left,right) + root.data;
        r.result = Math.max(r.result,left+right+root.data);
        return temp;
    }
    public int maxPathSum(Node root) {
        Result r = new Result();
        r.result = Integer.MIN_VALUE;
        solve(root,r);
        return r.result == Integer.MIN_VALUE ? -1 : r.result;
        
    }
}

class Result {
    int result;
}
```
