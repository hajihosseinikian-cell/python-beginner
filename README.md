
def is_prime(n):
    x=1
    i=2 
    if i<=n/2 and n%i==0:
        x=0
    return (x)
n=int(input(" enter your number"))
x=is_prime(n)
if x==1:
    print(" aval")
else:
    print(" morakab")
