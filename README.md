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

#define P 17

struct Point
{
    int x, y;
};

int mod(int n)
{
    return (n % P + P) % P;
}

struct Point add(struct Point a, struct Point b)
{
    struct Point r;
    int m;

    if (a.x == b.x && a.y == b.y)
        m = mod((3 * a.x * a.x + 2) * 3);
    else
        m = mod((b.y - a.y) * 1);

    r.x = mod(m * m - a.x - b.x);
    r.y = mod(m * (a.x - r.x) - a.y);

    return r;
}

int main()
{
    int privateKey, i;
    struct Point G = {5, 1};
    struct Point Q = G;

    printf("Enter Private Key: ");
    scanf("%d", &privateKey);

    for (i = 1; i < privateKey; i++)
        Q = add(Q, G);

    printf("Base Point G: (%d, %d)\n", G.x, G.y);
    printf("Public Key Q: (%d, %d)\n", Q.x, Q.y);

    return 0;
}

```

## Output:

![Uploading image.png…]()

## Result:
The program is executed successfully

