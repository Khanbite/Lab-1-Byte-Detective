Discussion Questions

1. Why does read() return int instead of byte?  
   Because it returns -1 to signal end of file.  
  a.What would break if it returned byte?  
      Being able to detect end of file.  
   
2. When did Task 4 work vs. when did it fail?  
   It works when the file only has plain ASCII, and does not work when it is non-ASCII or encoded.  
  b. What kinds of files can be interpreted as ASCII?  
      Plain txt files, simple english text, and source code.  
  c. What happens with non-ASCII bytes (128-255)?  
      They come out weird and unreadable.  
   
3. Why is try-with-resources better than try-catch-finally?  
   Because it guarantees file closure.  
  d. What could go wrong with manual closing?  
      An exception could skip close().  
   
4. Is this how you'd read text files in real programs?  
   No.  
