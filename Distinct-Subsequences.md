 A subsequence of a string is a new string which is formed from the original string by deleting some (can be none) of the characters without disturbing the relative positions of the remaining characters. (ie, "ACE" is a subsequence of"ABCDE" while "AEC" is not).

Here is an example:
S = "rabbbit", T = "rabbit"

Return 3.

Solve the Problem on Leetcode 

分析：

这道题，同样可以用Recursion或者DP来解决。

我们只要分析清Recursion的原理，DP也就很容易写出来了。

举个例子，比如String T = "abc" String S = "abcabc"

当T里的某一位，比如说第一位，"a" 匹配上S里的某一位，也比如说第一位里的"a"，那么有两种情况

1. 用上这个匹配，我们再去递归求String T = "bc" 在String S ="bcabc"里出现的次数

2. 或者不用这个匹配，我们递归去求String T = "abc"  在String S = "bcabc"里出现的次数

当然，如果要比较的两个字符不等，就只能用T剩下的全部，去和S里的下一位进行比较

代码如下：

[java] view plaincopy

    public class Solution {  
        public int numDistinct(String S, String T) {  
            if (T.length()==0) return 1;  
            if (S.length()==0) return 0;  
            if (T.length()>S.length()) return 0;  
            if (T.charAt(0)!=S.charAt(0))  
                return numDistinct(S.substring(1),T);  
            else return numDistinct(S.substring(1),T) + numDistinct(S.substring(1),T.substring(1));  
        }  
    }  

怎么将String用DP矩阵表示出来我们已经很熟悉了，dp[i][j]代表String T的前i位与String S前j位存在序列的个数

(不熟悉的可以复习下这两个题喔，Interleaving String ，Edit Distance)

用我们刚才Recursion做出的归纳：当S中某个字符和T中某个字符匹配的时候：

1. 用这个字符，在矩阵里的表示便为累加上之前dp[i-1][j-1]的值

2. 不用这个字符，在矩阵里的表示便为累加上之前dp[i][j-1]的值

[java] view plaincopy

    public class Solution {  
        public int numDistinct(String S, String T) {  
            int m = T.length();  
            int n = S.length();  
            int[][] dp = new int[m+1][n+1];  
            dp[0][0] = 1;  
            for(int i=0;i<=m;i++)  
                dp[i][0] = 0;  
            for(int j=0;j<=n;j++)  
                dp[0][j] = 1;  
            for(int i=1;i<=m;i++)  
                for(int j=1;j<=n;j++){  
                    if (T.charAt(i-1)==S.charAt(j-1))  
                        dp[i][j] = dp[i][j-1] + dp[i-1][j-1];  
                    else  
                        dp[i][j] = dp[i][j-1];  
                }  
            return dp[m][n];  
        }  
    }  