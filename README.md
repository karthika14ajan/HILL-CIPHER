# HILL CIPHER
HILL CIPHER
EX. NO: 3 AIM:
 

IMPLEMENTATION OF HILL CIPHER
 
## To write a C program to implement the hill cipher substitution techniques.

## DESCRIPTION:

Each letter is represented by a number modulo 26. Often the simple scheme A = 0, B
= 1... Z = 25, is used, but this is not an essential feature of the cipher. To encrypt a message, each block of n letters is  multiplied by an invertible n × n matrix, against modulus 26. To
decrypt the message, each block is multiplied by the inverse of the m trix used for
 
encryption. The matrix used
 
for encryption is the cipher key, and it sho
 
ld be chosen
 
randomly from the set of invertible n × n matrices (modulo 26).


## ALGORITHM:

STEP-1: Read the plain text and key from the user. STEP-2: Split the plain text into groups of length three. STEP-3: Arrange the keyword in a 3*3 matrix.
STEP-4: Multiply the two matrices to obtain the cipher text of length three.
STEP-5: Combine all these groups to get the complete cipher text.

## PROGRAM 

    #include <stdio.h>
    #include <string.h>
    #include <ctype.h>

    int main()
    {
    char plain[100], key[5], cipher[100], decrypted[100];
    int matrix[2][2], inv[2][2];
    int i, j, length, a, b, det, invdet, temp;

    printf("Enter the plain text: ");
    scanf("%99s", plain);

    printf("Enter the 4-letter key: ");
    scanf("%4s", key);

    matrix[0][0] = toupper(key[0]) - 'A';
    matrix[0][1] = toupper(key[1]) - 'A';
    matrix[1][0] = toupper(key[2]) - 'A';
    matrix[1][1] = toupper(key[3]) - 'A';

    printf("\nKEY MATRIX:\n");

    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            printf("%d ", matrix[i][j]);

        printf("\n");
    }

    det = (matrix[0][0] * matrix[1][1]
          - matrix[0][1] * matrix[1][0]) % 26;

    if (det < 0)
        det += 26;

    invdet = -1;

    for (i = 1; i < 26; i++)
    {
        if ((det * i) % 26 == 1)
        {
            invdet = i;
            break;
        }
    }

    if (invdet == -1)
    {
        printf("Invalid key. Choose another key.\n");
        return 0;
    }

    inv[0][0] = matrix[1][1];
    inv[0][1] = -matrix[0][1];
    inv[1][0] = -matrix[1][0];
    inv[1][1] = matrix[0][0];

    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
        {
            inv[i][j] = (inv[i][j] * invdet) % 26;

            if (inv[i][j] < 0)
                inv[i][j] += 26;
        }
    }

    length = strlen(plain);

    for (i = 0; i < length; i++)
        plain[i] = toupper(plain[i]);

    if (length % 2 != 0)
    {
        plain[length] = 'X';
        length++;
        plain[length] = '\0';
    }

    printf("\nPLAIN TEXT: %s", plain);

    for (i = 0; i < length; i += 2)
    {
        a = plain[i] - 'A';
        b = plain[i + 1] - 'A';

        cipher[i] = ((matrix[0][0] * a
                    + matrix[0][1] * b) % 26) + 'A';

        cipher[i + 1] = ((matrix[1][0] * a
                        + matrix[1][1] * b) % 26) + 'A';
    }

    cipher[length] = '\0';

    printf("\nENCRYPTED TEXT: %s", cipher);

    for (i = 0; i < length; i += 2)
    {
        a = cipher[i] - 'A';
        b = cipher[i + 1] - 'A';

        decrypted[i] = ((inv[0][0] * a
                       + inv[0][1] * b) % 26) + 'A';

        decrypted[i + 1] = ((inv[1][0] * a
                           + inv[1][1] * b) % 26) + 'A';
    }

    decrypted[length] = '\0';

    printf("\nDECRYPTED TEXT: %s\n", decrypted);

    return 0;
    }


## OUTPUT
<img width="576" height="828" alt="image" src="https://github.com/user-attachments/assets/7eb27b80-7b27-43df-b106-a74497105b37" />
<img width="575" height="760" alt="image" src="https://github.com/user-attachments/assets/ec8b161b-196a-4bc5-9028-21e60a2f3d2c" />
<img width="410" height="381" alt="image" src="https://github.com/user-attachments/assets/40ebb1b6-2481-4da9-ab5e-8b75717a69cf" />


## RESULT
 Thus the implementation of Hill cipher had been executed successfully.

