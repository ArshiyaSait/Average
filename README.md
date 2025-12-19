# Average
n=int(input("Enter the limit"))
s=0
for i in range(1,n+1):
    print("Enter ",i,end='')
    a=int(input("th number :"))
    s=s+a
avg=s/n
print("The sum of entered numbers:",s)
print("The average of entered numbers:",avg)

OUTPUT:
Enter the limit5
Enter  1th number :1
Enter  2th number :2
Enter  3th number :3
Enter  4th number :4
Enter  5th number :5
The sum of entered numbers: 15
The average of entered numbers: 3.0
