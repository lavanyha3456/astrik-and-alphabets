# astrik-and-alphabets

n=int(input("enter the limit:"))
for i in range(1,n+1):
    for j in range(1,i+1):
        print("*",end='')
    print()






OUTPUT:
enter the limit:5
*
**
***
****
*****






n=int(input("enter the limit:"))
for i in range(1,n+1):
    for k in range(n-i):
        print(" ",end=' ')
    for j in range(i):
        print("*",end=' ')
    print()



Output:

enter the limit:5
        * 
      * * 
    * * * 
  * * * * 
* * * * * 



s=input("enter the string:")
n=len(s)
for i in range(0,n):
    for j in range(0,i):
        print(s[j],end=' ')
    print(" ")

Output:

enter the string:abcde
 a  
a b  
a b c  
a b c d  
