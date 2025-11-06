# PALINDROM-NUMBER
class Solution(object):     def isPalindrome(self, x):         # Negative numbers are not palindromes         if x &lt; 0:             return False         # Convert number to string and compare with its reverse         return str(x) == str(x)[::-1]               
