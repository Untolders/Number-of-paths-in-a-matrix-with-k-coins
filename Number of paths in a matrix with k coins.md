You are given a matrix mat[][] of size n x m, where each of its cells contains some coins. Count the number of ways to collect exactly k coins while moving from the top left cell of the matrix to the bottom right cell.
From a cell (i, j), you can only move to cell (i+1, j) or (i, j+1).

Note: It is guaranteed that the answer will not exceed 32-bit integer limits.

Examples:
```
Input: k = 12, mat[] = [[1, 2, 3],
                      [4, 6, 5],
                      [3, 2, 1]]
Output: 2
Explanation: There are 2 possible paths with exactly 12 coins, (1 + 2 + 6 + 2 + 1) and (1 + 2 + 3 + 5 + 1).
```
```
Input: k = 16, mat[] = [[1, 2, 3], 
                      [4, 6, 5], 
                      [9, 8, 7]]
Output: 0 
Explanation: There are no possible paths that lead to sum = 16.
```
Constraints:
1 ≤ k ≤ 100
1 ≤ n, m ≤ 100
0 ≤ mat[i][j] ≤ 200

```cpp
class Solution {
  public:
     int calcWays(int i, int j, int target, const vector<vector<int>>& mat, vector<vector<vector<int>>>& dp){
        if(i >= mat.size() || j >= mat[0].size()){
            return 0;
        }
        if(target < 0){
            return 0;
        }
        if(i == mat.size()-1 && j == mat[0].size()-1){
            return (mat[i][j] == target) ? 1 : 0;
        }
        if(dp[i][j][target] != -1){
            return dp[i][j][target];
        }
        int right = calcWays(i, j+1, target - mat[i][j], mat, dp);
        int down = calcWays(i+1, j, target - mat[i][j], mat, dp);
        return dp[i][j][target] = right + down;
    }
    int numberOfPath(vector<vector<int>>& mat, int k) {
        // Code Here
        vector<vector<vector<int>>> dp(mat.size(), vector<vector<int>>(mat[0].size(), vector<int>(k+1, -1)));
        calcWays(0, 0, k, mat, dp);
        return dp[0][0][k];
    }
};
```
