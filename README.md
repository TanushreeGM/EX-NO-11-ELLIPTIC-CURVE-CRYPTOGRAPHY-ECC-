# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>
int mod(int a, int p)
{
return (a % p + p)% p;
}
int inverse(int a, int p)
{
for(int i = 1; i < p; i++)
if(mod(a * i, p) == 1)
return i;
return-1;
}
// Point Addition
void add(int x1, int y1, int x2, int y2,
int *x3, int *y3, int a, int p)
{
int m;
if(x1 == x2 && mod(y1 + y2, p) == 0)
{
*x3 = 0;
*y3 = 0;
return;
}
if(x1 == x2 && y1 == y2)
m=mod((3*x1*x1 + a) * inverse(2*y1, p), p);
else
m=mod((y2-y1) * inverse(x2-x1, p), p);
*x3 = mod(m*m-x1-x2, p);
*y3 = mod(m*(x1-*x3)- y1, p);
}
// Scalar Multiplication
void multiply(int k, int x, int y, int a, int p,
int *rx, int *ry)
{
}
*rx = x;
*ry = y;
for(int i = 1; i < k; i++)
{
int tx, ty;
add(*rx, *ry, x, y, &tx, &ty, a, p);
*rx = tx;
*ry = ty;
}
int main()
{
int p = 17, a = 2;
int x = 5, y = 1;
int d = 3;
int qx, qy;
multiply(d, x, y, a, p, &qx, &qy);
printf("Private Key: %d\n", d);
printf("Base Point: (%d, %d)\n", x, y);
printf("Public Key: (%d, %d)\n", qx, qy);
return 0;
}
```


## Output:

<img width="148" height="87" alt="image" src="https://github.com/user-attachments/assets/59eabc8e-0a20-48ef-8d32-67a9d72abfa8" />

## Result:
The program is executed successfully

