> 1. Wildcard Matching; https://leetcode.com/problems/wildcard-matching/ 
动态规划中的那个递推公式需要理解。
`if(p[j-1]=='*')
                    //note: dp[j][i-1] assuming matching from i to m
                    //note: dp[j-1][i] previous matching result.
                    dp[j][i] = dp[j][i-1]||dp[j-1][i];
`