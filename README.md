🔁 Reverse Words in a Dot Separated String
📌 Problem Statement

Given a string s consisting of words separated by dots (.), reverse the order of the words.

🔹 Constraints:
The string may contain:
Multiple consecutive dots (...)
Leading or trailing dots
Output should contain only single dots between words
No leading or trailing dots in result
🧪 Example
Input
.i.like.this.program.very.much.
Output
much.very.program.this.like.i
🚀 Approach

Split string using regex:

\\.+   // handles one or more dots
Traverse array in reverse order
Skip empty strings
Use StringBuilder to construct result
Add . only when needed
💡 Key Logic
if(sb.length() > 0) sb.append(".");

✔ Prevents:

Leading dot
Trailing dot
✅ Java Solution
class Solution {
    public String reverseWords(String s) {
        
        String[] str = s.split("\\.+");
        StringBuilder sb = new StringBuilder();
        
        for(int i = str.length - 1; i >= 0; i--) {
            if(!str[i].isEmpty()) {
                if(sb.length() > 0) sb.append(".");
                sb.append(str[i]);
            }
        }
        
        return sb.toString();
    }
}
🧠 Complexity
Type	Complexity
Time	O(n)
Space	O(n)
⚠️ Edge Cases Handled
.hello.world
hello.world.
hello...world
.....
🏆 Summary
Efficient and clean solution
Handles all edge cases
Interview-ready approach
👨‍💻 Author

Sanjeev Sharma

GitHub: https://github.com/SanjeevSharma012
LinkedIn: https://www.linkedin.com/in/sanjeev-sharma-a869511a1
